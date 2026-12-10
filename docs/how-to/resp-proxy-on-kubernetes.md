# How-to: Infinispan RESP cluster on Kubernetes behind a stock Envoy Redis proxy

Stand up a multi-node Infinispan cluster with its **RESP (Redis) endpoint** on a local Kubernetes
cluster, put a **stock Envoy** Redis proxy in front of it, and have a plain single-endpoint Redis
client issue `SET`/`GET` that are routed to each key's **primary owner** — with no client-side
cluster awareness.

> **Scope & status.** This targets *dumb* / single-endpoint Redis clients (smart cluster clients
> already route to owners and don't need a proxy). It is **plaintext, non-production** (no auth, no
> TLS); single-key commands are the guaranteed surface. See
> [Constraints & Limitations](#constraints--limitations).
>
> Manifests referenced below live in [`deploy/resp-proxy/`](../../deploy/resp-proxy/). Pinned
> versions are in [`deploy/resp-proxy/VERSIONS.md`](../../deploy/resp-proxy/VERSIONS.md).
>
> **Securing it:** this base guide is plaintext/no-auth. To add security, see
> [Downstream TLS + password](resp-proxy-tls-auth-on-kubernetes.md) (client↔Envoy only) or
> [TLS + auth on both hops](resp-proxy-tls-auth-both-hops-on-kubernetes.md) (recommended for production).

> ### ✅ Status: validated end-to-end on released Envoy
> Owner-pinning is **validated working** (sampled keys routed to the correct Infinispan primary owner)
> on **released Envoy 1.40.2**. It relies on Envoy's `protocol_version: RESP3` setting, which is
> **absent** from Envoy 1.36 / 1.37 / 1.38 but **present from the 1.40 line** — so use **Envoy ≥ 1.40.2**.
> The whole stack runs on stable, released artifacts, with **no Infinispan code change** — only
> configuration. See [`VERSIONS.md`](../../deploy/resp-proxy/VERSIONS.md).

---

## Prerequisites

Install these and nothing else is assumed. Pin every version (see
[`VERSIONS.md`](../../deploy/resp-proxy/VERSIONS.md)):

| Tool | Purpose |
|------|---------|
| **kind** *or* **minikube** | a local, single-node Kubernetes cluster (vendor-neutral) |
| **kubectl** | talk to the cluster |
| **helm** (v3+) | install the Infinispan chart |
| **redis-cli** (RESP3-capable, v7+) | the plain Redis client — use `redis-cli -3` (Infinispan RESP requires RESP3) |

You will also pull two container artifacts (pinned in `VERSIONS.md`):

- Infinispan chart `openshift-helm-charts/infinispan@0.9.0` → server image
  `quay.io/infinispan/server:16.2` (resolves to 16.2.3; see `VERSIONS.md` to pin an immutable patch)
- `envoyproxy/envoy:v1.40.2` (or any release ≥ 1.40) — the standard image's `redis_proxy` and
  `envoy.clusters.redis` extensions plus the `protocol_version: RESP3` field (no fork, no Wasm)

Create a local cluster (skip if you already have one and `kubectl` points at it):

```bash
kind create cluster            # or: minikube start
kubectl cluster-info           # sanity-check your context is the new cluster
```

Everything runs in a single namespace, **`resp-demo`**. Run all commands below from the repository
root (they reference `deploy/resp-proxy/...` by relative path):

```bash
kubectl apply -f deploy/resp-proxy/namespace.yaml
```

---

## Deploy Infinispan

Add the chart repo and install a 3-node, plaintext, no-auth cluster. The values file
([`infinispan-values.yaml`](../../deploy/resp-proxy/infinispan-values.yaml)) puts the RESP endpoint on
a **dedicated port 6379** (REST/HotRod stay on 11222) — this is what makes Envoy's cluster discovery
work (see note below).

```bash
helm repo add openshift-helm-charts https://charts.openshift.io/
helm repo update

helm install infinispan openshift-helm-charts/infinispan \
  --version 0.9.0 -n resp-demo \
  -f deploy/resp-proxy/infinispan-values.yaml

# Wait for all 3 nodes to be Ready
kubectl rollout status statefulset/infinispan -n resp-demo --timeout=180s
kubectl get pods -n resp-demo -l app=infinispan-pod
```

Expose the dedicated RESP port (the chart only creates a Service on 11222):

```bash
kubectl apply -f deploy/resp-proxy/infinispan-resp-service.yaml
```

> **Why a dedicated RESP port?** Infinispan multiplexes protocols on the single port 11222 by
> sniffing the first bytes. Envoy's `envoy.clusters.redis` *discovery* connection is misclassified
> as HTTP there, so `CLUSTER SLOTS` comes back as `HTTP/1.1 404` and Envoy discovers **zero** hosts.
> Giving RESP its own `socket-binding` (port 6379) removes the ambiguity. The `resp-connector` must
> sit **inside the default endpoint** — a separate endpoint fails to start (*"There must be a REST
> route!"*). This mirrors the server's shipped `infinispan-resp.xml`.

**Sanity-check Infinispan directly** (optional) — port-forward one pod and talk RESP3:

```bash
kubectl port-forward -n resp-demo svc/infinispan-resp 6379:6379 &
redis-cli -3 -p 6379 PING          # → PONG
redis-cli -3 -p 6379 SET foo bar   # → OK
redis-cli -3 -p 6379 GET foo       # → "bar"
kill %1
```

## Deploy the Envoy Redis proxy

```bash
kubectl apply -f deploy/resp-proxy/envoy-config.yaml        # ConfigMap (bootstrap)
kubectl apply -f deploy/resp-proxy/envoy-deployment.yaml    # Deployment + Service

kubectl rollout status deployment/envoy-redis-proxy -n resp-demo --timeout=120s
```

Confirm Envoy discovered all three Infinispan nodes via `CLUSTER SLOTS`:

```bash
kubectl port-forward -n resp-demo svc/envoy-redis-proxy 9901:9901 &
curl -s localhost:9901/stats | grep -E 'membership_healthy|membership_total|resp3_hello'
#   cluster.infinispan_resp.membership_healthy: 3
#   cluster.infinispan_resp.membership_total: 3
#   cluster.infinispan_resp.redis_cluster.upstream_resp3_hello_failure: 0
kill %1
```

If `membership_healthy` is `0`, Envoy is not discovering hosts — see
[Troubleshooting](#troubleshooting).

## Smoke test — SET / GET through the proxy

Port-forward the **proxy** (port 6379) and use a plain RESP3 client. The client knows only the one
endpoint; the proxy routes.

```bash
kubectl port-forward -n resp-demo svc/envoy-redis-proxy 6379:6379 &

redis-cli -3 -p 6379 SET user:1 alice   # → OK
redis-cli -3 -p 6379 GET user:1         # → "alice"

kill %1   # stop the port-forward (the next section starts its own)
```

## Verify owner-pinning

This section is self-contained — it starts its own port-forwards (admin `9901`, proxy `6379`, REST
`11222`) and cleans them up at the end.

```bash
kubectl port-forward -n resp-demo svc/envoy-redis-proxy 9901:9901 >/dev/null 2>&1 &
kubectl port-forward -n resp-demo svc/envoy-redis-proxy 6379:6379 >/dev/null 2>&1 &
kubectl port-forward -n resp-demo svc/infinispan      11222:11222 >/dev/null 2>&1 &
sleep 3
```

**Ground truth** — Infinispan's REST distribution oracle tells you the primary owner of a key:

```bash
redis-cli -3 -p 6379 SET user:1 alice >/dev/null   # ensure the key exists
curl -s 'http://localhost:11222/rest/v2/caches/respCache/user:1?action=distribution'
# → {"contains_key":true,"owners":[
#      {"node_name":"infinispan-1-38414","primary":true,"node_addresses":["10.244.0.22:7800"]}, ...]}
```

Note the owner's **IP** (`10.244.0.22`); the `:7800` is the internal transport port, not the RESP
port. That IP is what you match against Envoy's upstream host below.

**Observe where Envoy forwarded it** — `redis_proxy` has no per-command access log, so attribute a
burst of commands to a single upstream host via the admin `/clusters` per-host `rq_total`:

```bash
# baseline per-host counters
curl -s localhost:9901/clusters | grep -E 'infinispan_resp::[0-9.]+:6379::rq_total'

# burst 60 commands for a key whose owner you recorded above
for i in $(seq 1 60); do redis-cli -3 -p 6379 GET user:1 >/dev/null; done

# after: only the primary owner's host (e.g. 10.244.0.22:6379) should have risen
curl -s localhost:9901/clusters | grep -E 'infinispan_resp::[0-9.]+:6379::rq_total'
```

**Cross-check the hash** — compute `CRC16(key) % 16384` and compare the resulting slot to the owner
in Infinispan's own `CLUSTER SLOTS` (run from inside the cluster, not over port-forward — see
Troubleshooting). Envoy and Infinispan both use XMODEM CRC16 over 16384 slots, so non-hashtag keys
pin identically. In live validation **every sampled key routed to its REST-oracle primary owner**.

```bash
# stop this section's port-forwards
kill %1 %2 %3 2>/dev/null
```

## Constraints & Limitations

- **Optimized for single-key commands.** Envoy's `redis_proxy` *does* fragment `MGET`/`MSET`/`DEL`/
  `TOUCH` across the owning shards (verified live — a cross-slot `MSET`/`MGET` succeeds), but
  cross-key **atomicity is not preserved** and commands that require all keys on one slot (e.g.
  `SINTERSTORE`, `MSETNX`) are not supported across owners. Treat single-key commands as the
  guaranteed surface.
- **Dumb-client target.** Smart cluster clients already route to owners; this proxy is for plain
  single-endpoint clients.
- **Plaintext / no TLS / no auth.** Development only. Do not expose this to untrusted networks.
- **Hashtag keys (`{...}`) are unsupported.** In `envoy.clusters.redis` mode, hashtag extraction is
  hardcoded ON and **cannot be disabled proxy-side**, so a key like `{tag}field` hashes only the tag
  and diverges from Infinispan's whole-key hashing. Non-hashtag keys match exactly. Aligning hashtag
  behavior would require a server-side change (out of scope).
- **RESP3 required.** Infinispan RESP rejects RESP2; the proxy negotiates RESP3 upstream
  (`protocol_version: RESP3`), which requires Envoy ≥ 1.40 (absent from 1.36/1.37/1.38).
- **Fail-soft on discovery gaps.** If Envoy has not yet discovered topology, routing falls back
  rather than pinning; owner-pinning resumes once `membership_healthy` reflects the cluster size.
- **Segment sizing MUST be a power of two.** Infinispan enforces this for RESP caches — a
  non-power-of-two count is rejected at cache creation with `ISPN000965: Relation between segment and
  slots only for power 2` (verified live: 300 and 17000 rejected; 256, 16384, 32768 accepted). There is
  **no ≤16384 cap on the segment count** (32768 is accepted); 16384 is the fixed CRC16 *slot* space, a
  separate concept. Use **256** unless you have a reason to change it.

## Troubleshooting

- **`membership_healthy: 0` / Envoy log `Unexpected response to cluster slot command: ["HTTP/1.1",...]`**
  — Envoy is hitting the shared port 11222 instead of the dedicated RESP port. Confirm
  `infinispan-resp-service.yaml` is applied and the Envoy seed address points at
  `infinispan-resp...:6379`.
- **`ERR unknown command 'HELLO'` / "Server closed the connection"** — the Envoy image lacks
  `protocol_version: RESP3` (you are on 1.36/1.37/1.38 or older). Use Envoy ≥ 1.40.2.
- **`CLUSTER SLOTS` shows `127.0.0.1`** — this is a `kubectl port-forward` (loopback) artifact. Query
  from another pod in-cluster and you will see routable pod IPs; in-cluster Envoy receives those.
- **`CLUSTER KEYSLOT` returns `ERR Key partitioner not configured properly`** — known; use the REST
  distribution oracle plus a local CRC16 computation for verification instead.

## Teardown

```bash
helm uninstall infinispan -n resp-demo
kubectl delete -f deploy/resp-proxy/envoy-deployment.yaml
kubectl delete -f deploy/resp-proxy/envoy-config.yaml
kubectl delete -f deploy/resp-proxy/infinispan-resp-service.yaml
kubectl delete -f deploy/resp-proxy/namespace.yaml
# If you created a dedicated kind cluster for this:
# kind delete cluster --name <name>
```
