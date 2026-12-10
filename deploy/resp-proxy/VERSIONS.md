# Pinned versions (T002, SC-004)

All external dependencies used by the how-to, pinned for reproducibility. Values marked
**[VALIDATED LIVE]** were proven on kind (k8s v1.33.1) on 2026-12-09; see
`specs/001-resp-proxy-howto/research.md` ("✅ WORKING CONFIGURATION").

| Component | Pin | Source | Notes |
|-----------|-----|--------|-------|
| Infinispan Helm repo | `openshift-helm-charts` → `https://charts.openshift.io/` | OpenShift Helm Charts | Chart distributed here. |
| Infinispan chart | `infinispan@0.9.0` | `helm search repo openshift-helm-charts/infinispan` | ✅ **[VALIDATED LIVE]** Chart name is `openshift-helm-charts/infinispan` (not `-infinispan`). `0.9.0` → appVersion `16.2`. |
| Infinispan server image | `quay.io/infinispan/server:16.2` → reports **16.2.3** | quay.io | ✅ **[VALIDATED LIVE]** Floating `16.2` ran as 16.2.3; pin the immutable patch once confirmed on quay.io. |
| Envoy image | `envoyproxy/envoy:v1.40.2` | Docker Hub / `envoyproxy/envoy` | ✅ **[VALIDATED LIVE]** owner-pinning works on this **released** image (latest as of 2026-10-27). Requires `protocol_version: RESP3` (RedisProxy) — **absent from 1.36/1.37/1.38**, **present from the 1.40 line** (confirmed via `envoy --mode validate` → OK and a live SET/GET + owner-pinning run). Pin **≥ 1.40.2**. |
| `kubectl` | pin to your cluster's minor (e.g. `v1.3x.y`) | — | — |
| `helm` | `v3.1x.y` (tested with 4.2.2) | — | — |
| `redis-cli` | `7.x` (RESP3-capable) | redis | ✅ **[VALIDATED LIVE]** with valkey-cli 9.1.4. Infinispan RESP requires **RESP3**; use `redis-cli -3`. |
| Local Kubernetes | `kind vX.Y.Z` **or** `minikube vX.Y.Z` | — | ✅ **[VALIDATED LIVE]** on kind 0.29 / k8s v1.33.1. The how-to is vendor-neutral. |

> **No unreleased dependencies remain.** Envoy's `protocol_version: RESP3` is now in released Envoy
> (≥ 1.40); the whole stack runs on stable, released artifacts. Pin concrete patch tags (`<patch>`
> placeholders) when validating on your cluster.
