---
Status: Active
Owner: HyperFleet Architecture Team
Last Updated: 2026-12-07
---

# 0041 — MCE Alignment: An Operand That Uses the Platform's Machinery

## Context

HyperFleet is being productized into MCE, so an MCE hub is the primary deployment target. MCE-NEXT — the next-generation management platform — will land in ACM eventually, But the extension contract [FM-97](https://redhat.atlassian.net/browse/FM-97) was blocked on is deferred, and the "one shared store owned by the core platform" premise is not something HyperFleet can build on today. ADR-0019's partner-facing operator packaging no longer matches the deployment reality. And the last delivery decision, ADR-0030, retired the external Maestro stack only to replace it with a bespoke one — a desire-store service and per-partition Applier, both ours to operate.

Three facts shape this decision. An MCE hub already ships delivery machinery — a klusterlet on every managed cluster, ManifestWork objects on the hub, all operated by the platform — and it ships ingress and authentication: the Router serving Routes with cluster-managed certificates, and hub OAuth with TokenReview and OIDC. It also ships an inventory: search v2, whose collector runs on every managed cluster watching resources, whose indexer lands them in PostgreSQL on the hub, and whose query API serves them with RBAC. The API's own gateway (the ADR-0020 family) lost its internal traffic with the one-binary rearchitecture — Sentinel and the adapters are in-process now — so only external callers remain, and the long-term user-facing gateway is Fleet API's to build, not HyperFleet's. And HyperFleet must also run where no MCE exists: development, CI, and day-0 on a laptop.

## Decision

HyperFleet aligns with MCE and stops building parallel infrastructure:

- **Residency: engine operand.** HyperFleet deploys as an engine operand of MCE — the way `hive`, `assisted-service`, and `hypershift` deploy through the engine today — with its own relational store on the hub. Assisted-service is the precedent: a Postgres-backed engine service on an MCE hub.
- **Delivery: the platform's machinery.** Work reaches management clusters as ManifestWork via klusterlet, not through a service of our own. ADR-0030 rejected ManifestWork for exposing the hub's kube-apiserver beyond the hub boundary. The exposure does not disappear — the klusterlet's connection to the hub is how MCE works, present on every managed cluster regardless of HyperFleet. What changes is that HyperFleet introduces no bespoke cross-cluster path: it accepts the platform's existing boundary.
- **One binary everywhere.** Without MCE, the same binary runs standalone on a laptop: embedded store, no Helm, no separate Postgres, from a terminal or under podman, delivering over direct kubeconfig. A fleet-hub shape is a future possibility — riding MCE-NEXT once it lands in ACM.
- **Status: the platform's inventory.** Status conditions for platform-visible resources — HostedCluster, NodePool — are read from the inventory (search v2), not reconciled back through a channel of HyperFleet's own. Chain preconditions query the inventory's API on the hub; HyperFleet's own status reporting shrinks to HyperFleet-internal state (chain progress, placement decisions). The status source is a port like the transport: the inventory in MCE mode, direct reads over kubeconfig in laptop mode.
- **Exposure: the platform's ingress and authentication.** The API is exposed hub-natively, following the assisted-service precedent: a Route on the hub's Router with cluster-managed TLS; humans and CI authenticate via hub OAuth/OIDC, machine callers via serviceaccount tokens; the API validates caller tokens itself and keeps tenant-scoped authorization internal. The gateway's header-stripping is replaced by a simpler rule, enforced by the API: caller-supplied identity and tenant headers are ignored — tenant scope derives solely from the validated token. For humans, that means the token's groups: the API maps configured hub groups to tenant dimensions, as `tenant_claims` mapped issuer claims before. The machine allowlist moves from the gateway's AuthConfig to API-layer policy: the API admits the service accounts it configures and rejects valid tokens from all others — admission is no longer the edge's job. Operation-level authorization moves to API-layer policy with the allowlist: destructive operations — force-delete — are gated on a caller classification the API grants by configuration — hub groups for humans, allowlist entries for machines — not by the retired edge. The laptop mode has no edge. This supersedes the gateway family — [ADR-0020](0020-envoy-authorino-api-gateway.md) (the Envoy/Authorino gateway and its trust contract), [ADR-0034](0034-gateway-authentication-modes.md) (authentication modes and the wristband, which existed to trust an edge HyperFleet no longer runs), [ADR-0036](0036-management-cluster-ingress-tls-termination.md) (the private ingress form), and [ADR-0038](0038-gateway-certificate-rotation.md) (rotation for the self-managed edge — the Router rotates certificates itself).

Delivery goes through a narrow **transport port** in the core, so no delivery detail reaches the adapter SPI. Two-channel split, both legs platform machinery in MCE mode: the transport carries intent only — placement, upgrades, configuration changes, all rare, as ManifestWork; status for platform-visible resources flows up through the inventory's collector, which watches and batches changes near-real-time into its own PostgreSQL, and HyperFleet reads it on demand. ManifestWork objects stay few and stable; status storage for platform-visible resources is the inventory's, not HyperFleet's Postgres. Within a single ManifestWork, apply and delete consistency is the platform's — the work's spec is the desired set, and the klusterlet reconciles toward it. Ordering across works belongs to chain sequencing, not the transport.

In the MCE mode:

- **Coexistence with MCE's existing HCP offering.** Existing HostedCluster flows keep working untouched; HyperFleet does not replace day-one single-MC HCP — although it can absorb or supersede it in the future.
- **Seam discipline.** Lifecycle records key to the ManagedCluster identity for enrolled clusters and never couple to ManagedCluster CR internals. Import machinery stays OCM's: HyperFleet records lifecycle for enrolled clusters and does not own cluster identity; HyperFleet-created clusters register into MCE by the existing auto-import pattern.
- **MCE-NEXT stays a path, not a dependency.** The identity seam is the only thing a future migration would touch; nothing is designed for it.

## Consequences

**Gains:**

- No bespoke delivery service to operate; the engine slot replaces ADR-0019's operator work.
- The laptop runs what the SKU runs — the same binary at zero machinery.
- Hub etcd churn stays bounded by design, not by tuning.
- Zero ingress machinery to operate on someone else's hub; TLS and certificate lifecycle are cluster-managed.
- Status for platform-visible resources leaves HyperFleet's store: the collector is watch-driven per managed cluster where reconcile-and-report would have been per-resource writes through HyperFleet's own API, and the inventory's PostgreSQL is built and sized for fleet-wide collection.

**Trade-offs:**

- ManifestWork's storage and status semantics are the platform's design, inherited with adoption — not ours to change.
- The inventory is eventually consistent — watch-driven with seconds of batching — and chain preconditions must tolerate that; generation-gated drift detection is the backstop for staleness. Its per-kind property extraction must cover the conditions HyperFleet reads: hypershift kinds need collector transforms (collection is configuration, properties are upstream JSONPath entries) — a prerequisite, not a given.
- The inventory sits in the critical path for cluster lifecycle — an observability-grade component acquiring a control-loop consumer; its availability becomes HyperFleet's status availability in MCE mode.
- Own store means own backup and operations story — settled by precedent, but ours to run.
- An operand slot for HyperFleet needs upstream MCE work if none exists.
- Two modes to test and keep working today; a third if the fleet hub materializes.
- External API consumers hold hub-recognized identities until Fleet API provides the user-facing surface — a heavier ask for partner systems than a purpose-built edge.
- No authorization at the edge: the API becomes its own enforcement point, and the wristband trust contract goes with it.
- The E2E authentication records (ADR-0018, ADR-0035, ADR-0037) describe the superseded gateway modes and get reworked with the E2E framework — not superseded here.

## Alternatives Considered

| Alternative | Why Rejected |
|-------------|--------------|
| Keep the desire store and Applier (ADR-0030) | A bespoke service of the exact shape ADR-0030 retired Maestro to avoid; its boundary objection inverts once hub-resident |
| MCE operand only, no laptop mode | Development, CI, and day-0 would depend on an MCE installation — the laptop and the SKU must run the same binary |
| Helm deployment for the without-MCE mode | The mode's point is zero machinery — no chart to operate, no database to run; a binary under podman |
| OLM operator ([ADR-0019](0019-package-hyperfleet-as-operator.md)) | The engine slot covers the productized mode and the bundled binary covers the rest — the operator's contract work buys nothing either needs |
| Wait for MCE-NEXT's extension contract | No ACM timeline to wait on |
| GitOps-deployed application | Wrong layer — engines on a hub are operands, not applications |
| Consume a platform-owned store | No platform store exists on MCE, and hub etcd is the wrong store for lifecycle churn |
| Direct kubeconfig everywhere | Credential storage and rotation on the hub plus inbound access to every management cluster — the sprawl Maestro existed to avoid |
| Keep the private gateway on the hub (the ADR-0020/0036 family) | A private ingress and auth stack on a cluster that already has both — the parallel infrastructure this record exists to reject |
| Route into Envoy + Authorino (hybrid) | Keeps the trust contract but adds a proxy and an auth operand for a job that shrank to token validation |
| Wait for Fleet API before exposing anything | HyperFleet needs an edge now, and hub-native is the cheapest one that survives Fleet API's arrival unchanged |
| Parse ManifestWork status for conditions | Per-work and field-selected — the exact cherry-picking ADR-0030 rejected; work status says "applied," not "what it became" |
| Adapters reconcile status back through HyperFleet's API | Per-resource writes scaling with fleet × reconcile frequency, and code HyperFleet owns — the inventory already does this watch-driven |
| Build a bespoke status store | A parallel-inventory service on a hub that ships one — the same parallel infrastructure this record rejects |

## References

- [ADR-0030 — Desire-Based Remote Delivery](0030-desire-based-remote-delivery.md) — superseded by this record
- [ADR-0019 — Package HyperFleet as a Kubernetes Operator](0019-package-hyperfleet-as-operator.md) — deferred by this record
- [ADR-0020 — Envoy and Authorino as the API Authentication Gateway](0020-envoy-authorino-api-gateway.md) — superseded by this record
- [ADR-0034 — Gateway Authentication Modes and Wristband Trust](0034-gateway-authentication-modes.md) — superseded by this record
- [ADR-0036 — Management-Cluster Ingress and TLS Termination](0036-management-cluster-ingress-tls-termination.md) — superseded by this record
- [ADR-0038 — Gateway Certificate and Key Rotation](0038-gateway-certificate-rotation.md) — superseded by this record
- [FM-97 — Cluster Lifecycle Management for Supported OpenShift Platforms](https://redhat.atlassian.net/browse/FM-97)
