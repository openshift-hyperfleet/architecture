---
Status: Active
Owner: HyperFleet Architecture Team
Last Updated: 2026-12-18
---

# Spike: Compliant Images for the Gateway Operands

[HYPERFLEET-1987](https://redhat.atlassian.net/browse/HYPERFLEET-1987) decides which gateway implementation the operator bundle can ship without a standing release-policy exception. [hyperfleet-operator PR 381](https://github.com/openshift-hyperfleet/hyperfleet-operator/pull/381) added the gateway operands. Its bundle failed the Conforma rule `olm.allowed_registries`, and [PR 409](https://github.com/openshift-hyperfleet/hyperfleet-operator/pull/409) reverted it. [ADR-0044](../adrs/0044-gateway-operand-image-sourcing.md) records the proposed decision. This report holds the evidence.

## Result

- **Recommendation: Option A.1.** Keep Envoy Gateway. Build its controller from source in Konflux. Use the Envoy binary from the OpenShift Service Mesh (OSSM) proxy image `registry.redhat.io/openshift-service-mesh/istio-proxyv2-rhel9` as the data plane. Ship the OSSM image unchanged, as OpenShift Serverless does; see [Proxy delivery](#proxy-delivery). Do not deploy the rate-limit image.
- **Rate-limit response.** The OSSM Envoy build has no `custom_response` filter, so the custom 429 body moves from the `BackendTrafficPolicy` `responseOverride` to a local reply mapper on the HTTP connection manager (HCM). The mapper uses `json_format` and matches only local rate-limit replies; see [review follow-ups](#review-follow-ups).
- **Prototype result.** On arm64 kind, chart v3 with the OSSM image passed 27 of 27 checks with OpenShift 4.21 CRDs. With 4.20 and 4.22 CRDs, it passed 26 of 26 with the timeout check skipped. The HyperFleet proxy image with the copied OSSM binary passed 27 of 27 with 4.22 CRDs.
- **Support.** The Service Mesh team does not support Envoy outside the Istio proxy. OpenShift Serverless and AAP run the OSSM Envoy without `pilot-agent` and support it in their own products. HyperFleet takes the same role; see [Red Hat products that ship the OSSM Envoy](#red-hat-products-that-ship-the-ossm-envoy).
- **Release prerequisites.** Konflux support confirmed the controller build from upstream source. The release pipeline needs `registry.redhat.io` access for the OSSM image. [ADR-0044](../adrs/0044-gateway-operand-image-sourcing.md#decision) records the answers.
- **OKE.** No OKE deployment exists yet. `hyperfleet-infra` has only the `gcp`, `kind`, `e2e-gcp` and `e2e-kind` Helmfile environments, and its OCI stack has no OKE cluster (`terraform/oci/README.md:181` at `9692bb2`). Conforma checks the bundle at release, so the target cluster does not change which bundle images pass.

## Images in the Reverted Change

PR 381 (merge commit `6088da2`) referenced nine upstream images:

| Image | Where PR 381 referenced it | Scope |
|-------|---------------------------|-------|
| `docker.io/envoyproxy/gateway` (controller, certgen Job, shutdown-manager sidecar) | CSV `relatedImages` (`hyperfleet-operator.clusterserviceversion.yaml:104-106`), Envoy Gateway config `shutdownManager.image` (`config/gateway-prerequisites/envoy-gateway.yaml:62349-62350`) | This spike |
| `docker.io/envoyproxy/envoy` | `RELATED_IMAGE_HYPERFLEET_GATEWAY_ENVOY` (`Makefile:264`), `DefaultEnvoyImage` (`internal/component/gateway/gateway.go:45`) | This spike |
| `docker.io/envoyproxy/ratelimit` | CSV `relatedImages` (`:107-108`), `rateLimitDeployment.container.image` (`envoy-gateway.yaml:62337-62339`) | This spike |
| `quay.io/kuadrant/authorino-operator`, `quay.io/kuadrant/authorino` | CSV `relatedImages` (`:109-110`), `RELATED_IMAGE_HYPERFLEET_GATEWAY_AUTHORINO` (`Makefile:263`) | Separate story |
| `quay.io/jetstack/cert-manager-{cainjector,controller,webhook,acmesolver}` | CSV `relatedImages` (`:111-118`) | Separate story |

The CSV does not name two more places where the controller image runs:

- The certgen Job runs `envoy-gateway certgen` from the controller image.
- Each proxy pod has a `shutdown-manager` container. Its image comes from `shutdownManager.image`. Without that setting, Envoy Gateway v1.9.4 falls back to `docker.io/envoyproxy/gateway-dev:latest` ([`shared_types.go:36`](https://github.com/envoyproxy/gateway/blob/v1.9.4/api/v1alpha1/shared_types.go#L36)).

The proxy image falls back to `docker.io/envoyproxy/envoy:distroless-v1.39.6` when an `EnvoyProxy` sets no image ([`shared_types.go:30`](https://github.com/envoyproxy/gateway/blob/v1.9.4/api/v1alpha1/shared_types.go#L30)). The operator must therefore set both images explicitly.

### Pinned versions

| Component | Version | Evidence |
|-----------|---------|----------|
| Envoy Gateway | v1.9.4 (`fc4101508dbc`), Go 1.26.11 minimum, 570 modules | `go.mod:3`; `go list -m all` in the build log |
| Envoy expected by Envoy Gateway v1.9.4 | 1.39.6, BoringSSL | `server_info` of `docker.io/envoyproxy/envoy@sha256:1cac8b3a…` |
| OSSM proxy | 1.31.4 (OSSM 3.5, `cpe:/a:redhat:service_mesh:3.5::el9`), Envoy `1.39.7-dev`, OpenSSL, RHEL 9.9 | `docker image inspect`, `envoy --version`, `/etc/redhat-release` |
| OSSM proxy manifest list | `sha256:ae0042b86a8eb4cbf5c784f24a4ddebfff23e69e972f812aa31f30e800f68954` (amd64 `a7a344d1…`, arm64 `fc4b676f…`, ppc64le, s390x) | `docker buildx imagetools inspect` |
| Gateway API CRDs bundled by Envoy Gateway | v1.6.1, experimental channel | CRD annotations on the kind cluster |
| Gateway API CRDs on OpenShift | 4.18 with GatewayAPI enabled: v1.0.0; 4.19 and 4.20: v1.2.1; 4.21: v1.3.0; 4.22: v1.4.1; all standard channel | [`cluster-ingress-operator` `pkg/manifests/assets/gateway-api/`](https://github.com/openshift/cluster-ingress-operator/tree/release-4.22/pkg/manifests/assets/gateway-api) per release branch |
| Kubernetes in OpenShift | 4.18: 1.31; 4.19: 1.32; 4.20: 1.33 | `openshift-hack/images/hyperkube/Dockerfile.rhel` in [`openshift/kubernetes`](https://github.com/openshift/kubernetes/blob/release-4.20/openshift-hack/images/hyperkube/Dockerfile.rhel) per release branch |
| Kubernetes tested by Envoy Gateway v1.9 | 1.33 to 1.36 | [Compatibility matrix](https://gateway.envoyproxy.io/news/releases/matrix/) |
| OpenShift targets | Gateway: 4.20 and later, the first release in Envoy Gateway's tested Kubernetes range; 4.18 and 4.19 are untested. Operator: 4.18 and later ([ADR-0019](../adrs/0019-package-hyperfleet-as-operator.md)); operator CI uses 4.22 | Gateway: [ADR-0044](../adrs/0044-gateway-operand-image-sourcing.md#consequences). Operator CI: [Operator E2E test plan](e2e-testing/operator-e2e-test-plan.md) |
| Authorino | v0.28.0 instance, operator v0.27.0 | `hyperfleet-infra` chart values and Makefile at `9692bb2` |

On OpenShift 4.18, the [Gateway API controller](https://github.com/openshift/cluster-ingress-operator/blob/release-4.18/pkg/operator/controller/gatewayapi/crds.go#L19-L25) installs the unversioned v1.0.0 assets when the feature is enabled.
When [GatewayAPI is disabled](https://github.com/openshift/cluster-ingress-operator/blob/release-4.18/pkg/operator/controller/status/controller.go#L294-L306), the [status controller](https://github.com/openshift/cluster-ingress-operator/blob/release-4.18/pkg/operator/controller/status/controller.go#L57-L63) uses v1.2.1 for its [upgrade compatibility check](https://github.com/openshift/cluster-ingress-operator/blob/release-4.18/pkg/operator/controller/status/controller.go#L432-L447).

### Red Hat catalog search

The spike searched catalog repository names for gateway and proxy candidates and searched descriptions for Envoy. Repository names identified Ansible Automation Platform (AAP) gateway proxies. Descriptions also matched services that integrate with Envoy, including Authorino and Limitador.

AAP 2.7.0 ships `ansible-automation-platform-27/gateway-proxy-rhel9` (digest `sha256:f4a59135965bef7791ac3e14f31de7f71e7bae231498852108732dfa3ff936f3`). Image inspection reports the default user as `root`. AAP reports Envoy 1.39.2-dev at `88d355f9e320`. The proposed OSSM proxy reports 1.39.7-dev at `b4d803616083`. Both binaries report the same 399 extension records in Envoy’s `/server_info` response. AAP offers no additional filter for the 429 response.

OpenShift Serverless v1.37.4 sets `IMAGE_kourier-gateway` to the OSSM `openshift-service-mesh/proxyv2-rhel9` image (`serverless-operator.clusterserviceversion.yaml:905-906,1483`). Its bundle uses a different repository and digest from the A.1 proposal. The next section shows how Serverless and AAP run this Envoy.

### Red Hat products that ship the OSSM Envoy

The Service Mesh team answered a first inquiry on Slack on 2026-12-09. OSSM ships Envoy only inside the Istio proxy image, where `pilot-agent` manages it. OSSM provides no standalone Envoy build. The team knows no Red Hat team that supports Envoy Gateway. It names OSSM as the Red Hat product for Gateway API. OpenShift supports Gateway API and RHCL directly. The inquiry did not ask about copying the Envoy binary into another image.

Two Red Hat products run the OSSM Envoy without `pilot-agent`:

| Product | How it runs the OSSM Envoy | Evidence |
|---------|----------------------------|----------|
| OpenShift Serverless 1.38, Kourier ingress | Runs the whole `openshift-service-mesh/proxyv2-rhel9` image: OSSM 2.6.17, entrypoint `/usr/local/bin/pilot-agent`. The Deployment replaces the command with `exec /usr/local/bin/envoy` and a static bootstrap. The `net-kourier` controller configures Envoy over xDS. Serverless documents Kourier as its default ingress. | [`serverless-operator`](https://github.com/openshift-knative/serverless-operator) at `5d96ec2`: `openshift-knative-operator/cmd/openshift-knative-operator/kodata/ingress/latest/kourier/1-net-kourier.yaml:555-566`, `olm-catalog/serverless-operator/project.yaml:80`, `serverless-operator.clusterserviceversion.yaml:1394-1395`; image labels and entrypoint from `docker buildx imagetools inspect`; [Serverless 1.37, Kourier and Istio ingresses](https://docs.redhat.com/en/documentation/red_hat_openshift_serverless/1.37/html/serving/kourier-and-istio-ingresses) |
| AAP 2.7 gateway proxy | Copies `/usr/local/bin/envoy` from `istio-proxyv2-rhel9:1.31.4@sha256:ae0042b8…`, the A.1 digest, into a `ubi-minimal-pqc` image. Installs `libatomic` and links `libcrypto.so` and `libssl.so` to the `.so.3` libraries. Konflux builds it in `ansible-tenant` and releases it to `registry.redhat.io/ansible-automation-platform-27/gateway-proxy-rhel9`. | `Containerfile` on branch `ansible-automation-platform-rhel9-2.7` of the internal repository `ansible-automation-platform/automation-gateway-proxy-container`; in `konflux-release-data` at `5fa78e3c09`: the `automation-gateway-proxy-container-27` Component and `ReleasePlanAdmission/ansible/aap-27-prod-rhel9.yaml:137-139,269`; [AAP-92770](https://redhat.atlassian.net/browse/AAP-92770) |

Jira shows that the pattern is known outside the two product teams:

- [SRVKS-659](https://redhat.atlassian.net/browse/SRVKS-659) (2020): Serverless moves Kourier to the Service Mesh 2.0 proxy and contacts the Service Mesh team.
- [SRVCOM-2512](https://redhat.atlassian.net/browse/SRVCOM-2512) (2023): a FIPS scan flags `pilot-agent` in the Serverless proxy image. The resolution asks Serverless to coordinate rebuilds with the Service Mesh team.
- [AAP-92770](https://redhat.atlassian.net/browse/AAP-92770) (2026): a post-quantum cryptography spike for the AAP proxy. Its finding: the OSSM Envoy is patched to use OpenSSL instead of BoringSSL. It is not an approval of the binary copy.
- [ROSAENG-75034](https://redhat.atlassian.net/browse/ROSAENG-75034) and [ROSAENG-75862](https://redhat.atlassian.net/browse/ROSAENG-75862) (2026): ROSA Clusters Service sets its app-interface `ENVOY_IMAGE` to `registry.redhat.io/openshift-service-mesh/istio-proxyv2-rhel9:1.30.5`. The change reached production in November 2026. It deploys the image directly and not from an OLM bundle.

[SRVKS-386](https://redhat.atlassian.net/browse/SRVKS-386) (2020) records an approval by OSSM: the Service Mesh team reviewed the Kourier use of Envoy and approved it under a cross-product agreement. The agreement covers the Knative use cases only. [AAP-16257](https://redhat.atlassian.net/browse/AAP-16257) (2024) records the OSSM answer to AAP: support covers Envoy as Istio uses it, and no agreement followed.

No Konflux tenant builds Envoy Gateway. In `konflux-release-data` at `5fa78e3c09`, no file under `config/` contains `envoy`, and no Component source URL contains `envoy`.

## Option A.1 Prototype

### Setup

A kind v0.33.0 cluster (Kubernetes v1.37.0, arm64) ran the real `hyperfleet-infra` gateway chart (`helm/hyperfleet-gateway` at `9692bb2`). The infra Make targets installed cert-manager v1.21.2, the Authorino operator v0.27.0 and Envoy Gateway v1.9.4 with the HyperFleet patch. The chart values combined the API gateway's header stripping and retry triggers with the Desire Store gateway's two rate-limit layers. The Gateway had an HTTPS listener (443) and an HTTP listener (8000). The upstream was an echo server that served TLS with a chart-issued certificate.

Chart v1 changes three things:

1. A new `envoyProxy.image` value sets `EnvoyProxy.spec.provider.kubernetes.envoyDeployment.container.image`.
2. The `responseOverride` block leaves `templates/backendtrafficpolicy.yaml`.
3. A new `EnvoyPatchPolicy` adds the 429 body as a local reply mapper to each authenticated listener. The final mapper matches only status 429 with `response.code_details == 'local_rate_limited'`, a CEL filter. It adds `Retry-After: 1` and renders the error-model body with `json_format`, with `instance` set to `%PATH(NQ)%`. See [review follow-ups](#review-follow-ups) 1 and 2.

A mapper applies only to replies that Envoy generates. An upstream 429 therefore passes through unchanged, which is the behavior of `source: Local` today.

A test script exercised 27 checks per run:

- **Inventory:** no rate-limit Deployment, 2 ready replicas, PodDisruptionBudget `maxUnavailable: 1`, hardened security context.
- **Control and data plane:** every policy Accepted; no xDS rejection in Envoy stats or the controller log; no unknown or deprecated fields; no Envoy error logs.
- **Pre-authorization limits:** the missing-credential bucket (1/s) and the source-IP bucket (20/s) return 429. Authorino logs only the request that passed the bucket.
- **External authorization over TLS:** no credential gives 401, an unlisted subject 403, a wrong audience 401, an allowed caller 200. The `ext_authz` cluster uses TLS.
- **Early header stripping:** forged identity, caller-class and tenant headers never reach the upstream or Authorino's debug log. Checked on both listeners.
- **Wristband hand-off:** the upstream receives `Authorization: Bearer <RS256 Wristband>` with the caller's identity claim, on both listeners.
- **Post-authorization limit and body:** the caller-class bucket (5/s) returns 429 with `application/problem+json`, `HYPERFLEET-LMT-001` and `Retry-After: 1`. An upstream 429 passes through unchanged.
- **Retries and timeout:** a GET that gets 503 reaches the upstream 4 times, a POST once. Every idempotent route has `reset` in `retry_on`. A 50 s response ends in 504 after 45 s.
- **Listener TLS:** TLSv1.3 with `TLS_AES_256_GCM_SHA384`.

### Results

| Run | Chart | Proxy image | Controller, certgen and shutdown-manager image | Gateway API CRDs | Checks |
|-----|-------|-------------|-----------------------------------------------|------------------|--------|
| Control | infra `9692bb2` | `docker.io/envoyproxy/envoy` 1.39.6 | `docker.io/envoyproxy/gateway:v1.9.4` | v1.6.1 experimental | 26 of 27; Envoy counted 4 uses of a deprecated feature at startup |
| OSSM, chart unchanged | infra `9692bb2` | OSSM 1.31.4 | upstream | v1.6.1 experimental | 7 of 26; both listeners rejected |
| OSSM, chart v1 | v1 | OSSM 1.31.4 | upstream | v1.6.1 experimental | 27 of 27 |
| Upstream, chart v1 | v1 | `docker.io/envoyproxy/envoy` 1.39.6 | upstream | v1.6.1 experimental | 27 of 27 |
| OSSM, arbitrary UID | v1 | OSSM 1.31.4 as UID and GID 1000650000 | upstream | v1.6.1 experimental | 26 of 26 (timeout check skipped) |
| OSSM, OpenShift CRDs | v1 | OSSM 1.31.4 | upstream | OpenShift 4.22 set (v1.4.1 standard) | 27 of 27 |
| Full A.1 image set | v1 | OSSM 1.31.4 | UBI 9 native-FIPS build of v1.9.4 | OpenShift 4.22 set | 27 of 27 |
| Hardened 429 | v2 | OSSM 1.31.4 | UBI 9 build | OpenShift 4.22 set | 27 of 27 |
| Split routes, `Backend` TLS | v3 | OSSM 1.31.4 | UBI 9 build | OpenShift 4.20 set (v1.2.1) | 26 of 26 (timeout check skipped) |
| Split routes, `Backend` TLS | v3 | OSSM 1.31.4 | UBI 9 build | OpenShift 4.21 set (v1.3.0) | 27 of 27 |
| Split routes, `Backend` TLS | v3 | OSSM 1.31.4 | UBI 9 build | OpenShift 4.22 set (v1.4.1) | 26 of 26 (timeout check skipped) |
| AAP form | v3 | OSSM 1.31.4 binary in the HyperFleet proxy image | UBI 9 build | OpenShift 4.22 set (v1.4.1) | 27 of 27 |

Chart v2 hardens the 429 patch and selects the HCM by name in both patches. Chart v3 also splits the route into two `HTTPRoute`s and uses Envoy Gateway `Backend` TLS instead of `BackendTLSPolicy`.

### Findings

1. **No entrypoint or command patch is needed.** The image has `USER 1001` and `ENTRYPOINT ["/usr/local/bin/pilot-agent"]`. Envoy Gateway sets `command: ["envoy"]` on the proxy container ([`resource.go:146`](https://github.com/envoyproxy/gateway/blob/v1.9.4/internal/infrastructure/kubernetes/proxy/resource.go#L146)), and `/usr/local/bin/envoy` is on `PATH`.
2. **The required filters are compiled in.** The OSSM build registers `envoy.filters.http.lua`, `envoy.filters.http.local_ratelimit`, `envoy.filters.http.ext_authz`, `envoy.http.early_header_mutation.header_mutation` and `envoy.transport_sockets.tls`. It registers 399 extensions and the upstream build 493. 116 upstream extensions are missing from the OSSM build, which adds 22 of its own.
3. **The custom 429 body breaks both listeners with the unchanged chart.** Envoy Gateway builds `responseOverride` on `envoy.filters.http.custom_response` with the `local_response_policy`, `status_code_input` and `local_reply` matchers ([`custom_response.go:104-169`](https://github.com/envoyproxy/gateway/blob/v1.9.4/internal/xds/translator/custom_response.go#L104-L169)). The OSSM build has none of them. Each proxy logged:

   ```text
   lds: listener 'hf-gw/hyperfleet-gateway/https' config rejected: Didn't find a registered implementation for
   'envoy.filters.http.custom_response/backendtrafficpolicy/hf-gw/hyperfleet-gateway-default' with type URL:
   'envoy.extensions.filters.http.custom_response.v3.CustomResponse'
   ```

4. **A rejected listener is invisible in status.** In that run, both proxy pods were Ready 2/2, and every Gateway and policy condition stayed `True` (29 conditions). Every request failed with connection refused. The readiness probe (`/ready` on port 19003) checks Envoy Gateway's static ready listener, not the dynamic listeners. The controller logs `Envoy rejected the last update` and counts `xds_nack_total` ([`snapshotcache.go:256-272`](https://github.com/envoyproxy/gateway/blob/v1.9.4/internal/xds/cache/snapshotcache.go#L256-L272)).
5. **The local reply mapper restores the contract with both images.** Chart v1 passed 27 of 27 with the OSSM image and with the upstream image. The xDS filter order stayed: pre-authorization `local_ratelimit`, `ext_authz`, Lua, post-authorization `local_ratelimit`, router.
6. **The rate-limit image is never deployed.** Envoy Gateway creates the rate-limit infrastructure only when `EnvoyGateway.rateLimit` is set and deletes it otherwise ([`runner.go:195-205`](https://github.com/envoyproxy/gateway/blob/v1.9.4/internal/infrastructure/runner/runner.go#L195-L205), [`server.go:288-296`](https://github.com/envoyproxy/gateway/blob/v1.9.4/internal/cmd/server.go#L288-L296)). PR 381's config set only `rateLimitDeployment`, a template. Every run had 10 Deployments and none for rate limiting.
7. **Graceful drain works.** A POST held open for 12 s was in flight when its proxy pod was deleted. It completed with 200. The shutdown-manager polled the OSSM Envoy's admin stats and logged `shutdown readiness detected`. The test passed with both the upstream and the UBI 9 shutdown-manager.
8. **An arbitrary non-root UID works.** With UID and GID 1000650000, a read-only root file system and all capabilities dropped, the OSSM proxy passed 26 of 26.
9. **The controller builds on Red Hat's Go builder with HyperFleet's FIPS recipe.** The build used `registry.access.redhat.com/ubi9/go-toolset:9.9-1796287627` (Go 1.27.4, Red Hat) and `ubi9/ubi-minimal`. It followed the [container image standard](../standards/container-image-standard.md#fips-compliant-builds): `GOFIPS140=v1.0.0`, `-tags=fips,no_openssl` and a `fips.go` overlay. The binary reports `GOFIPS140=v1.0.0-c2097c7c` and `DefaultGODEBUG=fips140=on`. It starts with `GOLANG_FIPS=1`. Module download took 73 s and the build step 374 s on a 14-core arm64 laptop. The same image ran certgen, which regenerated the four xDS Secrets, and the controller and shutdown-manager in the full run.

### Review follow-ups

1. **The 429 body must encode client input as JSON.** With `text_format_source`, a query string could change the error code on either listener. With `json_format`, quotes and backslashes remained inside the original field. The mapper sets `instance` to the path without the query (`%PATH(NQ)%`). [Error model](../standards/error-model.md).
2. **The `RL` flag cannot narrow the mapper.** The first mapper also rewrote a route's own direct 429 as `HYPERFLEET-LMT-001`. A `response_flag_filter` on `RL` then matched no rate-limit reply either: Envoy's local rate limit filter calls `sendLocalReply` at line 210 and sets the `RL` flag only at line 217 ([`local_ratelimit.cc`](https://github.com/envoyproxy/envoy/blob/v1.39.6/source/extensions/filters/http/local_ratelimit/local_ratelimit.cc#L210-L217)). A CEL filter on `response.code_details == 'local_rate_limited'` works. The OSSM build has `envoy.access_loggers.extension_filters.cel`. Rate-limit 429s got the body, and the direct 429 kept its own.
3. **Envoy Gateway v1.10 needs Envoy 1.40.** v1.10.0 defaults to `envoyproxy/envoy:distroless-v1.40.2` ([`shared_types.go:30`](https://github.com/envoyproxy/gateway/blob/v1.10.0/api/v1alpha1/shared_types.go#L30)). OSSM 3.5 ships Envoy 1.39, so A.1 stays on v1.9.x until OSSM ships Envoy 1.40.
4. **Pull secrets on OKE.** `EnvoyProxy.spec.provider.kubernetes.envoyDeployment.pod.imagePullSecrets` reached the proxy Deployment. The operator on `main` has no pull-secret setting. The controller image on `quay.io/redhat-services-prod/` is public; the OSSM image on `registry.redhat.io` is not. The Red Hat Authorino and cert-manager images of the separate story have the same need.

### Limits of the prototype

- All runs used arm64 images. The amd64 OSSM image (`a7a344d1…`) and an amd64 controller build were not run.
- The kind cluster ran Kubernetes 1.37.0, outside the 1.33–1.36 range tested by Envoy Gateway v1.9. These runs do not verify the 1.33 minimum.
- No run used OpenShift or OKE. The OpenShift 4.20, 4.21 and 4.22 CRDs ran on kind. The UID run approximates the `restricted-v2` SCC; it does not run the SCC admission.
- The `reset` retry trigger was checked in the xDS configuration only. No test reset an upstream connection.
- Konflux build time and limits were not measured; the build ran locally.
- The OSSM proxy's FIPS validation status was not checked. Its version string reports OpenSSL; the upstream build reports BoringSSL.
- The [AAP form](#proxy-delivery) was built locally with Docker, not in Konflux. Only its arm64 image ran in the cluster.

### Proxy delivery

A.1 can deliver the OSSM Envoy in two forms:

| Dimension | OSSM image unchanged (Serverless form) | HyperFleet image with the copied binary (AAP form) |
|-----------|----------------------------------------|----------------------------------------------------|
| Bundle image | `registry.redhat.io/openshift-service-mesh/istio-proxyv2-rhel9` | `quay.io/redhat-services-prod/hyperfleet-tenant/hyperfleet/<proxy component>` |
| `olm.allowed_registries` | Passes | Passes |
| Release pipeline access (`olm.unmapped_references`) | Needs `registry.redhat.io` access for the release service account | Passes; the image is in the release plan |
| Pull secret on OKE | Needed for `registry.redhat.io` | Not needed; the HyperFleet repository is public ([review follow-up 4](#review-follow-ups)) |
| Pull secret at build time | Not needed | Needed for `registry.redhat.io` in the HyperFleet tenant |
| New Konflux component | None | One image with one copy stage |
| Prototype | All A.1 runs except the last | Built for arm64 and amd64; 27 of 27 on arm64 |

**Recommendation: the Serverless form.** The AAP form removed the release access and the OKE pull secret for the proxy. The Red Hat Authorino and cert-manager images need both ([HYPERFLEET-1988](https://redhat.atlassian.net/browse/HYPERFLEET-1988)), so the copy adds a build and removes no requirement.

The prototype image has one copy stage and one install step:

```dockerfile
FROM registry.redhat.io/openshift-service-mesh/istio-proxyv2-rhel9@sha256:ae0042b86a8eb4cbf5c784f24a4ddebfff23e69e972f812aa31f30e800f68954 AS proxy

FROM registry.access.redhat.com/ubi9/ubi-minimal@sha256:d529488be6796da23a6957df54c1ba7319372de0b1e35f941626998ccdbcfa2b
RUN microdnf install -y --setopt=install_weak_deps=0 --nodocs libatomic \
 && microdnf clean all \
 && ln -s libcrypto.so.3 /usr/lib64/libcrypto.so \
 && ln -s libssl.so.3 /usr/lib64/libssl.so
COPY --from=proxy /usr/local/bin/envoy /usr/local/bin/envoy
USER 1001
ENTRYPOINT ["/usr/local/bin/envoy"]
```

Results of the prototype image:

- **The binary is identical.** The copied `envoy` has the same SHA-256 as in the OSSM image: `0fe686bc…` on arm64 and `ad6ff4d1…` on amd64. Both report `1.39.7-dev/3.5.1/RELEASE/OpenSSL`.
- **The runtime libraries are present.** `ldd` lists `libm`, `libatomic` and `libc`, and none is missing on either architecture. `ubi9/ubi-minimal` has `openssl-libs-3.5.9`, the same OpenSSL as the OSSM image, but not `libatomic`.
- **The unversioned OpenSSL links were not needed in a startup test.** Envoy started with a TLS upstream cluster after both links were removed. The image keeps them, as the OSSM image does.
- **The trust contract holds.** With chart v3 and the OpenShift 4.22 CRDs, the image passed 27 of 27 checks, including the 45 s timeout. Envoy Gateway ran it as UID 65532 from the `EnvoyProxy`, not as image user 1001.

Evidence and limits for the AAP form:

- **The base image rule accepts the copy stage.** `app-interface-standard` lists `registry.redhat.io/` in `allowed_registry_prefixes` (`config/common/service/EnterpriseContractPolicy/app-interface-standard.yaml:26-29` in `konflux-release-data` at `5fa78e3c09`). A re-wrap of `docker.io/...` fails the same rule. Not run in a Konflux build.
- **The OSSM image needs authentication.** An anonymous pull from `registry.access.redhat.com` returns "This repo requires terms acceptance". The HyperFleet api, sentinel, adapter, operator and infra Containerfiles pull only from `registry.access.redhat.com`.
- **The binary needs RHEL 9 libraries.** It uses the system OpenSSL (AAP-92770). AAP installs `libatomic` and links `libcrypto.so` and `libssl.so`, and the prototype does the same on `ubi9/ubi-minimal`.
- **`envoy` must be on `PATH`.** Envoy Gateway sets `command: ["envoy"]` ([finding 1](#findings)). AAP copies the binary to `/usr/bin/envoy`.
- **Digest updates need credentials.** Automated updates of the copy-stage digest must also read `registry.redhat.io`. Not checked.
- **The binary does not change.** The findings, the FIPS status, the missing `custom_response` filter and the version coupling apply to both forms.

## Options A.2 and A.3

**A.2: build Envoy from source.** OSSM's own Konflux build shows the cost. Its Envoy fork links OpenSSL and builds offline from 174 vendored Bazel repositories (`ossm/bazelrc-vendor` at [`openshift-service-mesh/proxy` `release-1.31`](https://github.com/openshift-service-mesh/proxy/tree/release-1.31/ossm), `a2f8ca35c79d`). Hermeto, the Konflux prefetcher, supports bundler, cargo, generic, gomod, javascript, maven, python and rpm, and no Bazel ([`hermeto/core/package_managers`](https://github.com/hermetoproject/hermeto/tree/main/hermeto/core/package_managers) on `main`; latest release 0.65.1). HyperFleet's policy does not require hermetic builds (`hermetic_task` is excluded), so this exclusion permits a networked Bazel build without establishing that the image passes release policy. HyperFleet would still own the Envoy fork, its FIPS crypto, four architectures and every Envoy security release.

**A.3: time-bounded exception.** HyperFleet's release plan uses the shared `app-interface-standard` policy (`ReleasePlanAdmission/hyperfleet/hyperfleet.yaml:14` in `konflux-release-data` at `aefd796b61`). That policy holds the registry list as rule data (`EnterpriseContractPolicy/app-interface-standard.yaml:46-49`) and an empty `volatileConfig.exclude` (`:50-51`). Both OLM rules report the image repository as the result term ([`olm.rego:261-287`, `:336-367`](https://github.com/conforma/policy/blob/fc97c991ae03/policy/release/olm/olm.rego#L336-L367)). An exception can therefore name one repository:

```yaml
volatileConfig:
  exclude:
    - value: olm.allowed_registries:docker.io/envoyproxy/envoy
      effectiveUntil: "<end date>"
      reference: <Product Security approval ticket>
    - value: olm.allowed_registries_related:docker.io/envoyproxy/envoy
      effectiveUntil: "<end date>"
      reference: <Product Security approval ticket>
```

One policy excludes a single base image this way, under a Product Security ticket (`registry-ocp-art-base-prod.yaml:18-20`). No policy on `main` excludes an OLM rule through `volatileConfig`.

Because `app-interface-standard` is shared, the exception belongs in a HyperFleet policy derived from it, as `registry-hyperfleet-chart-prod` already is.

## Option B: OpenShift Service Mesh 3

Red Hat supports OSSM 3.5 on OpenShift 4.20 and later. HyperFleet also needs a gateway on OKE. The OpenShift support statement does not cover that deployment. [OSSM 3.5 announcement](https://www.redhat.com/en/blog/introducing-red-hat-openshift-service-mesh-35), [ADR-0024](../adrs/0024-oke-load-balancer-security-nsg.md).

OSSM 3.5 lists Gateway API ingress and external authorization as generally available. It classifies `EnvoyFilter` as Developer Preview. Red Hat supports specific uses only when it explicitly documents them. [OSSM 3.5 feature support tables, §§3.5, 3.6.2 and 3.9](https://docs.redhat.com/en/documentation/red_hat_openshift_service_mesh/3.5/html/release_notes/ossm-release-notes-feature-support-tables).

| Capability | OSSM 3 / Istio 1.31 behavior | Evidence |
|-----------|------------------------------|----------|
| Built-in OpenShift Gateway API | The ingress operator builds its Istio values in code. It exposes no `extensionProviders`, so it cannot call Authorino. A separate OSSM control plane is needed. | [`istio_sail_installer.go:158-231`](https://github.com/openshift/cluster-ingress-operator/blob/release-4.22/pkg/operator/controller/gatewayclass/istio_sail_installer.go#L158-L231) |
| Control plane cost | istiod requests 500m CPU and 2048Mi memory by default. The Envoy Gateway controller requests 100m and 256Mi. | [`istio-discovery/values.yaml:21-24`](https://github.com/istio/istio/blob/release-1.31/manifests/charts/istio-control/istio-discovery/values.yaml#L21-L24); PR 381 `envoy-gateway.yaml` |
| External authorization | `AuthorizationPolicy` `CUSTOM` targets a whole Gateway. Its target reference has no `sectionName`, so it cannot select one listener. Without an explicit `timeout`, the provider waits 600 s. | [`selector.proto:111-132`](https://github.com/istio/api/blob/release-1.31/type/v1beta1/selector.proto#L111-L132), [`extauthz.go:421-424`](https://github.com/istio/istio/blob/release-1.31/pilot/pkg/security/authz/builder/extauthz.go#L421-L424) |
| TLS to Authorino and the API | `BackendTLSPolicy` accepts only a ConfigMap CA. A Secret reference is "unsupported reference kind". PR 381 already renders a CA ConfigMap; the chart uses a Secret. | [`backend_policies.go:510-531`](https://github.com/istio/istio/blob/release-1.31/pilot/pkg/config/kube/gateway/backend_policies.go#L510-L531) |
| Early header stripping | No Gateway API mechanism runs before `ext_authz`. Options: `EnvoyFilter`, which OSSM "does not support … except where explicitly documented" ([Red Hat article 6972785](https://access.redhat.com/articles/6972785)); or a `TrafficExtension` Lua filter in the `AUTHN` phase. | [`traffic_extension.proto:318-325`](https://github.com/istio/api/blob/release-1.31/extensions/v1alpha1/traffic_extension.proto#L318-L325) |
| Stripping in Authorino instead | Authorino returns only headers to set, never headers to remove. It overwrites the headers it sets, but the API gateway sets several only when a claim exists. A forged header then survives. Authorino could deny requests that carry a reserved header; that changes the contract from strip to reject. | [`auth.go:336-347, 442-456`](https://github.com/Kuadrant/authorino/blob/1538364299a9/pkg/service/auth.go#L336-L347); `api-gateway.yaml.gotmpl:117-141` |
| Wristband hand-off | `TrafficExtension` Lua in the `STATS` phase runs after authorization. `TrafficExtension` was Technology Preview in OSSM 3.4; support for this Lua filter in 3.5 needs product-team confirmation. | [OSSM 3.4 announcement](https://www.redhat.com/en/blog/introducing-red-hat-openshift-service-mesh-34) |
| Pre- and post-authorization local limits, custom 429 | No Istio API outside `EnvoyFilter` configures a local rate limit. The alternative is Connectivity Link's global Limitador, which adds `rhcl-1/limitador-rhel9`, its operator and `rhcl-1/wasm-shim-rhel9`. | Istio 1.31 source tree; Red Hat catalog |
| Retries | With no `retry` stanza, Istio retries every method twice on `connect-failure,refused-stream,unavailable,cancelled,retriable-status-codes`. A `retry` stanza adds status codes to a fixed list that has no `reset`. OpenShift 4.19 to 4.22 CRDs have no `HTTPRoute` `retry` field, so a route cannot change the default. | [`retry.go:36-37, 96-102`](https://github.com/istio/istio/blob/release-1.31/pilot/pkg/networking/core/route/retry/retry.go#L96-L102), [`conversion.go:186-204`](https://github.com/istio/istio/blob/release-1.31/pilot/pkg/config/kube/gateway/conversion.go#L186-L204) |
| Replicas, PodDisruptionBudget, Service | A `parametersRef` ConfigMap accepts `deployment`, `service`, `serviceAccount`, `horizontalPodAutoscaler` and `podDisruptionBudget` keys upstream. | [`deploymentcontroller.go:663-703`](https://github.com/istio/istio/blob/release-1.31/pilot/pkg/config/kube/gatewaycommon/deploymentcontroller.go#L663-L703) |

On OpenShift 4.22 and earlier, Option B loses the `reset` and `gateway-error` retries of idempotent routes.

### Red Hat Connectivity Link on Option B

Red Hat Connectivity Link (RHCL) is the Red Hat build of Kuadrant. It does not remove the need for an Envoy image, and it does not close the Option B gaps above.

| Finding | Evidence |
|---------|----------|
| RHCL is a policy control plane for Gateway API on OpenShift. Its only supported Gateway API provider is OSSM 3.4, so OKE is not covered. | [RHCL 1.5 introduction](https://docs.redhat.com/en/documentation/red_hat_connectivity_link/1.5/html/red_hat_connectivity_link/rhcl-introduction), [RHCL 1.5 release notes](https://docs.redhat.com/en/documentation/red_hat_connectivity_link/1.5/html/release_notes/rhcl-release-notes) |
| The OpenShift `istio` controller can replace an OSSM install on OpenShift 4.19 and later, but the Istio images remain a hard dependency and are not in the RHCL catalog. | [RHCL 1.4 disconnected install](https://docs.redhat.com/en/documentation/red_hat_connectivity_link/1.4/html/install_connectivity_link/rhcl-install-disconnected) |
| Rate limits run in Limitador, a shared global service. The Desire Store design set a shared global limiter aside because it adds a distributed dependency. | [Desire Store HLD](desire-store-hld.md) |
| Kuadrant places all rate limits of a route either after authorization, when any limit reads auth data, or before it. A pre-authorization limit by client IP and a post-authorization limit by caller class cannot both apply to one route. The Envoy Gateway and Istio reconcilers share this rule. | [`envoy_gateway_extension_reconciler.go:490-501`](https://github.com/Kuadrant/kuadrant-operator/blob/b9ed8ba6a584/internal/controller/envoy_gateway_extension_reconciler.go#L490-L501), [`istio_extension_reconciler.go:513-524`](https://github.com/Kuadrant/kuadrant-operator/blob/b9ed8ba6a584/internal/controller/istio_extension_reconciler.go#L513-L524) |

Upstream Kuadrant can also drive Envoy Gateway, but RHCL documents only OSSM as a provider, and Envoy Gateway would still have no Red Hat image. This spike did not check whether RHCL can return the HyperFleet 429 body or strip headers before authorization. A later prototype checked both; see the next section.

### Prototype of Option B with Kuadrant

A prototype in a fork of `hyperfleet-infra` replaced Envoy Gateway with Istio 1.31.4 (installed by the upstream Sail operator) and Kuadrant 1.6.1, on kind. Istio deploys the Envoy of each `Gateway`. Kuadrant's Wasm shim calls Authorino for authentication and Limitador for the after-authorization limit. The three variants differ only in what Kuadrant cannot express:

| Variant | Header stripping and before-authorization limit | 429 body and `Retry-After` |
|---------|-------------------------------------------------|----------------------------|
| [`EnvoyFilter`](https://github.com/Ruclo/hyperfleet-infra/tree/a88eec6ca624344449fc2ec2803124af72d3e7a6) | `EnvoyFilter` at the front of the HTTP filter chain | Local reply mapper in the same `EnvoyFilter` |
| [`WasmPlugin`](https://github.com/Ruclo/hyperfleet-infra/tree/f34e6bf7ea39594cee5e7c765fd9d0ba343e8b34) | HyperFleet Go Wasm module in the `AUTHN` phase, served from a `busybox` image | The same module |
| [Native](https://github.com/Ruclo/hyperfleet-infra/tree/09c77801ef6bf40e5326ba89a248e8fd7d8db8b2) | No stripping: Authorino always sets every identity and tenant header, empty when the claim is absent. No before-authorization limit. | Not changed |

Its author reports that the `EnvoyFilter` and native variants passed `check-gateway-e2e.sh`. The findings correct two rows above:

- Setting every header unconditionally closes the forged-header gap of [Stripping in Authorino instead](#option-b-openshift-service-mesh-3) for the headers that Authorino sets. The contract changes from strip to overwrite.
- The `EnvoyFilter` variant combines a local before-authorization limit with Limitador after authorization, so the Kuadrant ordering rule does not block the two layers.

Limits of the prototype:

- All images are upstream (`quay.io/sail-dev/`, `quay.io/kuadrant/`). No run used OSSM or RHCL images, OpenShift or OKE.
- It installs the experimental Gateway API v1.6.1 CRDs and enables Istio's alpha API for `HTTPRoute` retry. OpenShift ships standard-channel CRDs without that field.
- Retries cover status codes only, with no `reset` trigger. The gRPC call to Authorino is not TLS.
- The chart template tests in `validate-authorino.sh` were deleted and not ported.

It does not change the recommendation: RHCL supports only OpenShift, and HyperFleet also needs the gateway on OKE.

## Cost and Risk Comparison

| Dimension | A.1: Konflux controller + OSSM proxy | A.2: Konflux controller + own Envoy | A.3: exception for upstream Envoy | B: OSSM 3 as Gateway API implementation |
|-----------|--------------------------------------|-------------------------------------|-----------------------------------|----------------------------------------|
| Gateway images that match `olm.allowed_registries` | All | All | All but `docker.io/envoyproxy/envoy`, excepted until an end date | All |
| New Konflux components | 1 Go component (570 modules) and 1 proxy image with one copy stage | 1 Go and 1 C++/Bazel component | 1 Go component | 0 |
| CVE rebuilds owned by HyperFleet | Controller, plus a digest bump and repack of the proxy image for each OSSM release. Envoy fixes come from OSSM z-streams: 1.31.1 on 2026-10-29, a rebuild on 2026-11-12, 1.31.4 on 2026-12-02. | Controller, the Envoy fork and its vendored dependencies on 4 architectures | Controller; Envoy fixes depend on bumping an excepted upstream image | None; OSSM ships every image |
| Chart and operator change | Two related images, local limits, JSON 429 mapper, v2 listener names, split routes, `Backend` TLS and platform-assigned UIDs | Same as A.1 without the 429 patch | Same as A.1 without the 429 patch | Rewrite every Envoy Gateway resource as Istio and Gateway API resources, plus an OSSM operator dependency |
| Trust contract | Unchanged; the 429 body moves to a patch, like the pre-authorization limit | Unchanged | Unchanged | Local limits need a documented support exception for `EnvoyFilter`. Support for stripping headers with Lua is unconfirmed; no `reset` or `gateway-error` retries; authorization applies to every listener |
| Red Hat support stance | HyperFleet supports the proxy, as Serverless and AAP do. OSSM does not support Envoy outside the Istio proxy. | No Red Hat-supported component | Upstream Envoy is unsupported | OpenShift 4.20+. Red Hat supports only documented uses of `EnvoyFilter` |
| Platforms | OpenShift 4.20+ and OKE, pending Brief 1 | OpenShift and OKE | OpenShift and OKE | OpenShift 4.20+ only |
| Version coupling | Envoy Gateway minor must match the OSSM Envoy minor: v1.9 needs Envoy 1.39, which OSSM 3.5 ships | Envoy Gateway pins the Envoy version HyperFleet builds | None | OSSM upgrades drive the whole gateway |
| FIPS | Controller: native FIPS 140-3. Proxy: system OpenSSL (AAP-92770); validation not checked. | Depends on the HyperFleet build | Upstream proxy uses BoringSSL | OSSM's own posture |

## Stakeholder Inquiry Brief 1: Konflux Release Engineering and Product Security

**Context.** The HyperFleet operator bundle may list images only from Red Hat registries. Red Hat ships no Envoy Gateway image. It ships Envoy only inside the Service Mesh proxy image. HyperFleet plans to build two images in its own Konflux tenant:

- Envoy Gateway, built from the upstream open-source project (Apache-2.0).
- An Envoy proxy image: the Envoy binary from the Service Mesh image, copied into `ubi9/ubi-minimal`, as Ansible Automation Platform does.

**Questions.** Release Engineering answers 1 and 2, Product Security answers 3 to 5.

1. May HyperFleet build an open-source project that Red Hat does not build, and release it from its tenant?
2. Must the source be in a Red Hat repository, or may HyperFleet build the upstream repository at a pinned tag?
3. May HyperFleet ship the Service Mesh Envoy binary in its own image? Who tracks the CVEs of that binary?
4. Partners are to install the bundle, also without network access ([ADR-0019](../adrs/0019-package-hyperfleet-as-operator.md)). May the images stay in `quay.io/redhat-services-prod/`, or must they be in `registry.redhat.io`?
5. If the answer to question 3 is no: is a time-limited exception for the upstream Envoy image possible?

## Stakeholder Inquiry Brief 2: Service Mesh

**Context.** HyperFleet uses the Envoy binary from the Service Mesh proxy image `istio-proxyv2-rhel9` as the data plane of Envoy Gateway, without istiod. Serverless and AAP also run this Envoy without `pilot-agent`; see [Red Hat products that ship the OSSM Envoy](#red-hat-products-that-ship-the-ossm-envoy).

**Questions:**

1. **Proxy outside OSSM.** Answered on 2026-12-09: OSSM supports Envoy only inside the Istio proxy, managed by `pilot-agent`, and names OSSM for Gateway API. The answer does not cover a binary copy. If HyperFleet uses the OSSM Envoy, HyperFleet supports that use, as Serverless and AAP do.
2. **Proxy stability.** Does OSSM keep the `lua`, `local_ratelimit`, `ext_authz` and `header_mutation` extensions within a minor release? Could OSSM add `envoy.filters.http.custom_response`? Which Envoy minor does each planned OSSM release ship, and how long is OSSM 3.5 maintained?
3. **FIPS.** Is the `istio-proxyv2-rhel9` Envoy FIPS-validated when the host runs in FIPS mode?
4. **Licensing.** This question applies only if HyperFleet ships the Service Mesh image unchanged. Does an OpenShift subscription let a customer run this image as part of HyperFleet on OpenShift? On OKE?

## How the Answers Change the Recommendation

| Answer | Effect |
|--------|--------|
| Brief 1 Q1 and Q3 yes | A.1 in the AAP form, on OpenShift and OKE |
| Brief 1 Q3 no | A.1 in the Serverless form if Brief 2 Q4 is yes. Release Engineering must then give the release pipeline access to the OSSM image, and OKE needs a pull secret. Otherwise A.3 is the bridge if Brief 1 Q5 is yes, with A.2 costed as the end state. B is an option for OpenShift only. |
| Brief 1 Q1 no | Every Envoy Gateway option fails; only B remains, on OpenShift only. |
| Brief 1 Q4: `registry.redhat.io` only | The release path changes for every HyperFleet image, not only the gateway. The AAP form no longer avoids a pull secret on OKE. |
| Brief 2 Q1, answered | OSSM does not support Envoy outside the Istio proxy. A.1 continues with HyperFleet as the support owner. |

## Re-Land Checklist

The PR that re-lands the gateway operands in `hyperfleet-operator` must:

1. Register an Envoy Gateway component in `konflux-release-data` and map its release repository in the `hyperfleet` release plan. The registration must merge before the first push build.
2. Build the controller as in the prototype: `ubi9/go-toolset` builder, `ubi9/ubi-minimal` runtime, `GOFIPS140=v1.0.0`, `-tags=fips,no_openssl`, a `fips.go` overlay and the FIPS checks of the container image standard.
3. Use the Konflux controller digest for the controller Deployment, the certgen Job and `shutdownManager.image`.
4. Set the OSSM proxy image, pinned by its manifest-list digest, on every `EnvoyProxy` and in `relatedImages`.
5. Remove `rateLimitDeployment` from the Envoy Gateway config. List exactly two gateway images in `relatedImages`.
6. Render the 429 body only as the local reply mapper above, never with `responseOverride`.
7. Run the 27 trust-contract checks on amd64. Rerun them for every Envoy Gateway or OSSM image bump, and keep the Envoy Gateway minor on the OSSM Envoy minor.
8. Provide the cleanup for clusters that enabled the reverted operands, as the PR 409 review requires.
9. On OKE, supply a pull secret for `registry.redhat.io` through `imagePullSecrets`, or mirror the image. Either needs a `HyperFleetConfig` decision, shared with the Authorino and cert-manager images.
10. Stay on Envoy Gateway v1.9.x until OSSM ships Envoy 1.40, which v1.10 needs.
