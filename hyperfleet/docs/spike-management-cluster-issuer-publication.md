---
Status: Active
Owner: HyperFleet Architecture Team
Last Updated: 2026-12-04
---

# Spike on Management-Cluster Issuer Publication

[HYPERFLEET-1834](https://redhat.atlassian.net/browse/HYPERFLEET-1834) decides how the Desire Store gateway obtains the public keys for a remote Applier's projected Kubernetes service-account token. The [Desire Store epic](https://redhat.atlassian.net/browse/HYPERFLEET-1518) requires that identity to authorize exactly one registered partition.

## Decision

Serve a hub-local HTTPS copy of discovery metadata and public signing keys for every registration. A reachable issuer supplies the copy through background fetches. An unreachable issuer supplies it through an authenticated export. The same dedicated Authorino reads the hub copy for cold discovery and later key refreshes. [ADR-0042](../adrs/0042-management-cluster-issuer-publication.md) records the decision. The [detailed design](desire-store-dd.md#issuer-publication-and-onboarding) owns the onboarding contract.

```mermaid
flowchart LR
    S["Reachable issuer or provider endpoint"] -->|"Hub imports public documents in background"| V
    P["Private issuer"] -->|"Local read"| M["Management-cluster operator"]
    M -->|"Authenticated export at enrollment and rotation"| V
    subgraph HUB["Hub trust boundary"]
        V["Validate source, registration and public keys"] --> H["Per-registration HTTPS publication"]
        A["Dedicated Desire Store Authorino"] -->|"Discover and refresh"| H
        G["Desire Store gateway"] -->|"Check projected token"| A
    end
    R["Remote Applier"] -->|"Outbound HTTPS to partition hostname"| G
```

## Topology and source selection

Use the [reachability model from HYPERFLEET-1866](spike-desire-store-gateway-connectivity-tls.md#reachability-model-for-issuer-publication). A path from the Applier to the gateway establishes only the data path. The hub may have no route back to an unpeered OCI network or an on-premises site.

| Deployment | How to populate and refresh the hub publication |
|------------|-------------------------------------------------|
| Hub-reachable management cluster | Enroll the issuer's exact HTTPS URL and approved key endpoint. A background importer retrieves both with certificate and hostname verification. If they require credentials the importer lacks, use the authenticated export. |
| OCI with provider-hosted discovery | OKE can publish both documents independently of the cluster API when OIDC Discovery is enabled on an eligible VCN-native enhanced cluster. Verify enablement, the projected token's actual issuer, and reachability of the advertised key endpoint before selecting background import. An unpeered cluster can still qualify. See [Oracle's OKE discovery requirements](https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/contengOpenIDConnect-Discovery.htm). |
| Private OCI or on-premises issuer | The management-cluster operator reads local discovery and the advertised public JWKS with its local identity. Send the export outbound to the hub registration intake or carry an authenticated export through the disconnected handoff. Repeat for every key-set update. The hub serves both documents while the source is unreachable. See [Kubernetes service-account issuer discovery](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/#service-account-issuer-discovery). |

A site with no internet can use a private data path and a disconnected registration handoff. A site with no HTTPS data path to the hub at all cannot operate a remote Applier under [1866's unsupported topologies](spike-desire-store-gateway-connectivity-tls.md#unsupported-topologies). A site that cannot deliver key updates cannot sustain authentication through rotation.

## Publication lifecycle

- **Bootstrap.** The hub administrator binds one registration UID, its expected issuer and its authorized source. For background imports, approve the discovery and JWKS destinations and their TLS trust before fetching, including any redirect destination. For exports, the authenticated handoff gives the management-cluster operator the UID and current enrollment generation. The administrator pins that publisher's verification key through the handoff, independently of the candidate service-account keys.
- **Transfer a private issuer's update.** The management-cluster operator signs an export containing the UID, enrollment generation, exact issuer, increasing revision, source discovery document and public JWKS. Connected sites send it outbound over HTTPS to the registration intake. For disconnected sites a hub administrator imports the same signed package. In both cases the hub verifies the signature against the enrolled publisher key. Replacement of that key requires a fresh authenticated handoff. The Applier's token is never a publication credential.
- **Accept an update.** Only the registration elected by the operator can claim keys or publish. Apply the [intake limits and durable key-ownership checks](desire-store-dd.md#import-limits-and-key-ownership) to both delivery paths. Compare the source issuer exactly. Preserve the approved signing algorithm list in discovery and construct `jwks_uri` from the hub base and registration UID.
- **Make it visible.** Recheck the elected registration, UID and enrollment at commit time. Serialize the key-ownership check with that commit. For signed exports, accept an identical retry as a no-op and reject an older revision or different content at the same revision. For background imports, serialize fetches per registration and discard results from a superseded enrollment. Standard JWKS has no source revision counter. Readers keep the last accepted revision until the complete replacement is available.
- **Rotate a key.** Stage the old and new public keys together and acknowledge the accepted revision, including at disconnected sites. With an already advertised algorithm, a fresh token can trigger JWKS retrieval for the new key. Confirm acceptance before retiring the old public key. Keep it published through the expiry of its last tokens plus clock skew. Its ownership record survives retirement.
- **Change the advertised algorithms.** Kubernetes derives `id_token_signing_alg_values_supported` from the source keys. Authorino's omitted `jwt.ttl` disables periodic discovery refresh. A JWKS refresh alone cannot add a newly advertised algorithm to a running verifier. When this list changes, the hub operator rolls the dedicated Authorino after publishing the new metadata. Keep the old algorithm and key available through the overlap. Verify fresh discovery of the new list on every serving replica. For a planned switch, verify a projected token signed with the new algorithm through each replica before completing cutover. If the source has only one active signer, stage discovery first, retain rollback capability, and perform the token check immediately after switching. Reconcile removals the same way after old tokens expire. This rollout affects all bindings on the dedicated instance and is needed only for discovery changes. [Kubernetes metadata](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/serviceaccount/openidmetadata.go#L215-L227), [Authorino cache settings](https://github.com/Kuadrant/authorino/blob/v0.28.0/api/v1beta3/auth_config_types.go#L404-L408), [go-oidc algorithm selection](https://github.com/coreos/go-oidc/blob/v3.14.1/oidc/verify.go#L137-L145).
- **Handle unannounced rotation.** Monitor the source check, accepted revision and last successful refresh per registration. A provider can start using a new key or algorithm before the hub receives it. Requests using it can fail until publication succeeds and serving verifiers have loaded any changed discovery metadata.
- **Replace or revoke.** On an issuer/partition reassignment, withdraw the old binding and invalidate its publication authorization before activating the replacement. An export for a deleted registration cannot populate a new registration with the same name. On suspected compromise, remove the registration/binding and verify denial through the gateway under the [existing revocation contract](desire-store-dd.md#token-lifetime-and-revocation-behavior). Deleting a published key alone leaves verifier caches outside the operator's control.

## Why use a hub copy for reachable issuers too?

Direct discovery at an independently hosted provider is the simplest reachable case. It also lets the verifier learn a replacement key before the hub has checked who else owns that key. A single hub publication gives both topologies the same activation and refresh checks at the cost of a hub writer, an available HTTPS read endpoint and a propagation delay. A one-time JWKS Secret leaves rotation dependent on an unspecified second delivery. Reconfiguring all source clusters to issue tokens for new hub URLs requires control over their signing configuration.

The [current registration renderer](https://github.com/openshift-hyperfleet/hyperfleet-operator/blob/defe1dc1304800a651ccef3878836cf9125372f2/internal/component/desirestore/authconfig.go#L92-L113) sets both JWT fields from `spec.issuerURL`. The selected mechanism keeps that exact value in `jwt.issuer` and derives `jwt.issuerUrl` from the hub service and registration UID. Two clusters emitting the same `iss` still fail the existing uniqueness rule, even if they have different keys or publication paths. Their administrators need distinct token issuers before both can enroll.

In [Authorino v0.28.0](https://github.com/Kuadrant/authorino/blob/v0.28.0/pkg/evaluators/identity/jwt.go#L229-L251), separate values pin the expected token issuer and change how discovery is validated. The [OIDC dependency](https://github.com/coreos/go-oidc/blob/v3.14.1/oidc/oidc.go#L265-L285) skips its ordinary discovery-document issuer comparison in this mode. That is why the hub must authenticate the source, compare its document's issuer on every import and supply the advertised hub key URL itself. Neither a shared issuer alias nor a URL provided by the caller is a binding identity.

## Local verification

Two disposable Kubernetes v1.35.0 kind clusters supplied real kubelet-projected tokens for `system:serviceaccount:spike:applier`, audience `hyperfleet-desire-store` and a requested 600-second lifetime. The source cluster issued A's tokens with `iss=https://issuer-a.invalid`. The hub supplied B's independent issuer and hosted an HTTPS publication with a test CA, a dedicated Authorino v0.28.0, Envoy v1.39.1 and a test upstream. Each binding checked its host, exact issuer, audience, subject, partition path and token lifetime. The fixture copied public discovery and JWKS data and rewrote the advertised key URL to its hub location.

| Experiment | Observed outcome |
|------------|------------------|
| A's discovery document absent while B is published | A received HTTP 401. B received HTTP 200. Publishing A's document allowed A's next successful request to reach the upstream. |
| A's token on B's host, then A's token on A's host with B's partition path | HTTP 401 for the issuer mismatch and HTTP 403 for the path mismatch. |
| A's key endpoint unavailable after A had authenticated | A's existing token and B's independent token both continued to receive HTTP 200. |
| Rotate A's Kubernetes signing key from RSA to RSA, project a new token, stage the public key set, then stop the source control plane | The new token received HTTP 401 while its key was unavailable. B received HTTP 200. After publishing the staged key set, the first request with A's new token received HTTP 200. The hub publication logged a failed fetch of A's JWKS followed by a successful fetch, with no fetch for B in between. |
| Restart only Authorino in a separate cold-cache run while the source cluster is stopped | Both tokens received HTTP 200. The hub publication logged successful discovery and JWKS reads for A and B. |
| Point a fresh A binding at a service alias outside the publication certificate's SANs | A received HTTP 401 and Authorino logged the X.509 hostname mismatch. Restoring the correct hostname let the same token through with HTTP 200. B remained usable. |

For the rotation run, compare the verifier Pod UID, container restart counts and both binding AuthConfig resource versions before rotating and after the final request. All were unchanged and both containers had zero restarts. Only the source API server restarted to load its new signing key. This isolates request-time key pickup from a policy reconciliation or verifier restart, the unresolved case in the [earlier Authorino spike](spike-authorino-verification.md#36-jwks-refresh-behavior).

An HTTPS fixture exercised an algorithm change with the [go-oidc v3.14.1 verifier used by Authorino](https://github.com/Kuadrant/authorino/blob/v0.28.0/go.mod#L8-L13). Two independent verifier instances accepted RS256. After the fixture published both RS256 and ES256, both instances still rejected the ES256 token with their cached discovery metadata. After each performed fresh discovery, both accepted tokens signed with either algorithm. This was a library check. The multi-replica Authorino rollout remains a deployment test.

The two exported RSA key sets were each 474 bytes. A local preflight rejected a mismatched discovery issuer, a duplicate issuer, a duplicate partition and an already-owned key presented with a different `kid`. It accepted the independent registrations. A separate strict RSA input check retained the SHA-256 thumbprint across a `kid` change and rejected a noncanonical representation of the same public exponent before fingerprinting. The production writer still needs the boundary, concurrency and lifecycle tests below.

The upstream in this experiment returned a fixture response after Envoy authorization. Live OKE and customer networks, the production registration handoff, delivery of the gateway CA, the Wristband-to-API hop and the first real Applier list remain deployment validation. For onboarding, use the real list operation specified in the [detailed design](desire-store-dd.md#issuer-publication-and-onboarding).

## Implementation handoff

- [HYPERFLEET-1835](https://redhat.atlassian.net/browse/HYPERFLEET-1835) implements publication, its TLS trust and consumer-side verification. Coordinate binding activation with [HYPERFLEET-1975](https://redhat.atlassian.net/browse/HYPERFLEET-1975). Deliver the losing duplicate's export first in a test and verify that only the elected registration claims keys. Cover concurrent claims, replay, publisher continuity, and refusal to reassign a retired key after the old binding and all its caches are gone. Test changed `kid` and noncanonical key encodings. At the exact byte and key-count limits and one unit above them, check first import, preservation of a previous revision on rejection, and continued service for a second registration. Exercise a signing-algorithm change and publication CA rollover on multiple serving replicas.
- [HYPERFLEET-1836](https://redhat.atlassian.net/browse/HYPERFLEET-1836) documents the [onboarding checks](desire-store-dd.md#onboarding-checks), disconnected updates, re-registration and decommission. Record the real Applier's completed typed list after [REST runtime integration](https://redhat.atlassian.net/browse/HYPERFLEET-1839) and [gateway CA delivery](https://redhat.atlassian.net/browse/HYPERFLEET-1961). Keep bearer tokens out of that evidence.
- [HYPERFLEET-1833](https://redhat.atlassian.net/browse/HYPERFLEET-1833) owns repeatable gateway/Desire Store isolation E2E. After publication, disconnecting source A must still allow valid A and B requests. Withhold A's published JWKS when A needs an uncached key and verify A is denied while B succeeds. The [existing infrastructure helper](https://github.com/openshift-hyperfleet/hyperfleet-infra/blob/8c95bbc2805fd28a19917cfedff95f6eb4299fad/scripts/desire-store-cluster.sh#L3-L23) uses hub TokenReview and cannot exercise remote issuer publication.
