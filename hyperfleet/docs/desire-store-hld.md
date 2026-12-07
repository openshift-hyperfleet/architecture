---
Status: Active
Owner: HyperFleet Architecture Team
Last Updated: 2026-12-04
---

# Desire Store Architecture Overview

## Table of Contents

- [Related Documents](#related-documents)
- [Purpose and Scope](#purpose-and-scope)
- [Architecture](#architecture)
  - [Request Flow](#request-flow)
- [Callers and Boundaries](#callers-and-boundaries)
- [Trust Boundaries and Partition Isolation](#trust-boundaries-and-partition-isolation)
- [Remote Applier Authentication](#remote-applier-authentication)
  - [Credential Source](#credential-source)
  - [Key Trust](#key-trust)
- [Identity-to-Partition Binding](#identity-to-partition-binding)
- [Desire Store API Hosting](#desire-store-api-hosting)
- [Transport](#transport)
- [Database Protection and Partition Isolation](#database-protection-and-partition-isolation)
- [Capacity and Rate Limits](#capacity-and-rate-limits)
- [AuthConfig Impact](#authconfig-impact)

## Related Documents

- [ADR-0022: API-Mediated Desire Store Access](../adrs/0022-api-mediated-desire-store-access.md)
- [ADR-0020: Envoy and Authorino API Gateway](../adrs/0020-envoy-authorino-api-gateway.md)
- [Remote Applier Connectivity and Partition-Scoped Access to Postgres](spike-remote-applier-postgres-access.md)
- [SPIKE: Evaluate Desire Store Transport Overhead](spike-desire-store-transport.md)
- [ADR-0029: Desire Store Authorization](../adrs/0029-desire-store-authorization.md)
- [ADR-0040: Sweeper Partition Enumeration](../adrs/0040-sweeper-partition-enumeration.md)
- [Desire Store Detailed Design](desire-store-dd.md)

## Purpose and Scope

The Desire Store is a rebuildable delivery channel between Adapters running on the Hub cluster and Appliers running on management clusters. This document describes the high-level architecture, trust boundaries, callers, and major decisions. The [Detailed Design](desire-store-dd.md) defines the API behavior.

## Architecture

```mermaid
flowchart LR
    subgraph MC["Remote management cluster"]
        MCISS["Management-cluster service-account JWT issuer"]
        AP["Remote Applier"]
        MCISS -.->|"short-lived projected token"| AP
    end

    subgraph HUB["Hub trust boundary"]
        PUB["Per-registration HTTPS discovery and public keys"]
        HISS["Hub Kubernetes service-account JWT issuer"]
        AD["Adapter"]
        GC["Centralized sweeper"]
        OP["Hub HyperFleet operator"]
        AC["Operator-managed AuthConfig"]
        GW["Dedicated Envoy + Authorino gateway"]
        DS["Desire Store API service"]
        PG[("Private Postgres")]

        HISS -.->|"projected token"| AD
        HISS -.->|"projected token"| GC
        HISS -.->|"projected token"| OP
        AD -->|"API request"| GW
        GC -->|"partition metadata listing; partition-scoped cleanup"| GW
        OP -->|"reconcile caller and partition policy"| AC
        AP -->|"HTTPS via the hub public entry; TLS verified against the distributed CA bundle; no DB credentials"| GW
        GW -->|"signed Wristband with identity and operation-specific scope"| DS
        GW -.->|"read AuthConfig policy"| AC
        DS -->|"service database role"| PG
    end

    MCISS -.->|"background import or authenticated registration handoff"| PUB
    GW -.->|"resolve issuer JWKS (cached or refresh)"| PUB
```

### Request Flow

```mermaid
sequenceDiagram
    participant AP as Remote Applier
    participant ENV as Envoy
    participant AUTH as Authorino
    participant ISS as Hub issuer publication
    participant API as Desire Store API
    participant PG as Postgres

    AP->>ENV: HTTPS request with projected management-cluster JWT
    ENV->>ENV: Strip client identity, caller-class, partition, and x-wristband headers
    ENV->>AUTH: Authorize request
    AUTH->>AUTH: Select per-partition AuthConfig by hostname
    Note over AUTH, ISS: Authorino uses cached keys when possible. A refresh reads the Hub publication even if the source issuer is offline.
    opt Cold key lookup or refresh
        AUTH->>ISS: Fetch published JWKS
        ISS-->>AUTH: Return JWKS or report failure
    end
    AUTH->>AUTH: Validate issuer, signature, audience, subject, and token age
    alt Invalid credential
        AUTH-->>ENV: Deny request
        ENV-->>AP: Reject request
    else Valid credential
        AUTH->>AUTH: Evaluate selected AuthConfig authorization policy
        alt Matching policy
            AUTH->>AUTH: Create signed Hub Wristband with trusted claims
            AUTH-->>ENV: Allow and return trusted identity, partition, and signed Wristband
            ENV->>API: Forward signed Wristband to the API
            API->>API: Validate Wristband signature and claims
            API->>API: Authorize from signed caller and partition claims
            API->>PG: Query only the trusted partition
            PG-->>API: Return partition-scoped result
            API-->>AP: Return API response
        else No matching policy
            AUTH-->>ENV: Deny request
            ENV-->>AP: Reject request
        end
    end
```

## Callers and Boundaries

| Caller | Location | Main responsibility |
|--------|----------|---------------------|
| Adapter | Hub | Writes desired state and cleanup records. |
| Remote Applier | Management cluster | Reads desires and writes status. |
| Centralized sweeper | Hub | Lists partitions with remaining desires, then inspects and cleans up records through partition-scoped routes. |
| HyperFleet operator | Hub | Reconciles remote caller identities and partition mappings. It is not a Desire Store data caller. |

The gateway authenticates each Desire Store data caller and provides its caller class in the signed Wristband. [ADR-0029](../adrs/0029-desire-store-authorization.md) defines caller authorization and partition-selection rules; the [Detailed Design](desire-store-dd.md#authconfig-structure-and-reconciliation) defines the concrete AuthConfig, gateway, and API configuration used to enforce them.

[ADR-0040](../adrs/0040-sweeper-partition-enumeration.md) records option 2 for partition discovery: the sweeper lists distinct partition identifiers from remaining apply, delete, and read records, including fully decommissioned partitions absent from registrations. This API/Postgres metadata query is separate from the shared partition-scoped store interface. Only the exact sweeper identity can use `GET /api/hyperfleet/desire-store/v1/partitions`, with `hf_operation=partition-list` and no `hf_partition` in its Wristband. Metadata scope grants no desire-record access; each subsequent record request requires its own partition scope. The endpoint still requires a specification release and implementation. Discovery does not establish that an origin is absent or a remote object is deleted, and it does not remove rows left after an Applier is decommissioned; the [orphan-scan spike](spike-sweeper-orphan-scan.md#review-and-implementation-gates) tracks the remaining cleanup-safety and row-retention decisions.

## Trust Boundaries and Partition Isolation

The Hub and each management cluster are separate trust boundaries. Remote management clusters reach the Desire Store gateway through the hub's public entry, with privacy enforced by trust rather than network topology: the gateway serves an internal-CA certificate that clients verify against the bundle distributed at onboarding, and the gateway authenticates every request ([ADR-0039](../adrs/0039-desire-store-gateway-reachability-tls-trust.md)). Deployments that require network privacy pin the same hostnames and certificate to a private path.

## Remote Applier Authentication

Remote Applier authentication and partition binding are defined in [ADR-0029](../adrs/0029-desire-store-authorization.md). This section summarizes the resulting trust and deployment implications.

### Credential Source

Use projected Kubernetes service-account JWTs issued by the management cluster. This avoids distributing Hub or database credentials to management clusters. The Hub trusts only registered management-cluster service-account identities.

**Alternatives:**

- **OCI workload identity:** Not selected because it couples the design to one cloud IAM system.
- **Hub-minted bearer credentials:** Not selected because they require a separate issuance and renewal service.

**Trade-off:** The Hub must trust each registered management-cluster issuer, but no Hub or database credentials are distributed to management clusters.

**Acceptable because:** Projected tokens avoid distributing Hub credentials, while the Hub's issuer, audience, and service-account subject checks limit trust to registered identities.

### Key Trust

The Hub publishes each registered issuer's discovery document and public keys at a dedicated HTTPS location. It imports keys from a reachable source in the background or receives an authenticated export from the management-cluster operator. Authorino fetches from that hub location and validates the original issuer in the Applier token. Initial discovery failure denies access for that issuer. A later refresh failure denies requests that need unavailable keys, while otherwise valid tokens using already trusted keys can still verify. See [ADR-0042](../adrs/0042-management-cluster-issuer-publication.md) and the [onboarding contract](desire-store-dd.md#issuer-publication-and-onboarding).

Issuer selection must avoid trying unrelated AuthConfig entries for each request. JWKS refresh must be bounded and cancellation-aware to prevent request fan-out across management-cluster issuers.

The high-level issuer, key, and Wristband trust model is defined by [ADR-0029](../adrs/0029-desire-store-authorization.md). The [Detailed Design](desire-store-dd.md#authorization-and-trust) defines the concrete validation configuration, token lifetimes, caching, and revocation behavior.

**Alternative:** Authorino could fetch directly from a reachable provider. A provider can rotate in a key before the Hub has checked its ownership across registrations. A private issuer also needs a way to deliver updates when the Hub cannot reach it.

**Trade-off:** Onboarding and rotation depend on timely imports, a reachable hub publication and TLS trust on the dedicated Authorino. Changing the advertised signing algorithms requires every serving verifier to reload discovery. The Hub retains key ownership after registration deletion. Revocation depends on AuthConfig reconciliation. The gateway issues the Wristband and the API verifies it.

**Acceptable because:** OIDC discovery supports issuer-managed key rotation, while the signed Wristband gives the API a trusted identity and partition even if the network boundary is bypassed.

## Identity-to-Partition Binding

The Hub operator manages AuthConfig entries that map each remote Applier identity to exactly one management-cluster partition, as defined in [ADR-0029](../adrs/0029-desire-store-authorization.md). Existing issuer, audience, and JWKS settings do not define that binding; the operator and gateway configuration must add it.

**Trade-off:** Operator-managed AuthConfig avoids a runtime registry lookup, but requires new dynamic reconciliation and timely propagation of onboarding, replacement, and revocation changes.

**Acceptable because:** Authorino supports live AuthConfig reconciliation, so the operator can manage partition policy without adding a separate registry service once the required per-cluster support is implemented.

## Desire Store API Hosting

The Desire Store API is a dedicated Hub service behind its own Envoy and Authorino gateway. This separates Desire Store traffic, scaling, rollout, and service-level failure behavior from the general API. It uses a dedicated `desire_store` database on the shared Postgres instance, as defined by [ADR-0026](../adrs/0026-co-located-service-databases-shared-postgres-isolation.md). A separate Postgres instance is a future option, not the default.

**Alternative:** Host the endpoints in the existing API, but this would couple Desire Store traffic and failures to the general API's resources and releases.

**Trade-off:** A dedicated service adds another deployable and its own gateway configuration. A [NetworkPolicy](https://redhat.atlassian.net/browse/HYPERFLEET-1613) is required to restrict API ingress to its Envoy gateway, but enforcement depends on the cluster network plugin. The signed Wristband provides defense in depth when NetworkPolicy is missing or not enforced. This does not isolate shared Postgres capacity.

**Acceptable because:** Independent scaling, rollout, and service-level failure isolation are more valuable than the additional stateless service and gateway operations.

## Transport

Versioned REST/JSON over HTTPS, confirmed by the [transport evaluation](spike-desire-store-transport.md). REST keeps the service stateless and fits the bounded Desire Store operations and gateway model.

**Alternatives:**

- **gRPC:** May reduce message size and serialization overhead, but adds protocol and schema-management complexity. The evaluation found the savings are not needed.
- **Watch/long-poll:** May reduce repeated polling, but adds long-lived connection, timeout, and reconnect complexity.

**Trade-off:** REST polling is simple to operate and retry, but repeated polls increase gateway and API request volume when no desires have changed.

**Acceptable because:** The bounded operations fit request/response semantics, and REST reuses the existing HTTP gateway model while avoiding gRPC schema-management and watch/long-poll connection complexity. The evaluation's modeled egress fits the budget on hub worker nodes sized at 4 or more OCPUs, with list responses returning references rather than kubeContent.

**Planning workload:** the [workload model](desire-store-api-postgres-spike.md#load-and-isolation) estimates 10,000 management-cluster partitions, one Applier poll per partition every 5 seconds, and 10 desires per partition. This represents approximately 2,000 applier passes/sec. [HYPERFLEET-1743](https://redhat.atlassian.net/browse/HYPERFLEET-1743) evaluated the payload and transport overhead against this workload.

## Database Protection and Partition Isolation

The API service enforces a trusted, non-empty partition scope before every desire-record data-layer operation. Only the separately authorized [partition metadata query](../adrs/0040-sweeper-partition-enumeration.md) has no target partition; it returns identifiers and cannot access desire content. The service uses a dedicated database role restricted to the `desire_store` database. Direct database access from Appliers or the sweeper is not permitted.

**Alternatives:**

- **Postgres row-level security:** Provides an independent database check.
- **Per-partition sessions or credentials:** Isolates access at the database connection level.

**Trade-off:** Service-layer enforcement is simpler to operate and test, but it relies on correct application predicates. RLS adds transaction and connection-pooling complexity, while per-partition sessions or credentials add onboarding, rotation, and revocation work for every management cluster.

**Acceptable because:** Gateway authentication and network policy restrict access to the API, while partition isolation depends on the mandatory service-layer checks. A defect in those checks could expose multiple partitions. RLS can be added if security review, compliance, or implementation complexity requires an independent database control.

## Capacity and Rate Limits

Use layered protection at the gateway and API. Limit invalid traffic before authorization, apply caller-class and partition limits after authorization, and cap concurrent Desire Store database work so one caller cannot starve the rest of the fleet.

**Alternatives:**

- **Shared global rate limiter:** Provides fleet-wide quotas but adds another distributed dependency and availability concern.
- **Postgres-only protection:** Protects the database but does not prevent gateway or API resources from being exhausted first.

**Trade-off:** Local gateway limits protect each replica but cannot guarantee an exact fleet-wide quota across replicas. Stronger global quotas would add operational and availability complexity.

**Acceptable because:** Layered local limits and API concurrency protection provide a stateless starting point without adding a global rate-limit service. Numeric limits and shared-Postgres capacity remain follow-up validation work.

End-to-end transport and gateway capacity validation, including shared-Postgres contention, will use the [planning workload](desire-store-api-postgres-spike.md#load-and-isolation) before implementation limits are finalized.

## AuthConfig Impact

[ADR-0022](../adrs/0022-api-mediated-desire-store-access.md) governs API-mediated Desire Store access and mandatory partition enforcement. [ADR-0020](../adrs/0020-envoy-authorino-api-gateway.md)'s Envoy/Authorino security model applies to the dedicated Desire Store gateway, while [ADR-0029](../adrs/0029-desire-store-authorization.md) defines caller classes, partition scope, and signed Wristband authorization. [ADR-0040](../adrs/0040-sweeper-partition-enumeration.md) narrows their universal partition requirement only for sweeper metadata enumeration. For every Desire Store data caller, the API authorizes from signed Wristband claims; injected partition headers are not authoritative. The [Detailed Design](desire-store-dd.md#authconfig-structure-and-reconciliation) defines the AuthConfig structure and required operator/gateway changes.
