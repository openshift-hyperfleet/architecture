---
Status: Active
Owner: HyperFleet Architecture Team
Last Updated: 2026-12-09
---

# Gateway Authentication Design

**Jira**: [HYPERFLEET-1636](https://redhat.atlassian.net/browse/HYPERFLEET-1636)

**Implements**: [ADR-0043: A Single Authentication Model](../adrs/0043-single-authentication-model.md)

**Related**: [ADR-0034: Gateway Authentication Modes and Wristband Trust](../adrs/0034-gateway-authentication-modes.md) (superseded in part by ADR-0043), [ADR-0035: Mode-Aware E2E Authentication](../adrs/0035-e2e-mode-aware-authentication.md), [ADR-0037: Human and Machine Identities in E2E Authentication](../adrs/0037-e2e-human-and-machine-identities.md), [ADR-0029: Desire Store Authorization](../adrs/0029-desire-store-authorization.md), [Multi-Tenant Identity and Authorization Design](multi-tenant-identity-authz-design.md)

## Table of Contents

- [Problem Statement](#problem-statement)
- [How](#how)
  - [Authentication model](#authentication-model)
  - [Scheme selection](#scheme-selection)
  - [Request path](#request-path)
  - [Wristband](#wristband)
  - [Internal TLS](#internal-tls)
  - [E2E client contract](#e2e-client-contract)
- [Design Trade-offs](#design-trade-offs)
- [Alternatives](#alternatives)
- [References](#references)

## Problem Statement

[ADR-0020](../adrs/0020-envoy-authorino-api-gateway.md) establishes Envoy and Authorino as the API authentication gateway. [ADR-0043](../adrs/0043-single-authentication-model.md) decides the single authentication model and the Wristband trust contract.

This document describes the authentication flow, trust boundaries, deployment risks, and E2E client contract for the general API gateway. The Desire Store gateway ([ADR-0029](../adrs/0029-desire-store-authorization.md)) is a separate deployment with its own trust contract. Implementation details are maintained in [hyperfleet-infra](https://github.com/openshift-hyperfleet/hyperfleet-infra).

## How

### Authentication model

HyperFleet has one authentication model ([ADR-0043](../adrs/0043-single-authentication-model.md)): Authorino authenticates every caller at the gateway and issues a Wristband, and the API validates the Wristband and takes caller identity from its `sub` claim.

Tenant isolation requires enabled API tenant enforcement; the API resolves tenant context from validated Wristband claims. Deployment configuration is maintained in [hyperfleet-infra](https://github.com/openshift-hyperfleet/hyperfleet-infra).

### Scheme selection

The `Authorization` scheme selects one Authorino authentication method. Methods do not run in priority order.

| Request header | Validation |
|----------------|------------|
| `Authorization: ServiceAccount <token>` | Kubernetes TokenReview, then the machine allow-list |
| `Authorization: Bearer <token>` | OIDC validation: signature, issuer, audience, and expiry |
| Missing, empty, or any other scheme | Request denied |

The gateway rejects missing or unknown schemes and machine callers outside the allow-list.

Explicit scheme selection replaced priority-ordered Authorino identity methods. Depending on issuer configuration, a ServiceAccount token can satisfy both the TokenReview and OIDC methods. The evaluation order can then classify a machine caller as a human caller. The scheme makes the caller's intent explicit and removes the ordering dependency.

### Request path

```mermaid
flowchart TD
    subgraph Callers["Callers"]
        H["Human caller<br/>Authorization: Bearer OIDC token"]
        M["Sentinel and Adapters<br/>Authorization: ServiceAccount token"]
    end

    E["Envoy<br/>strips configured identity and tenant headers"]
    F["Authorino"]
    K["Kubernetes API"]
    O["OIDC issuer"]
    A["hyperfleet-api Pod"]

    H -->|"Bearer"| E
    M -->|"ServiceAccount"| E
    E -->|"authorization over internal TLS"| F
    F -->|"ServiceAccount scheme: TokenReview, then allow-list"| K
    F -->|"Bearer scheme: OIDC validation"| O
    F -->|"allow: Wristband plus tenant headers"| E
    E -->|"internal TLS: Bearer Wristband"| A
    A -.->|"JWKS fetch over TLS"| F
```

Request handling:

1. Envoy removes the configured identity and tenant headers before authorization runs.
2. Authorino validates the request with the method selected by the `Authorization` scheme.
3. On success, Authorino issues a short-lived Wristband. Envoy replaces the client credential with `Bearer <Wristband>` and rejects the request with `403` when no Wristband was issued.
4. The API validates the Wristband as described in [Wristband](#wristband).

> **Note:** Envoy always strips a fixed list of identity and tenant headers before authorization; a deployment can only extend the list. The API ignores identity and tenant headers and reads only the validated Wristband, so a forged header cannot change tenant scope or system classification.

### Wristband

| Property | Value |
|----------|-------|
| Issuer | Authorino |
| Lifetime | Short-lived; configured by the deployment |
| Authorization context | Caller identity, audience, system classification, and tenant context |

- **`sub`** is the caller identity the API uses. For a ServiceAccount caller it is the service account username; for a human caller it is the validated identity from the OIDC token.
- **`hf_system`** is a constant set by the gateway per authentication method, not a value taken from the caller's claims. The `ServiceAccount` scheme sets `true`; the `Bearer` scheme sets `false`.

The API validates the Wristband's issuer, audience, signature, and required expiration, trusting Authorino as its only issuer. It maps configured tenant claims to tenancy key/value pairs and reads `hf_system` for the system-caller bypass. It ignores tenant and system headers and, for tenant-scoped callers, rejects missing required or invalid dimensions, so forged headers cannot change tenant scope or system classification. System callers take the `hf_system` bypass and skip tenant validation.

Wristband trust depends on protection of the signing key. Any principal that can read the key can mint a Wristband with arbitrary claims.

### Internal TLS

The solid path shows current traffic. The dashed path shows the decided entry point ([ADR-0036](../adrs/0036-management-cluster-ingress-tls-termination.md)).

```mermaid
flowchart LR
    C["Client"]
    E["Envoy"]
    F["Authorino"]
    A["hyperfleet-api"]

    C -->|"HTTP today"| E
    C -.->|"HTTPS"| E
    E -->|"TLS"| F
    E -->|"TLS"| A

```

| Hop | Today | Notes |
|-----|-------|-------|
| Client to Envoy | HTTP (HTTPS decided) | [ADR-0036](../adrs/0036-management-cluster-ingress-tls-termination.md) |
| Envoy to Authorino | TLS | Envoy validates Authorino's server certificate |
| Envoy to API | TLS | Envoy validates the API's server certificate |
| API to Authorino JWKS | TLS | The API validates Authorino's server certificate |

TLS-protected hops use server TLS only. There is no mTLS: no component presents a client certificate.

### E2E client contract

The E2E runner runs outside the cluster. Its tenant model must match the deployment. It uses two identity classes ([ADR-0037](../adrs/0037-e2e-human-and-machine-identities.md)):

- **Human:** normal API operations. Each test process mints a token for one default human from `hyperfleet-mock-oidc`, the Mock OIDC Issuer in the E2E Run Namespace. It reaches the issuer through the Kubernetes API server service proxy. Mock tokens last 600 seconds. The runner gets a new token 30 seconds before the old one expires. 30 seconds is the runner's HTTP timeout, so a token cannot expire during a request.
- **Machine:** Kubernetes service account tokens. The test adapters send their projected tokens; the machine-auth specs obtain tokens through the TokenRequest API.

Each identity class sends its scheme:

| Identity class | Scheme |
|----------------|--------|
| Human (normal API calls) | `Bearer <mock OIDC token>` |
| Machine (test adapters, machine-auth specs) | `ServiceAccount <token>` |

Human token flow:

```mermaid
sequenceDiagram
    participant R as E2E runner
    participant K as Kubernetes API server<br/>service proxy
    participant M as hyperfleet-mock-oidc
    participant E as Envoy
    participant F as Authorino
    participant A as hyperfleet-api

    R->>K: POST token request<br/>Host: in-cluster issuer host
    K->>M: forward to /default/token
    M-->>K: human token, iss = in-cluster issuer
    K-->>R: human token
    R->>E: Authorization: Bearer mock OIDC token
    E->>F: authorization check
    F->>F: OIDC validation: signature, issuer, audience, expiry
    F-->>E: allow: Wristband
    E->>A: Authorization: Bearer Wristband
```

The runner sets the `Host` header of the token request to the issuer's in-cluster host, because the issuer builds the token's `iss` claim from it.

The `hyperfleet-e2e` suite exercises client authentication through the deployed gateway and API. The `hyperfleet-infra` gateway suite tests gateway authentication and authorization behavior. The repositories maintain the detailed test coverage.

## Design Trade-offs

- **Scheme selection.** Each `Authorization` scheme selects an authentication method, but clients must use the scheme for their identity class.
- **Wristband depends on Authorino availability.** Every request needs Authorino to issue a Wristband and the API to have Authorino's verification keys available.
- **Tenant context trust.** The API uses signed Wristband claims, but still trusts Authorino and the Wristband signing key.
- **No mTLS.** Server TLS authenticates the server to the client. Any pod that can reach a Service port can still open a connection; the NetworkPolicy, not the certificate, enforces which pods may connect.
- **Plaintext client hop.** Until the Envoy Gateway's 443 listener ships ([ADR-0036](../adrs/0036-management-cluster-ingress-tls-termination.md)), credentials cross the client-to-Envoy hop in plain HTTP outside the cluster.

## Alternatives

| Alternative | Why Rejected |
|-------------|--------------|
| **Priority-ordered Authorino identity methods** | A token can satisfy multiple methods, so evaluation order can misclassify a machine caller as a human caller. |
| **mTLS between gateway and API** | Adds client certificate lifecycle management while the NetworkPolicy restricts which pods can connect. Server TLS allows Envoy to authenticate the API server. |
| **Re-encrypt at the ingress now** | Decided by [ADR-0036](../adrs/0036-management-cluster-ingress-tls-termination.md): no fronting ingress. |

## References

- [ADR-0043: A Single Authentication Model](../adrs/0043-single-authentication-model.md)
- [ADR-0020: Envoy and Authorino as the API Authentication Gateway](../adrs/0020-envoy-authorino-api-gateway.md)
- [ADR-0018: E2E JWT/TLS Architecture](../adrs/0018-e2e-jwt-tls-architecture.md)
- [ADR-0034: Gateway Authentication Modes and Wristband Trust](../adrs/0034-gateway-authentication-modes.md)
- [ADR-0035: Mode-Aware E2E Authentication](../adrs/0035-e2e-mode-aware-authentication.md)
- [ADR-0037: Human and Machine Identities in E2E Authentication](../adrs/0037-e2e-human-and-machine-identities.md)
- [ADR-0029: Desire Store Authorization](../adrs/0029-desire-store-authorization.md)
- [Multi-Tenant Identity and Authorization Design](multi-tenant-identity-authz-design.md)
