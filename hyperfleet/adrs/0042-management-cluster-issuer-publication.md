---
Status: Active
Owner: HyperFleet Architecture Team
Last Updated: 2026-12-04
---

# 0042 — Publish Management-Cluster Issuers at the Hub

## Context

The remote Applier presents a projected service-account token. [ADR-0029](0029-desire-store-authorization.md) binds its issuer, subject and audience to one partition. [ADR-0039](0039-desire-store-gateway-reachability-tls-trust.md) gives the Applier a path to the gateway. An OCI or on-premises issuer can still be unreachable from the hub when Authorino needs a new signing key.

## Decision

The hub serves one read-only HTTPS discovery document and public JSON Web Key Set (JWKS) per approved registration. Its dedicated Desire Store Authorino discovers keys at that publication and checks the token's exact registered issuer. The management cluster retains the private signing keys.

For a reachable issuer the hub imports public material from the administrator-approved source in the background. For an unreachable issuer the management-cluster operator exports it through the authenticated registration handoff, including on rotation. Only the registration elected by the binding reconciler can publish. The hub checks provenance, issuer identity and signing-key ownership before accepting an update. It retains key ownership across retirement and registration deletion. The [detailed design](../docs/desire-store-dd.md#issuer-publication-and-onboarding) defines the limits, TLS trust and onboarding check.

## Consequences

Both topologies support cold discovery while the source is offline. The hub must keep the read service available, protect the writer and its durable key-ownership records, and deliver the publication CA to its verifiers. An unannounced source rotation can interrupt that issuer's access until the hub accepts the new keys. A change to the advertised signing algorithms also requires fresh discovery on every serving verifier.

## Alternatives Considered

| Alternative | Reason for choosing hub publication |
|-------------|-------------------------------------|
| Give Authorino the original issuer URL | A private issuer can be unreachable on a cache miss. Even an independently reachable provider can change its keys before the hub checks them against other registrations. |
| Configure every cluster to issue tokens under a hub-controlled URL | Requires control over the platform's service-account issuer and can change the identity of existing workloads. Publishing under a separate lookup URL preserves a unique existing issuer. |
| Copy a key set at enrollment only | The first rotation requires an update path anyway. Removing a key from a file also gives no proof that a verifier has revoked the binding. |
