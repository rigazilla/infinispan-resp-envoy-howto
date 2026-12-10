# How-to: Secure the RESP proxy for production — TLS + auth on both hops

Encrypt and authenticate **both** hops of the RESP proxy:
- **Client ↔ Envoy** (downstream): TLS + password.
- **Envoy ↔ Infinispan** (upstream): TLS + a service-account credential, with **Infinispan itself
  enforcing authentication** so the data store rejects direct, unauthenticated access.

This is the **recommended security model** for Redis/RESP + Envoy when the proxy and the store sit on
either side of a trust boundary. It's the hardening layer; see
[Beyond this guide](#beyond-this-guide-production-checklist) for the rest of production-readiness.

> ### ✅ Status: validated end-to-end on kind
> Validated 2026-12-10 (Envoy 1.40.2, 3-node Infinispan 16.2.3): Infinispan serves
> `rediss://…:6379, TLS, auth=RESP`; Envoy discovers all 3 nodes **over TLS + auth** and owner-pins;
> downstream plaintext is refused, TLS-without-password → `NOAUTH`, TLS+password → `OK`; and **direct
> access to Infinispan without credentials is rejected**. Requires **Envoy ≥ 1.40.2**.

> Manifests: [`deploy/resp-proxy/tls-auth-both-hops/`](../../deploy/resp-proxy/tls-auth-both-hops/).
> Related: the plaintext [base how-to](resp-proxy-on-kubernetes.md) and the
> [downstream-only how-to](resp-proxy-tls-auth-on-kubernetes.md).

---

## How auth works here (read this first)

Envoy's `redis_proxy` **terminates** the client's auth and **originates** its own auth upstream — it
pools upstream connections, so it can't forward each client's credential. Concretely:
- Clients authenticate to **Envoy** with a shared password (`downstream_auth_passwords`).
- Envoy authenticates to **Infinispan** with a single **service-account** credential
  (`RedisProtocolOptions`). Infinispan enforces auth, but the principal it sees is Envoy's, **not the
  individual client's** — there is no per-client identity propagation to the data store.

So "both hops secured" buys you: an encrypted + password-gated front door, **and** a data store that
is no longer open on the network. It does **not** give per-user authorization at Infinispan.

---

## Prerequisites

- A Kubernetes cluster (kind/minikube/OCP) with the `resp-demo` namespace
  (`kubectl apply -f deploy/resp-proxy/namespace.yaml`).
- `kubectl`, `helm` (v3+), `redis-cli` (RESP3-capable, v7+), `openssl`.
- Envoy **≥ 1.40.2** (manifests pin `v1.40.2`).
- The `openshift-helm-charts` repo added
  (`helm repo add openshift-helm-charts https://charts.openshift.io/ && helm repo update`).

Run all commands from the repository root.

---

## 1. Create the Infinispan RESP user (credentials)

The chart creates the user from an `identities-batch` Secret at startup:

```bash
printf 'user create myuser -p mypassword -g admin\n' > identities-batch
kubectl create secret generic resp-identities -n resp-demo --from-file=identities-batch=identities-batch
```

## 2. Deploy Infinispan with auth + TLS on RESP

```bash
helm install infinispan openshift-helm-charts/infinispan --version 0.9.0 -n resp-demo \
  -f deploy/resp-proxy/tls-auth-both-hops/infinispan-values.yaml

kubectl rollout status statefulset/infinispan -n resp-demo --timeout=240s
kubectl apply -f deploy/resp-proxy/infinispan-resp-service.yaml   # exposes the RESP port 6379
```

The RESP connector comes up `rediss://…:6379, TLS, auth=RESP`. Two things that make this work (both
non-obvious — see the values file comments):
- TLS on a **dedicated-port** RESP connector needs an explicit `encryption:` block; it is *not*
  inherited from the endpoint realm.
- The self-signed keystore is generated into the **writable data path** (the config path is a
  read-only ConfigMap mount).

Verify directly (optional):

```bash
kubectl port-forward -n resp-demo svc/infinispan-resp 6379:6379 >/dev/null 2>&1 &
redis-cli -3 -p 6379 --tls --insecure --user myuser -a mypassword PING   # → PONG
redis-cli -3 -p 6379 --tls --insecure PING                               # → NOAUTH (good: store not open)
kill %1
```

## 3. Create the Envoy Secrets (cert + credentials)

```bash
# Downstream server cert (CN/SAN must match the host clients use; see production checklist)
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout tls.key -out tls.crt -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost"
kubectl create secret tls envoy-tls -n resp-demo --cert=tls.crt --key=tls.key

# Downstream client password + upstream service-account creds (one Secret, three keys)
kubectl create secret generic envoy-auth -n resp-demo \
  --from-literal=downstream-password=clientsecret \
  --from-literal=upstream-username=myuser \
  --from-literal=upstream-password=mypassword
```

## 4. Deploy the secured Envoy proxy

```bash
kubectl apply -f deploy/resp-proxy/tls-auth-both-hops/envoy-config.yaml
kubectl apply -f deploy/resp-proxy/tls-auth-both-hops/envoy-deployment.yaml
kubectl rollout status deployment/envoy-redis-proxy-prod -n resp-demo --timeout=120s
```

Confirm Envoy discovered Infinispan **over TLS + auth**:

```bash
kubectl port-forward -n resp-demo svc/envoy-redis-proxy-prod 9901:9901 >/dev/null 2>&1 &
curl -s localhost:9901/stats | grep -E 'membership_healthy|infinispan_resp.ssl.handshake|infinispan_resp.ssl.connection_error|upstream_resp3_hello_failure'
#   cluster.infinispan_resp.membership_healthy: 3
#   cluster.infinispan_resp.ssl.handshake: 4            # see note — expect >= 3, exact value varies
#   cluster.infinispan_resp.redis_cluster.upstream_resp3_hello_failure: 0
kill %1
```

What to check:
- `membership_healthy: 3` — all 3 Infinispan nodes discovered **over TLS + auth**.
- `upstream_resp3_hello_failure: 0` — RESP3 `HELLO` (with auth) succeeded on every upstream connection.
- `ssl.handshake` is a **cumulative** count of upstream TLS handshakes, **not** a per-node gauge — it's
  the discovery/refresh connection (re-established on `cluster_refresh_rate`) **plus** one per data
  connection. Expect **`>= 3` and climbing** over time; `3`, `4`, or a few more are all normal. The
  real signal is that it's non-zero and `ssl.connection_error` stays `0` (no row = `0`).

## 5. Connect and verify enforcement

```bash
kubectl port-forward -n resp-demo svc/envoy-redis-proxy-prod 6379:6379 >/dev/null 2>&1 &

redis-cli -3 -p 6379 PING                                  # plaintext      → cannot connect
redis-cli -3 -p 6379 --tls --insecure PING                # TLS, no pass    → NOAUTH
redis-cli -3 -p 6379 --tls --insecure -a clientsecret PING # TLS + pass      → PONG
redis-cli -3 -p 6379 --tls --insecure -a clientsecret SET user:1 alice   # → OK
redis-cli -3 -p 6379 --tls --insecure -a clientsecret GET user:1         # → "alice"

kill %1
```

Owner-pinning works exactly as in the base how-to (routing path unchanged) — see
[Verify owner-pinning](resp-proxy-on-kubernetes.md#verify-owner-pinning), adding `--tls --insecure -a clientsecret`
to `redis-cli` and `-u myuser:mypassword` (and `https`) to the REST-oracle `curl`.

## Constraints & Limitations

- **No per-client identity at Infinispan.** Envoy authenticates as one service account; the store
  can't see or authorize individual client principals (see [How auth works](#how-auth-works-here-read-this-first)).
- **Upstream TLS is not verified here.** Encryption is active, but Envoy does **not** validate
  Infinispan's cert (hosts are discovered by pod IP, so a cert SAN won't match). See the checklist.
- **Self-signed certs.** Both the Infinispan and Envoy certs are self-signed (dev). Clients need
  `--insecure`; replace with CA-issued certs for production.
- **Single shared downstream password.** Not per-user ACLs.
- **RESP3 + Envoy ≥ 1.40.** Same as the other recipes.

## Beyond this guide: production checklist

This guide covers the **security** dimension. A production deployment also needs:

- **Real certificates.** Issue Infinispan's and Envoy's certs via **cert-manager** (or your PKI);
  rotate them. Drop the self-signed `generate-self-signed-certificate-host` / `--insecure`.
- **Upstream cert validation (open item).** Decide how Envoy verifies Infinispan: a CA whose certs
  carry **pod-IP SANs**, an SNI/validation strategy compatible with IP-based `CLUSTER SLOTS`
  discovery, or a service mesh (mTLS) handling the in-cluster leg instead.
- **HA & resources.** Multiple Envoy replicas behind the Service, resource requests/limits, liveness/
  readiness probes, PodDisruptionBudget, anti-affinity.
- **Real exposure.** A LoadBalancer or OpenShift Route with proper TLS (not `port-forward`).
- **Infinispan production config.** Persistence, memory sizing, cache authorization/roles, and proper
  credential management (not a static password in a Secret literal).
- **NetworkPolicies** to actually enforce which workloads may reach Infinispan and Envoy.
- **Observability** — scrape Envoy and Infinispan metrics; alert on `membership_healthy` drops and
  `upstream_resp3_hello_failure` / auth failures. Keep Envoy patched.

## Teardown

```bash
kubectl delete -f deploy/resp-proxy/tls-auth-both-hops/envoy-deployment.yaml
kubectl delete -f deploy/resp-proxy/tls-auth-both-hops/envoy-config.yaml
kubectl delete secret envoy-tls envoy-auth resp-identities -n resp-demo
helm uninstall infinispan -n resp-demo
kubectl delete -f deploy/resp-proxy/infinispan-resp-service.yaml
# then delete the namespace / cluster per the base how-to
```
