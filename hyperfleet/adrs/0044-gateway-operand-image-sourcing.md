---
Status: Proposed
Owner: HyperFleet Architecture Team
Last Updated: 2026-12-18
---

# 0044 — Gateway Operand Images from Red Hat Sources

## Context

[ADR-0036](0036-management-cluster-ingress-tls-termination.md) puts Envoy Gateway and its Envoy fleet in the operator bundle. The first bundle with the gateway operands failed the Conforma rule `olm.allowed_registries`, and the change was reverted. HyperFleet releases its bundle under the shared `app-interface-standard` policy, which accepts bundle images only from `registry.access.redhat.com/`, `registry.redhat.io/` and `quay.io/redhat-services-prod/`. The reverted bundle took the Envoy Gateway controller, the Envoy proxy and the rate-limit service from `docker.io/envoyproxy`. Red Hat ships no Envoy Gateway image. OpenShift Service Mesh (OSSM) builds Red Hat's Envoy and ships it only inside its proxy image, where `pilot-agent` manages it. A re-wrapped upstream image fails the base-image rule of the same policy. The [spike report](../docs/spike-gateway-image-compliance.md) holds the evidence for this record.

## Decision

HyperFleet keeps Envoy Gateway with the following images and gateway configuration.

- **Controller.** HyperFleet builds Envoy Gateway from the upstream source in Konflux, with the native FIPS 140-3 build of the [container image standard](../standards/container-image-standard.md#fips-compliant-builds). The source is a HyperFleet repository with the Containerfile and the `.tekton` pipelines. It holds the upstream project as a git submodule, pinned to a release commit. The same image runs the controller, the certgen Job and the shutdown-manager container in each proxy pod.
- **Proxy.** Every `EnvoyProxy` uses the unchanged OSSM proxy image `istio-proxyv2-rhel9`, pinned by digest. OpenShift Serverless runs this image in the same way. ROSA Clusters Service also deploys it unchanged. Envoy Gateway runs `envoy` directly, so `pilot-agent` does not run and istiod is not installed. OSSM does not support this use, so HyperFleet supports the proxy.
- **No rate-limit service.** HyperFleet uses local rate limits only. The Envoy Gateway configuration sets no global rate limit, so the rate-limit image is neither deployed nor listed.
- **Rate-limit response.** The 429 body is a local reply mapper added by an `EnvoyPatchPolicy`. The `BackendTrafficPolicy` `responseOverride` is not used, because the OSSM build has no `custom_response` filter and rejects the listener. The mapper uses `json_format`, puts the path without the query in `instance`, and matches only replies whose details are `local_rate_limited`.
- **Version rule.** Each Envoy Gateway minor targets one Envoy minor. HyperFleet ships an Envoy Gateway minor only with an OSSM proxy of that Envoy minor: v1.9 targets Envoy 1.39, which OSSM 3.5 ships. v1.10 targets Envoy 1.40, so HyperFleet stays on v1.9.x until OSSM ships Envoy 1.40. Each bump of either image reruns the trust-contract checks.

The bundle lists these gateway images; each matches an allowed prefix:

| Image | Runs as | Allowed prefix |
|-------|---------|----------------|
| `quay.io/redhat-services-prod/hyperfleet-tenant/hyperfleet/<Envoy Gateway component>@sha256:<digest>` | Controller, certgen Job, shutdown-manager | `quay.io/redhat-services-prod/` |
| `registry.redhat.io/openshift-service-mesh/istio-proxyv2-rhel9@sha256:ae0042b86a8eb4cbf5c784f24a4ddebfff23e69e972f812aa31f30e800f68954` (1.31.4, OSSM 3.5) | Envoy proxy | `registry.redhat.io/` |

The Authorino and cert-manager images are decided separately and are not listed here.

The answers of other teams to the [stakeholder briefs](../docs/spike-gateway-image-compliance.md#stakeholder-inquiry-brief-1-konflux-release-engineering-and-product-security) are recorded in [HYPERFLEET-2010](https://redhat.atlassian.net/browse/HYPERFLEET-2010):

- **Controller source (Brief 1, Q1 and Q2).** Konflux support recommends a build from source in the HyperFleet tenant. Konflux requires that HyperFleet owns the source repository and its `.tekton` directory. A fork is not required; a repository with an upstream git submodule is accepted, as in [`konflux-ci/buildah-container`](https://github.com/konflux-ci/buildah-container/) ([KFLUXSPRT-10072](https://redhat.atlassian.net/browse/KFLUXSPRT-10072), [Slack thread](https://redhat-internal.slack.com/archives/C04PZ7H0VA8/p1797441777606329)).
- **Binary copy (Brief 1, Q3).** Not applicable. HyperFleet ships the OSSM image unchanged, as decided above.
- **Release pipeline access.** The release service account `release-app-interface-prod` on `kflux-prd-rh02` had no secret with `registry.redhat.io` access ([KFLUXSPRT-10059](https://redhat.atlassian.net/browse/KFLUXSPRT-10059)). [konflux-release-data MR !26630](https://gitlab.cee.redhat.com/releng/konflux-release-data/-/merge_requests/26630) adds `registry-redhat-io-pull` to it.
- **Upstream Envoy exception (Brief 1, Q5).** Not needed. Konflux support states that an exception needs Product Security and management approval and is usually temporary. It prefers an own build.
- **Support of the OSSM Envoy (Brief 2, Q1).** OSSM ships Envoy only inside the Istio proxy and supports it only as Istio uses it (answer of 2026-12-09; [AAP-16257](https://redhat.atlassian.net/browse/AAP-16257)). HyperFleet is a managed service ([KFLUXMIG-1198](https://redhat.atlassian.net/browse/KFLUXMIG-1198)). AppSRE requires managed services to run Envoy from the OSSM proxy image, as a temporary solution until cluster-wide Gateway API and OSSM support ([ROSAENG-12662](https://redhat.atlassian.net/browse/ROSAENG-12662)). ROSA Clusters Service runs it this way ([ROSAENG-75034](https://redhat.atlassian.net/browse/ROSAENG-75034)). HyperFleet supports its own use of this Envoy. OpenShift Serverless, a product shipped to customers, uses it under a cross-product agreement with OSSM ([SRVKS-386](https://redhat.atlassian.net/browse/SRVKS-386)).

  These answers are pending and do not change the decision for the current release:

  - **Publication registry (Brief 1, Q4).** If partner installs require `registry.redhat.io`, the release path changes for every HyperFleet image, not only the gateway.
  - **Agreement with OSSM for partner installs.** Partner installs need a decision on a cross-product agreement with OSSM, like the one OpenShift Serverless has.
  - **End of the AppSRE temporary solution.** AppSRE tracks the replacement in [APPSRE-12416](https://redhat.atlassian.net/browse/APPSRE-12416) (Gateway API, release pending) and [APPSRE-12417](https://redhat.atlassian.net/browse/APPSRE-12417) (OSSM, waiting). Both cover AppSRE clusters. Whether they apply to HyperFleet's gateway is not confirmed.
  - **Proxy stability, FIPS and licensing (Brief 2, Q2 to Q4).** If a subscription does not cover the OSSM image on a target platform, HyperFleet builds its own Envoy for that platform. Until that build exists, HyperFleet can use upstream Envoy only with an approved exception. The exception names one image repository, an owner and an `effectiveUntil` date in a HyperFleet release policy.

## Consequences

**Gains:**

- Both proposed gateway image references match the allowed registry prefixes. A Konflux bundle run is still required.
- The trust contract of [ADR-0020](0020-envoy-authorino-api-gateway.md) is unchanged. On kind, chart v3 with the OSSM image passed all 27 checks with the OpenShift 4.21 CRDs. With the 4.20 and 4.22 CRDs, that combination passed 26 checks and skipped the timeout check. With the HyperFleet proxy image and 4.22 CRDs, v3 passed all 27 checks, including the timeout.
- Envoy security fixes come from OSSM releases. HyperFleet updates the proxy digest for each OSSM release.
- HyperFleet builds one gateway image. The proxy needs no HyperFleet build and no pull secret at build time.

**Trade-offs:**

- HyperFleet owns a Konflux build of a third-party project and its CVE rebuilds, as [ADR-0025](0025-oci-operand-image-delivery.md) does for the OCI operands.
- Envoy Gateway upgrades wait for an OSSM release with the matching Envoy minor. The OSSM build lacks 116 upstream Envoy extensions, so an Envoy Gateway feature that needs one is rejected at runtime.
- The 429 body is an `EnvoyPatchPolicy`, like the chart's pre-authorization limit; PR 381's operator had neither. Both depend on Envoy Gateway's generated listener layout. A patch that no longer matches only sets `Programmed=False` on the policy, so readiness must check it.
- HyperFleet supports a proxy it does not build. It cannot fix Envoy itself; fixes arrive only with OSSM releases.
- The release pipeline reads the proxy image from `registry.redhat.io`, so its service account needs the pull secret above.
- OKE needs a pull secret for the proxy image, as for the Authorino and cert-manager images. The controller image is in HyperFleet's public release repository and needs none.
- The gateway's OpenShift floor is 4.20. Envoy Gateway v1.9 is tested on Kubernetes 1.33 to 1.36 ([compatibility matrix](https://gateway.envoyproxy.io/news/releases/matrix/)). OpenShift 4.20 ships Kubernetes 1.33, 4.19 ships 1.32 and 4.18 ships 1.31. On 4.18, the ingress operator manages Gateway API v1.0.0 CRDs when the GatewayAPI feature is enabled. No run used 4.18 or 4.19, so the floor marks an untested range, not a known failure. [ADR-0019](0019-package-hyperfleet-as-operator.md) targets 4.18 for the operator. This record does not decide whether the operator target moves to 4.20 or the operator omits the gateway on 4.18 and 4.19.

## Alternatives Considered

| Alternative | Why Rejected |
|-------------|--------------|
| HyperFleet-built Envoy (C++ and Bazel) | HyperFleet would own an Envoy fork, FIPS crypto, four architectures and every Envoy security release. OSSM's build vendors 174 Bazel repositories, and Konflux's prefetcher has no Bazel support, so the build cannot be hermetic. Kept as the end state if the OSSM proxy is not allowed. |
| Time-bounded exception for `docker.io/envoyproxy/envoy` | Not a compliant end state, and the upstream build uses BoringSSL instead of a FIPS-validated library. Konflux support states that an exception needs Product Security and management approval and is usually temporary. |
| OSSM 3 (Istio) as the Gateway API implementation | Both local rate-limit layers rely on `EnvoyFilter`. OSSM 3.5 classifies this API as Developer Preview and supports only documented uses. Support for these limits and for header stripping with Lua remains unconfirmed. The published platform support covers OpenShift 4.20 and later. [OSSM 3.5 feature support tables](https://docs.redhat.com/en/documentation/red_hat_openshift_service_mesh/3.5/html/release_notes/ossm-release-notes-feature-support-tables). istiod requests 500m CPU and 2048Mi memory against 100m and 256Mi for the Envoy Gateway controller. |
| Red Hat Connectivity Link (RHCL) with OSSM | RHCL ships no gateway controller or Envoy image; its only supported Gateway API provider is OSSM on OpenShift, so it is Option B plus Kuadrant policies and has no OKE support. Rate limits move to the shared Limitador service, and Kuadrant runs all limits of one route either before or after authorization, so the pre- and post-authorization layers cannot share a route. [RHCL 1.5 release notes](https://docs.redhat.com/en/documentation/red_hat_connectivity_link/1.5/html/release_notes/rhcl-release-notes). RHCL stays a candidate source for the Authorino images. |
| OSSM 3 with RHCL (Kuadrant) | A prototype on kind ([`EnvoyFilter`](https://github.com/Ruclo/hyperfleet-infra/tree/a88eec6ca624344449fc2ec2803124af72d3e7a6), [`WasmPlugin`](https://github.com/Ruclo/hyperfleet-infra/tree/f34e6bf7ea39594cee5e7c765fd9d0ba343e8b34) and [native](https://github.com/Ruclo/hyperfleet-infra/tree/09c77801ef6bf40e5326ba89a248e8fd7d8db8b2) variants) ran the gateway with Istio 1.31.4 and Kuadrant 1.6.1, upstream builds. Its author reports that the `EnvoyFilter` and native variants passed the gateway end-to-end check. RHCL supports only OpenShift with OSSM as the Gateway API provider, so OKE would need a second gateway stack. Other limits: `EnvoyFilter` support as above, a custom Wasm module that OSSM does not support, experimental Gateway API CRDs for `HTTPRoute` retry, and a shared Limitador. See the [spike](../docs/spike-gateway-image-compliance.md#prototype-of-option-b-with-kuadrant). |
| HyperFleet proxy image with the copied OSSM binary (AAP form) | It avoids `registry.redhat.io` access in the release pipeline and on OKE. The Authorino and cert-manager images need this access ([HYPERFLEET-1988](https://redhat.atlassian.net/browse/HYPERFLEET-1988)). The copy adds one Konflux component and makes HyperFleet release the OSSM binary in its own image. |
| AAP 2.7 gateway proxy image | Another product's image. Its 399 extension records match the OSSM proxy, so the 429 mapper is still required, and its image defaults to root. |
| Re-wrap upstream images (`FROM docker.io/...`) | Fails the base-image registry rule of the same policy. |

## References

- [Spike: Compliant Images for the Gateway Operands](../docs/spike-gateway-image-compliance.md) — evidence, comparison, briefs and re-land checklist
- [ADR-0020](0020-envoy-authorino-api-gateway.md) — the gateway trust contract
- [ADR-0036](0036-management-cluster-ingress-tls-termination.md) — Envoy Gateway as the ingress layer; this record decides its image sources
- [ADR-0019](0019-package-hyperfleet-as-operator.md) — operator packaging
- [ADR-0014](0014-konflux-build-and-release.md) — Konflux build and Enterprise Contract release
- [ADR-0025](0025-oci-operand-image-delivery.md) — precedent for HyperFleet-owned Konflux builds of third-party sources
- [HYPERFLEET-2010](https://redhat.atlassian.net/browse/HYPERFLEET-2010) — answers of Release Engineering, Konflux support and Service Mesh
