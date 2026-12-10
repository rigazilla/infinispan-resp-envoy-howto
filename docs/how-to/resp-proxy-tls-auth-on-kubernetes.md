# How-to: Secure the RESP proxy with TLS + a password (downstream)

Add **TLS and password authentication to the client ↔ Envoy hop** of the RESP proxy, so an external
client connects over `rediss://` with `AUTH`. This is the **downstream-only** security model: it
secures the hop that crosses a trust boundary (the external connection) and leaves the in-cluster
**Envoy ↔ Infinispan** hop plaintext.

> **Builds on** the base how-to — [Infinispan RESP cluster behind a stock Envoy proxy](resp-proxy-on-kubernetes.md).
> Do that first (Infinispan deployed, `infinispan-resp` Service present). This guide only replaces the
> Envoy proxy with a secured one; the Infinispan side is unchanged.
>
> Secured manifests live in [`deploy/resp-proxy/tls-auth/`](../../deploy/resp-proxy/tls-auth/).

> ### ✅ Status: validated end-to-end on kind
> Validated 2026-12-10 on kind (Envoy 1.40.2, 3-node Infinispan 16.2.3): plaintext → refused, TLS
> without a password → `NOAUTH`, wrong password → rejected, TLS + password → `OK`, and owner-pinning
> intact through the secured proxy. Requires **Envoy ≥ 1.40.2**.

