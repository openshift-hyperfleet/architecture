---
Status: Active
Owner: HyperFleet Architecture Team
Last Updated: 2026-12-09
---

# Architecture Decision Records (ADRs)

> This directory contains Architecture Decision Records (ADRs) for HyperFleet. Each ADR captures a significant decision, why it was made, and what was rejected.

---

## When to Write an ADR

Write an ADR when a decision:

- Affects multiple components or teams
- Is hard to reverse
- Has meaningful trade-offs between alternatives
- Would leave future contributors wondering "why did they do it this way?"

Do **not** write an ADR for implementation details, config changes, or decisions that are obvious from the code.

---

## Naming Convention

```text
NNNN-short-title.md
```

Examples: `0001-use-cloudevents-for-adapter-pulses.md`, `0002-sentinel-pull-model.md`

Numbers are sequential. Use the next available number.

---

## Template

Copy this into your new ADR file:

```markdown
---
Status: Proposed | Active | Deprecated
Owner: <team>
Last Updated: YYYY-MM-DD
---

# NNNN — Title of Decision

## Context

What is the problem or situation forcing this decision?
One short paragraph.

## Decision

What did we decide? State it plainly.

## Consequences

**Gains:** What becomes easier or better.
**Trade-offs:** What becomes harder or worse.

## Alternatives Considered

| Alternative | Why Rejected |
|-------------|--------------|
| Option A    | Reason       |
| Option B    | Reason       |
```

---

## ADR Index

