---
Status: Active
Owner: HyperFleet Architecture Team
Last Updated: 2026-12-09
---

# 0043 — A Single Authentication Model: Authorino at the Edge, Wristband Trust at the API

## Context

[ADR-0034](0034-gateway-authentication-modes.md) decides that each deployment selects one of four authentication modes (`NONE`, `API`, `EDGE`, `EDGE+API`) through `AUTH_MODE`. The operator never fully offered that choice. The operator's `HyperFleetConfig` carries no mode field and requires `authentication.identityProviders` with at least one `https` issuer ([HYPERFLEET-1534](https://redhat.atlassian.net/browse/HYPERFLEET-1534)) — the operator will deploy only the `EDGE+API` model, and its gateway and API wiring are tracked in [HYPERFLEET-1534](https://redhat.atlassian.net/browse/HYPERFLEET-1534) and [HYPERFLEET-1950](https://redhat.atlassian.net/browse/HYPERFLEET-1950), not yet merged. [HYPERFLEET-1910](https://redhat.atlassian.net/browse/HYPERFLEET-1910) then removed `AUTH_MODE` from `hyperfleet-infra` ([PR #138](https://github.com/openshift-hyperfleet/hyperfleet-infra/pull/138)), leaving the former `EDGE+API` model as the only one the code renders. The records and the code now disagree; this record closes the gap.

## Decision

HyperFleet has one authentication model, formerly named `EDGE+API`:

- All API traffic passes through Envoy, which strips the identity and tenant headers the API trusts.
- Authorino authenticates every caller and issues a Wristband. Service account callers pass Kubernetes TokenReview and the machine allow-list; the authorization scheme selects the authentication method.
- The API validates the Wristband's issuer, audience, signature and required expiration, takes caller identity from `sub`, tenant context from configured claims, and the system-caller bypass from `hf_system`. It ignores unsigned identity and tenant headers.
- Internal gateway hops use server TLS, not mTLS.

No deployment selects an authentication mode. There is no unauthenticated, API-only or edge-only path for API traffic. The unauthenticated ACME solver route on the HTTP listener ([ADR-0036](0036-management-cluster-ingress-tls-termination.md)) is not API traffic.

The model is the safest of the four ADR-0034 described, because both boundaries verify. Authorino authenticates at the edge, and the API independently validates a signed credential: a request that bypasses the gateway carries no Wristband and fails validation, and a forged header cannot grant tenant scope or system identity because the API does not read unsigned headers for them. The NetworkPolicy, not validation, confines which workloads can reach the API directly.

### Relationship to ADR-0034

This record replaces ADR-0034's mode table and every statement that a deployment selects a mode, including the `EDGE+API` production-default rule and the development-only `NONE` rule. The following parts of ADR-0034 remain in force, now unconditionally: the Wristband trust contract (validation does not re-verify the original client credential), Envoy header stripping, the TokenReview and machine allow-list scheme for service account callers, and server TLS on internal hops. ADR-0034's qualification of [ADR-0020](0020-envoy-authorino-api-gateway.md)'s header stripping remains in force. Its relaxation of Authorino authenticating every caller is superseded by this record.

## Consequences

**Gains:** The records match the code, and there is one authentication path to test and maintain instead of four. The configuration surface shrinks: `AUTH_MODE` is gone. The operator and `make`-driven deployment paths are meant to deploy the same model once HYPERFLEET-1534 and HYPERFLEET-1950 land. Defense in depth is retained: both the gateway and the API verify.

**Trade-offs:** Every deployment requires an identity provider; an environment without one cannot deploy, and there is no opt-out. Every request depends on Authorino availability and on the API having the Wristband verification keys.

## Alternatives Considered

| Alternative | Why Rejected |
|-------------|--------------|
| Keep the four modes | The operator never expressed a mode; three of the four existed only in `hyperfleet-infra`'s Makefile and Helmfile layer. Four paths meant a four-way test matrix for one shipped configuration. |
| Make authentication optional in the operator CR | Would reintroduce `NONE` and `API` as partner-facing choices and weaken the default posture. The CR's v1alpha1 commitment is that `authentication` is required. |
| `EDGE` only (drop API-side Wristband validation) | The API would trust unsigned headers for identity and tenant scope, and a request that bypasses the gateway would reach an API that validates nothing. |
| `API` only (drop Authorino at the edge) | Caller authentication moves into the API, losing the edge enforcement boundary and the guaranteed header stripping in front of it. |

## References

- [ADR-0034: Gateway Authentication Modes and Wristband Trust](0034-gateway-authentication-modes.md) — the superseded mode decision
- [ADR-0020: Envoy and Authorino as the API Authentication Gateway](0020-envoy-authorino-api-gateway.md)
- [Gateway Authentication Design](../docs/gateway-authentication-design.md)
- [hyperfleet-infra PR #138](https://github.com/openshift-hyperfleet/hyperfleet-infra/pull/138) — the implementing change (HYPERFLEET-1910)
- [HYPERFLEET-1958](https://redhat.atlassian.net/browse/HYPERFLEET-1958)
- [HYPERFLEET-1959](https://redhat.atlassian.net/browse/HYPERFLEET-1959)
