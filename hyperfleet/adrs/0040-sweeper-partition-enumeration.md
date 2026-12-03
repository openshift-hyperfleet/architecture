---
Status: Active
Owner: HyperFleet Architecture Team
Last Updated: 2026-12-02
---

# 0040 - Sweeper Partition Enumeration from Remaining Desires

## Context

The centralized Hub sweeper must discover desires left behind after a management cluster is fully decommissioned. A list derived only from live registrations or AuthConfig omits a partition once its registration is removed, even if apply, delete, or read records remain. Partitions are implicit groupings of desire records by `managementCluster`; they are not a separate registry. The [orphan-scan spike](../docs/spike-sweeper-orphan-scan.md#partition-enumeration) compares ways to discover these records while preserving partition isolation.

## Decision

The sweeper uses a dedicated metadata operation to list distinct partitions that still contain desire records.

- Add `GET /api/hyperfleet/desire-store/v1/partitions`, returning distinct partition identifiers represented by at least one `ApplyDesire`, `DeleteDesire`, or `ReadDesire`. Do not filter by registration, AuthConfig, active Applier, owner, or originating API-resource existence. Return identifiers only, without desire content or credentials.
- Use bounded, opaque keyset pagination in ascending bytewise lexicographic order. The [Detailed Design](../docs/desire-store-dd.md#sweeper-partition-enumeration) defines the response and cursor contract. The default page size is 100. The API accepts `limit` values from 1 through 1000 and returns HTTP 400 (Bad Request) for a value outside that range. Enumeration spans scheduled runs when a deadline interrupts a traversal. Resume that traversal from saved progress and start the next traversal at the first page to discover partitions inserted behind the cursor.
- Implement the query in the Desire Store API/Postgres data layer, outside the shared partition-scoped `SpecStore` interface. Add an explicit metadata operation to the sweeper's HTTP client. Do not introduce a partition registry, an empty/wildcard partition, direct database access for the sweeper, or enumeration methods in every store backend.
- Authenticate through the existing fleet base host using Hub TokenReview, and authorize only the exact deployed sweeper service-account identity. The signed Wristband must carry `hf_caller_class=fleet-scoped`, that sweeper's `hf_identity`, and `hf_operation=partition-list`, with no `hf_partition`. Both gateway and API must match the dedicated method/path and required identity/scope. Mixed metadata and partition claims are rejected.
- Every desire-record operation continues to require its existing non-empty partition claim and matching path. It must reject the metadata operation claim. Adapters and remote Appliers receive no enumeration permission; an ordinary partition-scoped Wristband does not authorize enumeration.

### Relationship to Existing Decisions and v1

This ADR partially supersedes the [partition requirement in ADR-0022](0022-api-mediated-desire-store-access.md#decision) and the [Gateway-to-API trust requirement in ADR-0029](0029-desire-store-authorization.md#gateway-to-api-trust) that every Wristband contain an authorized partition, **only for this metadata operation**. API-mediated access, signed Wristband trust, and all desire-record partition and caller rules remain in force.

Record a narrow additive exception to the Detailed Design's v1 compatibility rule: this one new operation and permission may be published in a subsequent minor specification release under `/v1`. It changes no existing caller's behavior or desire-record authorization. This is not a general exception for other operation or authorization changes. [Specification 0.2.0](https://github.com/openshift-hyperfleet/hyperfleet-desire-store-spec/blob/6474ebc035ce005d53aed9dc91e82c50382cf9bc/schemas/desire-store/openapi.yaml) already shipped without enumeration; the API contract and implementations still require follow-up changes under the [API-first decision](0003-openapi-first-contract.md).

### Decision Boundary

This records the partition-discovery, metadata-authorization, store-boundary, and compatibility decisions. Deletion confirmation after record recreation, destructive supersede of a replacement apply, safe cleanup of a read beside a confirmed delete, and cleanup of rows left after a management cluster is decommissioned remain [open safety gates in the spike](../docs/spike-sweeper-orphan-scan.md#review-and-implementation-gates). The spike records the [A1 target-identity invariant](../docs/spike-sweeper-orphan-scan.md#working-assumption-and-open-question) as supported by the reviewed API and adapter configurations, but its publication and enforcement remain open work. This ADR does not accept their destructive risks or select cancellation behavior. Enumeration does not prove source absence or remote deletion and cannot restore an unavailable Applier or confirm a delete after its Applier is removed. The [spike](../docs/spike-sweeper-orphan-scan.md#acceptance-criteria-mapping) tracks the remaining design and delivery work.

## Consequences

**Gains:**

- Residual partitions remain discoverable even after their registrations are removed, including partitions containing only delete or read records.
- Discovery uses the existing authenticated API boundary and the records that require cleanup, without maintaining a second registry.
- The new privilege exposes only partition identifiers. Desire-record authorization and the shared store interface retain their partition boundaries.

**Trade-offs:**

- The API, Postgres query, sweeper client, gateway policy, and published specification need coordinated additions. Service integration and gateway tests must prove enumeration and separation of metadata scope from record access; the existing store conformance suite does not cover this query.
- Distinct partition queries add database work. Their bounded query/index strategy and contention with Applier polls need validation against the actual schema and workload.
- Concurrent changes can defer discovery until the next scan. Empty partitions disappear from the list; the operation is not a registry or evidence that Kubernetes resources were deleted.
- Unconfirmed cleanup remains unresolved when its Applier is unavailable. No timeout or registration removal substitutes for deletion confirmation.
- Enumeration discovers decommissioned partitions but does not remove their remaining rows. The [binding lifecycle](../docs/desire-store-dd.md#partition-binding) covers registration and AuthConfig removal. Once the Applier is gone, new remote deletes can no longer be confirmed. Record the retention or removal policy and its owner in the [Desire Store Detailed Design](../docs/desire-store-dd.md#sweeper-partition-enumeration) once decided.

## Alternatives Considered

| Alternative | Why Not Selected |
| --- | --- |
| Finish cleanup before removing registration | Useful for orderly decommissioning, but cannot discover leftovers after failed or bypassed teardown or lost registration. It is insufficient as the sole discovery mechanism. |
| Combine cleanup before deregistration with enumeration of remaining rows | Compatible, but decommission coordination is not required to solve residual-partition discovery. It may be added separately using the same deletion-safety rules. |
| A new partition registry | Adds persistence and lifecycle coordination when remaining desire records already identify the partitions that need inspection. |
| Enumeration on the shared `SpecStore` interface | Requires coordinated memory, Redis, Postgres, client, and conformance changes for a Hub-only operation. A separate metadata query keeps existing clients partition-scoped. |
| Direct database scan by the sweeper | Violates API-mediated access and distributes database credentials and schema coupling to another service. |

## References

- [Sweeper Orphan-Scan spike](../docs/spike-sweeper-orphan-scan.md)
- [Desire Store Detailed Design](../docs/desire-store-dd.md#sweeper-partition-enumeration)
- [Desire Store Architecture Overview](../docs/desire-store-hld.md)
- [Desire Store Test Plan](../docs/e2e-testing/desire-store-test-plan.md#sweeper-privileges)