> ### Why downstream-only?
> The external client connection is the one that leaves the cluster, so that's where TLS + auth earn
> their keep. The in-cluster Envoy↔Infinispan hop runs on the pod network (optionally a service mesh)
> and is kept plaintext here to stay simple and to reuse the proven base recipe unchanged. Securing
> that hop **too** (upstream TLS + auth) is possible but heavier — see
> [Securing the upstream hop](#securing-the-upstream-hop-not-covered-here).

---

## Prerequisites

- The base how-to deployed: Infinispan 3-node cluster + `infinispan-resp` Service in namespace
  **`resp-demo`** (no auth / no TLS, per the base recipe).
- `kubectl`, `redis-cli` (RESP3-capable, v7+), and `openssl`.
- Envoy **≥ 1.40.2** (the manifests pin `v1.40.2`) — required for `protocol_version: RESP3`.

Run all commands from the repository root.

---

## 1. Create the TLS server certificate

For a dev run, generate a self-signed cert. **`CN`/SAN must match the host your clients will use to
reach the proxy** (e.g. the LoadBalancer hostname/IP, or `localhost` when testing via
`port-forward`).

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost"

kubectl create secret tls envoy-tls -n resp-demo --cert=tls.crt --key=tls.key
```

For anything real, issue the cert with **cert-manager** instead (create a `Certificate` that writes
to a Secret named `envoy-tls`), so it's CA-signed and auto-renewed.

## 2. Create the client password

Kept in its own Secret (not in the ConfigMap). Clients send this via `AUTH`.

```bash
# avoid a trailing newline in the password file
printf 'clientsecret' | kubectl create secret generic envoy-downstream-auth \
  -n resp-demo --from-file=password=/dev/stdin
```

## 3. Deploy the secured Envoy proxy

```bash
kubectl apply -f deploy/resp-proxy/tls-auth/envoy-config.yaml      # ConfigMap (downstream TLS + auth)
kubectl apply -f deploy/resp-proxy/tls-auth/envoy-deployment.yaml  # Deployment + Service (…-tls)

kubectl rollout status deployment/envoy-redis-proxy-tls -n resp-demo --timeout=120s
```

Confirm it still discovers Infinispan (the upstream hop is unchanged):

```bash
kubectl port-forward -n resp-demo svc/envoy-redis-proxy-tls 9901:9901 >/dev/null 2>&1 &
curl -s localhost:9901/stats | grep -E 'membership_healthy|membership_total'
#   cluster.infinispan_resp.membership_healthy: 3
kill %1
```

## 4. Connect over TLS + AUTH

```bash
kubectl port-forward -n resp-demo svc/envoy-redis-proxy-tls 6379:6379 >/dev/null 2>&1 &

# --tls --insecure because the cert is self-signed; drop --insecure with a CA-signed cert
redis-cli -3 -p 6379 --tls --insecure -a clientsecret SET user:1 alice   # → OK
redis-cli -3 -p 6379 --tls --insecure -a clientsecret GET user:1         # → "alice"

kill %1
```

## 5. Verify security is actually enforced

```bash
kubectl port-forward -n resp-demo svc/envoy-redis-proxy-tls 6379:6379 >/dev/null 2>&1 &

# a) plaintext (no TLS) → connection fails (listener is TLS-only)
redis-cli -3 -p 6379 PING                                  # → I/O error: Protocol error, got "\x15" ...

# b) TLS but no password → rejected
redis-cli -3 -p 6379 --tls --insecure PING                 # → HELLO 3 failed: NOAUTH Authentication required

# c) TLS + correct password → works
redis-cli -3 -p 6379 --tls --insecure -a clientsecret PING # → PONG

kill %1
```

All three results above are the **expected** outcome — the first two are rejections rendered the way
`redis-cli` surfaces them, not errors in your setup:

- **(a)** `Protocol error, got "\x15" as reply type byte` means plaintext was refused: the listener is
  TLS-only, so Envoy answered your plaintext bytes with a TLS *alert* record (`0x15` = 21 = TLS alert),
  which the non-TLS client can't parse. A plaintext client simply can't talk to the proxy. ✔
- **(b)** `NOAUTH Authentication required` is the enforcement working — TLS connected, but no password
  was given. (With `-3`, `redis-cli` may also print a trailing `NOPROTO unsupported protocol version`
  from its HELLO-3 fallback; the meaningful part is **NOAUTH**.) ✔
- **(c)** `PONG` — TLS + correct password is accepted. ✔

Owner-pinning works exactly as in the base how-to (the routing path is identical); see
[Verify owner-pinning](resp-proxy-on-kubernetes.md#verify-owner-pinning), adding `--tls --insecure -a clientsecret`
to the `redis-cli` calls.

## Constraints & Limitations

- **Downstream-only.** TLS + auth protect the client ↔ Envoy hop. The Envoy ↔ Infinispan hop is
  plaintext, no auth — fine only if the pod network / mesh is trusted.
- **Certificate SAN must match the client's address.** With a self-signed cert you must pass
  `--insecure` (skip verification); a CA-signed cert whose SAN matches the exposed host lets clients
  verify properly — do that for production.
- **Single shared password.** `downstream_auth_passwords` is one (or more) shared secrets, not
  per-user accounts. For username-scoped access use `downstream_auth_username` + an ACL-capable setup
  (out of scope here).
- **RESP3 + Envoy ≥ 1.40.** Same requirement as the base recipe.
- The password lives in the `envoy-downstream-auth` Secret (not the ConfigMap); the server cert/key
  live in the `envoy-tls` Secret. Treat both as sensitive.

## Securing the upstream hop (not covered here)

To also encrypt/authenticate Envoy ↔ Infinispan, you would (validated feasible in a spike, not yet
turned into a how-to):
- **Infinispan:** enable a security realm on the RESP endpoint for auth, and add an explicit
  `<encryption security-realm="…"/>` **child element** to the dedicated `resp-connector` for TLS — the
  dedicated-port connector does **not** inherit the endpoint's SSL identity (that inheritance is
  single-port-only). On the chart this means wiring credentials (its `identities` Secret) and a
  server cert (`deploy.ssl.*` / cert-manager).
- **Envoy:** add `RedisProtocolOptions` (`auth_username`/`auth_password`) in the cluster's
  `typed_extension_protocol_options`, and an `UpstreamTlsContext` `transport_socket` on the cluster.
  Note the upstream cert would be validated against **pod-IP SANs** (hosts are discovered by IP via
  `CLUSTER SLOTS`), or validation disabled.

## Teardown

```bash
kubectl delete -f deploy/resp-proxy/tls-auth/envoy-deployment.yaml
kubectl delete -f deploy/resp-proxy/tls-auth/envoy-config.yaml
kubectl delete secret envoy-tls envoy-downstream-auth -n resp-demo
# then follow the base how-to's teardown for Infinispan + the cluster
```