For sweeper partition enumeration, [ADR-0040](0040-sweeper-partition-enumeration.md#relationship-to-existing-decisions-and-v1) narrows the partition requirements in ADR-0022 and ADR-0029.

Issuer publication uses ADR-0042 because ADR-0041 was already proposed in [PR #283](https://github.com/openshift-hyperfleet/architecture/pull/283).

Gateway image sourcing uses ADR-0044 because ADR-0043 was already proposed in [PR #281](https://github.com/openshift-hyperfleet/architecture/pull/281).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-cloudevents-as-event-format.md) | CloudEvents as the Inter-Component Event Format | Active | 2026-04-15 |
| [0002](0002-pluggable-message-broker-library.md) | Pluggable Message Broker via hyperfleet-broker Library | Active | 2026-04-15 |
| [0003](0003-openapi-first-contract.md) | OpenAPI 3.0 as the System Contract (API-First Development) | Active | 2026-04-15 |
| [0004](0004-sentinel-stateless-polling-architecture.md) | Sentinel as a Stateless Polling Reconciliation Loop | Active | 2026-04-15 |
| [0005](0005-config-driven-adapter-framework.md) | Config-Driven Adapter Framework (Single Binary, Multiple Deployments) | Active | 2026-04-15 |
| [0006](0006-cel-expression-engine.md) | CEL as the Shared Expression Evaluation Engine | Active | 2026-04-15 |
| [0007](0007-conditions-based-status-model.md) | Kubernetes-Style Conditions-Based Status Model | Active | 2026-04-15 |
| [0008](0008-dynamic-status-aggregation.md) | Dynamic Status Aggregation (Compute on Write) | Active | 2026-04-16 |
| [0009](0009-uuid-v7-resource-identifiers.md) | UUID v7 for Cluster and NodePool Identifiers | Active | 2026-04-15 |
| [0010](0010-jsonb-provider-agnostic-spec.md) | JSONB for Provider-Agnostic Cluster and NodePool Spec Storage | Active | 2026-04-15 |
| [0011](0011-testcontainers-for-integration-tests.md) | Testcontainers for Integration Tests | Active | 2026-04-16 |
| [0012](0012-hard-delete-mechanism-after-adapter-reconciliation.md) | Hard-Delete Ownership and Execution | Proposed | 2026-04-23 |
| [0013](0013-force-delete-scope-db-only.md) | Force Delete Scope: Database-Only | Proposed | 2026-05-01 |
| [0014](0014-konflux-build-and-release.md) | Konflux for Container Image Build and Release | Active | 2026-04-21 |
| [0015](0015-eventual-consistency-for-read-path.md) | Eventual Consistency for the API Read Path | Active | 2026-05-08 |
| [0016](0016-helm-oci-distribution.md) | Helm OCI Distribution via Konflux | Active | 2026-05-11 |
| [0017](0017-adapter-error-taxonomy.md) | Selective Message Acknowledgment in Adapters | Active | 2026-05-25 |
| [0018](0018-e2e-jwt-tls-architecture.md) | E2E JWT/TLS Architecture | Active | 2026-11-10 |
| [0019](0019-package-hyperfleet-as-operator.md) | Package HyperFleet as a Kubernetes Operator | Proposed | 2026-08-11 |
| [0020](0020-envoy-authorino-api-gateway.md) | Envoy and Authorino as the API Authentication Gateway | Active | 2026-11-05 |
| [0021](0021-oci-external-platform.md) | External Platform for the Guest in OCI Hosted Clusters | Active | 2026-09-01 |
| [0022](0022-api-mediated-desire-store-access.md) | API-Mediated Desire Store Access | Active | 2026-09-10 |
| [0023](0023-oci-managed-postgresql.md) | OCI Database with PostgreSQL as the Managed Instance for the Oracle Deployment Path | Active | 2026-09-09 |
| [0024](0024-oke-load-balancer-security-nsg.md) | Dedicated Network Security Group for OKE Load Balancer Traffic | Active | 2026-09-15 |
| [0025](0025-oci-operand-image-delivery.md) | Image Sourcing and Supply Chain for the OCI Operands | Active | 2026-09-18 |
| [0026](0026-co-located-service-databases-shared-postgres-isolation.md) | Co-Located Service Databases on Shared Postgres: Isolation Model | Active | 2026-10-01 |
| [0027](0027-tenant-dimension-cardinality.md) | Mixed Tenant Dimension Cardinality: Owner-Inherited Child Tenancy and an Unscoped Referencer Check | Active | 2026-09-30 |
| [0028](0028-apply-delete-ordering.md) | Serialize Apply Then Delete | Active | 2026-10-05 |
| [0029](0029-desire-store-authorization.md) | Desire Store Authorization | Active | 2026-10-08 |
| [0030](0030-desire-based-remote-delivery.md) | Desire-Based Remote Delivery | Active | 2026-10-15 |
| [0031](0031-broker-postgres-event-log.md) | Event Log with Per-Subscription Cursors as the Broker's PostgreSQL Backend | Active | 2026-10-29 |
| [0032](0032-broker-transport-shared-postgres.md) | The Shared PostgreSQL Instance as the Broker's Transport | Active | 2026-10-29 |
| [0033](0033-postgres-transport-security.md) | PostgreSQL Transport Security: Server Identity Verification for Direct Connections | Active | 2026-11-03 |
| [0034](0034-gateway-authentication-modes.md) | Gateway Authentication Modes and Wristband Trust | Active | 2026-11-02 |
| [0035](0035-e2e-mode-aware-authentication.md) | Mode-Aware E2E Authentication | Active | 2026-11-10 |
| [0036](0036-management-cluster-ingress-tls-termination.md) | Management-Cluster Ingress and TLS Termination | Active | 2026-11-20 |
| [0037](0037-e2e-human-and-machine-identities.md) | Human and Machine Identities in E2E Authentication | Active | 2026-11-10 |
| [0038](0038-gateway-certificate-rotation.md) | Gateway Certificate and Key Rotation | Active | 2026-11-11 |
| [0039](0039-desire-store-gateway-reachability-tls-trust.md) | Desire Store Gateway Reachability and TLS Trust | Active | 2026-11-24 |
| [0040](0040-sweeper-partition-enumeration.md) | Sweeper Partition Enumeration from Remaining Desires | Active | 2026-12-02 |
| [0042](0042-management-cluster-issuer-publication.md) | Publish Management-Cluster Issuers at the Hub | Active | 2026-12-04 |
| [0043](0043-single-authentication-model.md) | A Single Authentication Model: Authorino at the Edge, Wristband Trust at the API | Active | 2026-12-09 |
| [0044](0044-gateway-operand-image-sourcing.md) | Gateway Operand Images from Red Hat Sources | Proposed | 2026-12-14 |
