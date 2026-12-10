# Infinispan RESP cluster behind a stock Envoy Redis proxy

Route **Redis/RESP** traffic from a plain, single-endpoint client to the **primary-owner node** of each
key in an [Infinispan](https://infinispan.org/) cluster — using a **stock [Envoy](https://www.envoyproxy.io/)
proxy**, on Kubernetes or OpenShift, with **no custom build and no Infinispan code change**. It's
configuration, not code.

Infinispan's RESP endpoint already speaks the Redis Cluster protocol (`CLUSTER SLOTS`, CRC16 slots), and
Envoy ships a built-in Redis proxy (`redis_proxy` + `envoy.clusters.redis`) that natively understands it. Put
the two together and a "dumb" single-endpoint client gets owner-pinned routing for free.

> ✅ **Status:** validated end-to-end on a local Kubernetes cluster (kind) with **Infinispan 16.2.3** and
> released **Envoy ≥ 1.40.2** (the `protocol_version: RESP3` field it relies on is present from the Envoy
> 1.40 line). See [`deploy/resp-proxy/VERSIONS.md`](deploy/resp-proxy/VERSIONS.md) for pinned versions.

## Who this is for

Engineers who want a plain Redis client (one that does **not** do client-side cluster discovery) to reach an
Infinispan RESP cluster deployed on Kubernetes/OpenShift and still land on the right owner node. Smart Redis
cluster clients already route to owners on their own and don't need this proxy.

## Start here 👉 the base how-to

**[docs/how-to/resp-proxy-on-kubernetes.md](docs/how-to/resp-proxy-on-kubernetes.md)** — the main guide.
Deploy a 3-node Infinispan RESP cluster, put a stock Envoy Redis proxy in front of it, and verify that
`SET`/`GET` are routed to each key's primary owner. Plaintext, no auth — the clearest path to understanding
how the routing works. Runs in about half an hour from a clean machine.

## Add security

The base guide is intentionally plaintext. Two companion guides add security on top of the same routing,
each for a different trust boundary — pick the one that matches your deployment:

- **[Downstream TLS + password](docs/how-to/resp-proxy-tls-auth-on-kubernetes.md)** — encrypts and
  password-protects the **client ↔ Envoy** hop only; the in-cluster Envoy ↔ Infinispan hop stays plaintext.
  Use when the external client connection is the only leg that crosses a trust boundary (e.g. Envoy and
  Infinispan share a trusted network).

- **[Production security — TLS + auth on both hops](docs/how-to/resp-proxy-tls-auth-both-hops-on-kubernetes.md)** —
  encrypts and authenticates **both** hops *and* has Infinispan enforce authentication, so the data store
  isn't open on the network even to in-cluster callers. The recommended model for production; includes a
  production-readiness checklist.

## What's in here

```text
docs/how-to/     the three guides above
deploy/resp-proxy/   the Kubernetes manifests they apply (Infinispan values, Envoy config/deployment,
                     the dedicated RESP service, and the TLS+auth variants) + VERSIONS.md (pinned versions)
```

## How it works, in one paragraph

Infinispan exposes RESP on a **dedicated port (6379)** so Envoy's cluster-discovery connection isn't
misclassified as HTTP on the shared port. Envoy's `envoy.clusters.redis` polls `CLUSTER SLOTS` to learn the
slot→owner map, and `redis_proxy` computes `CRC16(key) % 16384` to forward each command to that key's owner.
Both sides use the same hashing, so non-hashtag keys pin identically. If topology is briefly unknown the
proxy forwards anyway (any Infinispan node can serve any key) — routing is a latency optimization, never a
correctness dependency. Details, caveats (hashtag keys, multi-key commands), and verification steps are in
the base how-to.

## Upstream projects

- **Infinispan** — https://infinispan.org/ (RESP endpoint docs: https://infinispan.org/docs/)
- **Envoy** — https://www.envoyproxy.io/ (`redis_proxy` filter + `envoy.clusters.redis`)

## Provenance

These guides and manifests were produced and **validated end-to-end on kind** as part of the
infinispan-resp-proxy work, then extracted into this standalone project for sharing. The configuration here
is the same validated configuration that was proven to route to the correct owners.

## Publish to GitHub

This project is ready to publish as a public repository. From the project root:

```bash
git add -A
git commit -m "Infinispan RESP cluster behind a stock Envoy Redis proxy"

# Option 1 — GitHub CLI (creates the repo and pushes in one step):
gh repo create infinispan-resp-envoy-howto --public --source=. --push

# Option 2 — plain git (create the empty repo on GitHub first, then):
git branch -M main
git remote add origin git@github.com:<your-account>/infinispan-resp-envoy-howto.git
git push -u origin main
```

## License

Licensed under the [Apache License 2.0](LICENSE).
