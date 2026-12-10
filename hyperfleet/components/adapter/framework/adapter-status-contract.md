---
Status: Active
Owner: HyperFleet Adapter Team
Last Updated: 2026-12-01
---

# HyperFleet Adapter Status Contract

## Table of Contents

- [Overview](#overview)
- [API Endpoints](#api-endpoints)
  - [Status Reporting Endpoint](#status-reporting-endpoint)
  - [Upsert Pattern](#upsert-pattern)
- [Status Payload Structure](#status-payload-structure)
  - [PUT Request (Upsert Adapter Status)](#put-request-upsert-adapter-status)
- [Required Fields](#required-fields)
  - [Adapter Status Request Fields](#adapter-status-request-fields)
  - [Condition Request Fields](#condition-request-fields)
- [Required Conditions](#required-conditions)
  - [1. Applied](#1-applied)
  - [2. Available](#2-available)
  - [3. Health](#3-health)
  - [4. Finalized](#4-finalized)
- [Status Reporting Patterns](#status-reporting-patterns)
  - [Pattern 1: Preconditions NOT Met](#pattern-1-preconditions-not-met)
  - [Pattern 2: Resources Created](#pattern-2-resources-created)
  - [Pattern 3: Workload In Progress](#pattern-3-workload-in-progress)
  - [Pattern 4: Workload Succeeded](#pattern-4-workload-succeeded)
  - [Pattern 5: Workload Failed](#pattern-5-workload-failed)
  - [Pattern 6: Adapter Error](#pattern-6-adapter-error)
- [Optional Fields](#optional-fields)
  - [Data Field](#data-field)
  - [Metadata Field](#metadata-field)
- [Framework Integration](#framework-integration)
  - [Configuration-Based Status Building](#configuration-based-status-building)
  - [Status Evaluation Flow](#status-evaluation-flow)
- [HTTP Headers](#http-headers)
  - [Required Headers](#required-headers)
  - [Example Request](#example-request)
- [Response Codes](#response-codes)
  - [Success Responses](#success-responses)
  - [Error Responses](#error-responses)
- [Best Practices](#best-practices)
  - [1. Always Include All Three Conditions](#1-always-include-all-three-conditions)
  - [2. Use Meaningful Reasons](#2-use-meaningful-reasons)
  - [3. Provide Clear Messages](#3-provide-clear-messages)
  - [4. Let API Manage Timestamps](#4-let-api-manage-timestamps)
  - [5. Always Report observed_generation and observed_time](#5-always-report-observed_generation-and-observed_time)
  - [6. Use Data Field for Structured Information](#6-use-data-field-for-structured-information)
  - [7. Handle Errors Gracefully](#7-handle-errors-gracefully)
  - [8. Always Use PUT](#8-always-use-put)
  - [9. Conditions: reason and message Are Optional](#9-conditions-reason-and-message-are-optional)
- [Versioning](#versioning)
- [References](#references)

## Overview

This document defines the contract between HyperFleet adapters and the HyperFleet API for status reporting. Adapters use this contract to report their progress, state, and outcomes when processing resource events (any entity kind — clusters are the running example throughout).

**Related Documentation:**

- [Adapter Framework Design](./adapter-frame-design.md) - Framework architecture and workflow; configuration structure (including `post.payloads[].build`)
- [Status Guide](../../../docs/status-guide.md) - Comprehensive status guide

---

## API Endpoints

### Status Reporting Endpoint

Status reporting is not limited to clusters: **every entity kind** in the API's
resource registry (clusters, nodepools, and any config-driven entity) exposes
status sub-routes, and a kind-agnostic root endpoint exists for resources
addressed without a plural:

- **Per-entity**: `{hyperfleetApiBaseUrl}/api/hyperfleet/{hyperfleetApiVersion}/{plural}/{id}/statuses`
- **Nested child entities**: `.../{parent_plural}/{parent_id}/{plural}/{id}/statuses` (the API verifies the child belongs to the parent)
- **Kind-agnostic root**: `.../resources/{id}/statuses` (addresses a resource by ID regardless of kind)

For clusters specifically, `{plural}` is `clusters`:
`{hyperfleetApiBaseUrl}/api/hyperfleet/{hyperfleetApiVersion}/clusters/{clusterId}/statuses`

**Methods**:

- `PUT` - Upsert adapter status (create or update)
- `GET` - List adapter statuses for the resource (paginated)

### Upsert Pattern

Adapters **always use PUT** for status reporting:

**API Behavior**:

- The HyperFleet API handles the upsert logic server-side
- If no status is recorded for the adapter on the resource: API creates it
- If one exists: API updates the adapter's status within it
- Idempotent: Same PUT multiple times = same result

**Adapter Implementation**:

- No need to GET first to check if status exists
- Always PUT to the same endpoint
- API handles create-or-update logic automatically
- Simpler adapter code, fewer HTTP requests

---

## Status Payload Structure

### PUT Request (Upsert Adapter Status)

Always PUT the adapter status in this structure. **The adapter sets
`observed_time` to when it observed the resource (`{{ now }}` in the task
config — see [Framework Integration](#framework-integration)); the example
timestamps in this document are fixed, so a report sent by hand (for
example, one of the payloads below sent with curl) must use the current
time**, because a report whose `observed_time` is more than 30 minutes in
the past is rejected with `400` (see the `observed_time` window under
[Adapter Status Request Fields](#adapter-status-request-fields)). The
`metadata` times (`started_time`, `completed_time`) are the job's actual
start and completion times — keep the real values; they are not subject to
the `observed_time` window.

```json
{
  "adapter": "validation",
  "observed_generation": 1,
  "observed_time": "2026-12-03T12:00:05Z",
  "conditions": [
    {
      "type": "Available",
      "status": "False",
      "reason": "JobRunning",
      "message": "Job is executing"
    },
    {
      "type": "Applied",
      "status": "True",
      "reason": "JobLaunched",
      "message": "Job created successfully"
    },
    {
      "type": "Health",
      "status": "True",
      "reason": "NoErrors",
      "message": "Adapter is healthy"
    }
  ],
  "data": {
    "validationResults": {
      "route53ZoneFound": true,
      "s3BucketAccessible": true
    }
  },
  "metadata": {
    "job_name": "validation-cls-123-gen1"
  }
}
```

**Notes**:

- The API will upsert this adapter status (create or update based on adapter name)
- Other adapter statuses for this resource are preserved (not affected by this PUT)
- API will set `created_time` and `last_report_time` automatically
- API will add `last_transition_time` to each condition automatically

---

## Required Fields

### Adapter Status Request Fields

| Field | Required | Type | Description |
|-------|----------|------|-------------|
| `adapter` | **YES** | string | Adapter name, non-empty (e.g., "validation", "dns", "placement") |
| `observed_generation` | **YES** | integer | Resource generation this adapter has reconciled. Must be `>= 1` |
| `observed_time` | **YES** | timestamp | When adapter observed this resource state (RFC3339, API uses this to set `last_report_time`). For non-zero values: at most 5 minutes in the future (clock-skew tolerance) and at most 30 minutes in the past (Sentinel staleness window). A zero or missing `observed_time` is accepted and stamped with the server's current time |
| `conditions` | **YES** | array | Must include the three mandatory types (Available, Applied, Health) — a missing one is rejected with `400`; each entry needs a non-empty, non-duplicated `type` and a valid `status` |
| `data` | NO | object | Adapter-specific structured data (optional) |
| `metadata` | NO | object | Job execution metadata — typed, see [Metadata Field](#metadata-field) |

**Note**: API-managed fields like `created_time`, `last_report_time`, and condition `last_transition_time` are NOT included in the request - they are set by the API automatically.

**Discard rules**: these checks run only **after** field validation passes and the resource is resolved — a report with an invalid field (for example, an out-of-window `observed_time`) is rejected with `400` before any discard rule is evaluated. One exception: the missing-mandatory-condition check is service-level and runs **after** the generation and `observed_time` discards (see [Required Conditions](#required-conditions)) — a stale or future report that is also missing a mandatory condition gets `204`, not `400`. The API silently discards a status update (responding `204 No Content`, see [Response Codes](#response-codes)) when:

- `observed_generation` is greater than the resource's current generation (future), or less than the generation already recorded for this adapter (stale)
- `observed_time` is earlier than the observed time already recorded for the same generation
- the `Available` condition reports `Unknown` **after the adapter's first report** for the resource. The first report with `Available=Unknown` is exempt — it is accepted and stored, but does not trigger aggregation; subsequent reports with `Available=Unknown` are discarded in full, including any `Finalized=True` condition they carry

A discarded update does not modify any state.

### Condition Request Fields

| Field | Required | Type | Description |
|-------|----------|------|-------------|
| `type` | **YES** | string | Condition type; non-empty and not duplicated within the same request. The API requires the three mandatory types to be present; the framework always includes "Finalized" in its reports |
| `status` | **YES** | string | "True", "False", or "Unknown" |
| `reason` | NO | string | Short reason code (e.g., "JobSucceeded", "PreconditionsNotMet") |
| `message` | NO | string | Human-readable message |

**Note**: The `last_transition_time` field is NOT sent in the request - it is added by the API automatically when the condition status changes.

---

## Required Conditions

Every adapter status update **MUST** include these three conditions — if any
is missing, the API rejects the request with `400 Bad Request`
(service-level validation; the handler layer separately enforces format:
non-empty, non-duplicated types and a valid `status`). This check runs
**after** the generation and `observed_time` discard rules, so a report that
is discarded as stale or future never reaches it and gets `204` instead.
The framework additionally reports [Finalized](#4-finalized) on every
update (it is optional in the API's schema).

### 1. Applied

**Purpose**: Have resources been successfully applied to Kubernetes?

**Meaning**:

- `True` - Resources exist and are applied (created or already existed)
- `False` - Resources not applied (preconditions not met, or resources don't exist)

**Status Values**:

- `True` - Resources are applied
- `False` - Resources are not applied

**Common Reasons**:

- `ResourcesCreated` - Resources were created successfully
- `ResourcesExist` - Resources already exist
- `PreconditionsNotMet` - Preconditions failed, resources not created
- `ResourceCreationFailed` - Failed to create resources

**Example** (in request):

```json
{
  "type": "Applied",
  "status": "True",
  "reason": "ResourcesCreated",
  "message": "All Kubernetes resources created successfully"
}
```

### 2. Available

**Purpose**: Has the adapter completed its work successfully?

**Meaning**:

- `True` - Adapter finished successfully, all requirements met, workload completed
- `False` - Adapter failed, incomplete, or still in progress

**Status Values**:

- `True` - Workload completed successfully
- `False` - Workload in progress, failed, or not started

**Common Reasons**:

- `JobSucceeded` - Job/workload completed successfully
- `PostconditionsMet` - All postconditions satisfied
- `JobRunning` - Job/workload still executing
- `PostconditionsNotMet` - Postconditions not satisfied yet
- `JobFailed` - Job/workload failed
- `PreconditionsNotMet` - Cannot start (preconditions not met)

**Example** (in request):

```json
{
  "type": "Available",
  "status": "True",
  "reason": "JobSucceeded",
  "message": "Validation Job completed successfully"
}
```

### 3. Health

**Purpose**: Is the adapter healthy (no errors, no failures)?

**Meaning**:

- `True` - Adapter is healthy, no errors detected
- `False` - Adapter encountered errors or failures

**Status Values**:

- `True` - No errors, adapter is healthy
- `False` - Errors detected, adapter is unhealthy

**Common Reasons**:

- `AllChecksPass` - All health checks passed
- `NoErrors` - No errors detected
- `AdapterError` - Adapter encountered an internal error
- `KubernetesAPIFailure` - Failed to connect to Kubernetes API
- `ResourceFailure` - Resource failures detected

**Example** (in request):

```json
{
  "type": "Health",
  "status": "True",
  "reason": "AllChecksPass",
  "message": "All health checks passed"
}
```

### 4. Finalized

**Purpose**: Has the adapter completed its deletion-lifecycle work for the
resource? Reported by the framework on **every** report (`False` outside
deletion); the API reads it only when the resource has `deleted_time` set —
until then it is ignored.

**Meaning**:

- `True` - The adapter confirmed cleanup: resource-owning adapters report it
  after their resources are confirmed absent; non-resource-owning adapters
  report it immediately
- `False` - Cleanup not confirmed yet — the adapter has not finished its
  deletion work

**Status Values**:

- `True` - Deletion work complete
- `False` - Deletion work pending
- `Unknown` - Deletion state cannot be determined

**API behavior**: the API recomputes the **reported resource's** `Reconciled`
condition from its adapters' `Finalized` statuses — a child resource's
`Reconciled` is only ever recomputed from the child's own reports — and gates
the database deletion of the resource on `deleted_time` set plus
`Reconciled=True`. While child resources remain under a deleting resource,
they keep its `Reconciled` `False` until they are gone. Until every adapter
in the resource's `required_adapters` reports `Finalized=True`, the API waits
for retry/reconciliation. See
[Adapter Flow Diagrams](./adapter-flow-diagrams.md) for the full deletion
sequence and the condition truth table.

**Common Reasons**:

- Cleanup confirmed (resources absent after deletion)
- Cleanup pending (deletion still in progress or not started)

**Example** (in request, deletion flow):

```json
{
  "type": "Finalized",
  "status": "True",
  "reason": "CleanupConfirmed",
  "message": "All owned resources confirmed absent"
}
```

---

## Status Reporting Patterns

Based on the adapter workflow state, adapters report status using these patterns:

### Pattern 1: Preconditions NOT Met

**When**: Preconditions fail, adapter cannot act

**Request Payload**:

```json
{
  "adapter": "dns",
  "observed_generation": 1,
  "observed_time": "2025-10-17T12:00:00Z",
  "conditions": [
    {
      "type": "Applied",
      "status": "False",
      "reason": "PreconditionsNotMet",
      "message": "Dependencies not satisfied: validation adapter not available"
    },
    {
      "type": "Available",
      "status": "False",
      "reason": "PreconditionsNotMet",
      "message": "Cannot proceed until dependencies are satisfied"
    },
    {
      "type": "Health",
      "status": "True",
      "reason": "NoErrors",
      "message": "Adapter is healthy, waiting for dependencies"
    }
  ]
}
```

### Pattern 2: Resources Created

**When**: Resources didn't exist, adapter created them

**Request Payload**:

```json
{
  "adapter": "validation",
  "observed_generation": 1,
  "observed_time": "2025-10-17T12:00:10Z",
  "conditions": [
    {
      "type": "Applied",
      "status": "True",
      "reason": "ResourcesCreated",
      "message": "All Kubernetes resources created successfully"
    },
    {
      "type": "Available",
      "status": "False",
      "reason": "WorkloadInProgress",
      "message": "Resources created, workload executing"
    },
    {
      "type": "Health",
      "status": "True",
      "reason": "NoErrors",
      "message": "Adapter is healthy"
    }
  ]
}
```

### Pattern 3: Workload In Progress

**When**: Resources exist, postconditions not met yet

**Request Payload**:

```json
{
  "adapter": "validation",
  "observed_generation": 1,
  "observed_time": "2025-10-17T12:01:00Z",
  "conditions": [
    {
      "type": "Applied",
      "status": "True",
      "reason": "ResourcesExist",
      "message": "Resources are applied"
    },
    {
      "type": "Available",
      "status": "False",
      "reason": "PostconditionsNotMet",
      "message": "Workload still running, postconditions not satisfied"
    },
    {
      "type": "Health",
      "status": "True",
      "reason": "AllChecksPass",
      "message": "All health checks passed"
    }
  ]
}
```

### Pattern 4: Workload Succeeded

**When**: Resources exist, postconditions met, workload succeeded

**Request Payload**:

```json
{
  "adapter": "validation",
  "observed_generation": 1,
  "observed_time": "2025-10-17T12:02:00Z",
  "conditions": [
    {
      "type": "Applied",
      "status": "True",
      "reason": "ResourcesExist",
      "message": "Resources are applied"
    },
    {
      "type": "Available",
      "status": "True",
      "reason": "PostconditionsMet",
      "message": "Workload completed successfully, all postconditions satisfied"
    },
    {
      "type": "Health",
      "status": "True",
      "reason": "AllChecksPass",
      "message": "All health checks passed"
    }
  ]
}
```

### Pattern 5: Workload Failed

**When**: Resources exist, postconditions met, but workload failed

**Request Payload**:

```json
{
  "adapter": "validation",
  "observed_generation": 1,
  "observed_time": "2025-10-17T12:02:30Z",
  "conditions": [
    {
      "type": "Applied",
      "status": "True",
      "reason": "ResourcesExist",
      "message": "Resources are applied"
    },
    {
      "type": "Available",
      "status": "False",
      "reason": "WorkloadFailed",
      "message": "Workload failed: Job exited with error code 1"
    },
    {
      "type": "Health",
      "status": "True",
      "reason": "EventProcessed",
      "message": "Event processed: adapter is in healthy status"
    }
  ]
}
```

### Pattern 6: Adapter Error

**When**: Adapter encountered an internal error

**Request Payload**:

```json
{
  "adapter": "validation",
  "observed_generation": 1,
  "observed_time": "2025-10-17T12:00:15Z",
  "conditions": [
    {
      "type": "Applied",
      "status": "False",
      "reason": "AdapterError",
      "message": "Failed to connect to Kubernetes API"
    },
    {
      "type": "Available",
      "status": "False",
      "reason": "AdapterError",
      "message": "Adapter cannot perform its work due to internal error"
    },
    {
      "type": "Health",
      "status": "False",
      "reason": "AdapterError",
      "message": "Adapter encountered an error: connection timeout"
    }
  ]
}
```

---

## Optional Fields

### Data Field

The `data` field allows adapters to report structured, adapter-specific information:

**Structure**: Free-form JSON object

**Examples**:

**Validation Adapter**:

```json
{
  "data": {
    "validationResults": {
      "route53": {
        "zoneId": "Z1234567890ABC",
        "zoneName": "example.com",
        "found": true
      },
      "s3": {
        "bucketName": "hyperfleet-clusters",
        "accessible": true,
        "region": "us-east-1"
      },
      "quotas": {
        "vpcLimit": 5,
        "vpcUsed": 2,
        "sufficient": true
      }
    },
    "checksPerformed": 15,
    "checksPassed": 15,
    "checksFailed": 0
  }
}
```

**DNS Adapter**:

```json
{
  "data": {
    "dnsRecords": [
      {
        "name": "api.cluster.example.com",
        "type": "A",
        "value": "1.2.3.4",
        "created": true
      }
    ],
    "certificates": {
      "apiCert": {
        "name": "api-cluster-example-com",
        "status": "Ready",
        "expiresAt": "2026-10-17T12:00:00Z"
      }
    }
  }
}
```

**Infrastructure Adapter**:

```json
{
  "data": {
    "resources": {
      "vpcId": "vpc-123abc456def",
      "subnetIds": ["subnet-111", "subnet-222", "subnet-333"],
      "securityGroupId": "sg-789ghi",
      "natGatewayId": "nat-012jkl"
    },
    "timing": {
      "vpcCreation": "12s",
      "subnetCreation": "8s",
      "totalTime": "45s"
    }
  }
}
```

### Metadata Field

The `metadata` field reports job execution metadata. It is a **typed object**
defined by the API schema — unknown fields are silently dropped on decode, so
only the fields below are stored:

| Field | Type | Description |
|-------|------|-------------|
| `attempt` | integer | Attempt number of the Job/workload |
| `started_time` | timestamp | When the Job/workload started |
| `completed_time` | timestamp | When the Job/workload completed |
| `duration` | string | Time taken to execute |
| `job_name` | string | Name of the Kubernetes Job/workload |
| `job_namespace` | string | Namespace of the Job/workload |

All fields are optional.

**Example**:

```json
{
  "metadata": {
    "job_name": "validation-cls-123-gen1",
    "job_namespace": "hyperfleet-system",
    "attempt": 1,
    "started_time": "2025-10-17T12:00:05Z",
    "completed_time": "2025-10-17T12:02:00Z",
    "duration": "115s"
  }
}
```

---

## Framework Integration

### Configuration-Based Status Building

The adapter framework builds status payloads from the task config's
`post.payloads[].build`. Each payload has a `name` and a `build` structure
that is evaluated and converted to JSON at runtime — the build carries the
request fields directly (`adapter`, `observed_generation`, `observed_time`)
plus the `conditions` list: one entry per condition, with a literal `type`
and CEL expression objects for `status`, `reason`, and `message`, evaluated
against tracked resources (`resources.*`) and the execution context. The
optional `data` key holds custom data expressions, which may reference
external resources from other namespaces.

Post-actions are configured in `post.post_actions`: each has a `name`, an
optional `when` CEL expression gating execution, and an `api_call` with
`method`, `url`, `headers`, and `body`.

**Example Configuration** (mirroring the framework's own task-config test
data):

```yaml
post:
  payloads:
    - name: clusterStatusPayload
      build:
        adapter: '{{ .adapter.name }}'
        conditions:
          # Applied: resource manifest applied
          - type: Applied
            message:
              expression: |
                has(resources.clusterConfigMap)
                  ? "clusterConfigMap manifest applied successfully"
                  : "clusterConfigMap is pending to be applied"
            reason:
              expression: |
                has(resources.clusterConfigMap.metadata.resourceVersion)
                  ? "ConfigMapApplied"
                  : "ConfigMapPending"
            status:
              expression: |
                has(resources.clusterConfigMap.metadata.resourceVersion) ? "True" : "False"
          # Available: resource ready
          - type: Available
            message:
              expression: |
                has(resources.clusterConfigMap.metadata.resourceVersion)
                  ? "clusterConfigMap has been created"
                  : "clusterConfigMap is not yet available"
            reason:
              expression: |
                has(resources.clusterConfigMap.metadata.resourceVersion) ? "ConfigMapAvailable" : "ConfigMapPending"
            status:
              expression: |
                has(resources.clusterConfigMap.metadata.resourceVersion) ? "True" : "False"
          # Health: adapter execution status (runtime)
          - type: Health
            message:
              expression: |
                adapter.?errorMessage.orValue("") != "" ? adapter.?errorMessage.orValue("") : "All adapter operations in progress or completed successfully"
            reason:
              expression: |
                adapter.?errorReason.orValue("") != "" ? adapter.?errorReason.orValue("") : "Healthy"
            status:
              expression: |
                adapter.?executionStatus.orValue("") == "success" ? "True" : "False"
        observed_generation:
          expression: generation
        observed_time: '{{ now | date "2006-01-02T15:04:05Z07:00" }}'
  post_actions:
    - name: updateStatus
      when:
        expression: "!adapter.resourcesSkipped"
      api_call:
        method: PUT
        url: '{{ .hyperfleetApiBaseUrl }}/api/hyperfleet/{{ .hyperfleetApiVersion }}/clusters/{{ .clusterId }}/statuses'
        headers:
          - name: Authorization
            value: 'Bearer {{ .hyperfleetApiToken }}'
          - name: Content-Type
            value: application/json
        body: '{{ .clusterStatusPayload }}'
```

### Status Evaluation Flow

1. **Discover Tracked Resources**: Use `track.discovery` rules to find resources
2. **Build Variables Map**: Include `resources.*`, `externalResources.*`, parameters
3. **Evaluate Conditions**: Evaluate each condition entry's CEL expressions (`status`, `reason`, `message`)
4. **Evaluate Data**: Evaluate CEL expressions for custom data fields
5. **Build Payload**: Construct status payload with conditions and data
6. **Execute Post-Actions**: PUT to HyperFleet API endpoint (gated by the action's `when` expression, when set)

---

## HTTP Headers

### Required Headers

**Authorization**:

```text
Authorization: Bearer {hyperfleetApiToken}
```

**Content-Type**:

```text
Content-Type: application/json
```

### Example Request

(Replace `observed_time` with your current observation time — see the note
under [PUT Request](#put-request-upsert-adapter-status).)

```http
PUT /api/hyperfleet/v1/clusters/cls-123/statuses HTTP/1.1
Host: api.hyperfleet.example.com
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "adapter": "validation",
  "observed_generation": 1,
  "observed_time": "2026-12-03T12:00:05Z",
  "conditions": [
    {
      "type": "Available",
      "status": "True",
      "reason": "JobSucceeded",
      "message": "Validation completed successfully"
    },
    {
      "type": "Applied",
      "status": "True",
      "reason": "ResourcesCreated",
      "message": "All resources applied"
    },
    {
      "type": "Health",
      "status": "True",
      "reason": "NoErrors",
      "message": "Adapter is healthy"
    }
  ],
  "data": {
    "validation_results": {
      "total_tests": 30,
      "passed": 30
    }
  },
  "metadata": {
    "job_name": "validation-cls-123-gen1"
  }
}
```

---

## Response Codes

### Success Responses

- `201 Created` - Status upserted successfully (created or updated); the response body carries the stored adapter status
- `204 No Content` - The update was accepted but **silently discarded**: no state was modified (see the discard rules under [Adapter Status Request Fields](#adapter-status-request-fields)). A `204` is not an error. Most discard conditions are stable for an identical payload — an immediately replayed report that is stale (older generation or older `observed_time` than the recorded one) will be discarded again. The exception is a **future-generation** report: if the resource's generation advances while the report's `observed_time` is still within the acceptance window, replaying the same payload may then be accepted — provided it also passes the remaining discard rules (notably the stale `observed_time` check against the recorded status, and `Available` not reporting `Unknown` after the first report)

### Error Responses

- `400 Bad Request` - Invalid payload structure or field validation (missing `adapter`, `observed_generation < 1`, missing mandatory condition, invalid condition `status`, duplicated condition `type`, non-zero `observed_time` outside the accepted window). A zero or missing `observed_time` is not a `400` — it is accepted and stamped with the server's current time
- `401 Unauthorized` - Missing or invalid authentication token
- `404 Not Found` - Resource (or parent, on nested routes) not found
- `405 Method Not Allowed` - Method not registered for the route (e.g., `POST` on a `/statuses` path); returned by the router as the stdlib plain-text response with an `Allow` header, **not** as Problem Details
- `409 Conflict` - The upsert hit the unique constraint on concurrent reports for the same adapter; replaying the same `PUT` resolves it — the winning entry now exists, so the retry takes the update path
- `500 Internal Server Error` - Server error
- `503 Service Unavailable` - Database connection unavailable; this is the error an adapter should retry — replay the same `PUT` (see [Best Practice 8](#8-always-use-put))

**Error body format**: the error responses above (except `405`) use [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)
Problem Details, served with `Content-Type: application/problem+json`. The
field semantics, the registered problem-type URIs, and the
`HYPERFLEET-{CATEGORY}-{NUMBER}` code catalog are defined in the
[Error Model standard](../../../standards/error-model.md) — `type`, `title`,
and `status` are required, and `errors` entries carry `field`, `message`,
`constraint`, and optionally the invalid `value`. Example — the
`observed_generation < 1` rejection (a validation error: the registered
validation-error problem type and code `HYPERFLEET-VAL-000`; the reason is
carried in `detail`, and the `errors` array is included **only when the
server has field-level details**, so this one has none):

```json
{
  "type": "https://api.hyperfleet.io/errors/validation-error",
  "title": "Validation Failed",
  "status": 400,
  "detail": "observed_generation must be >= 1",
  "instance": "/api/hyperfleet/v1/clusters/cls-123/statuses",
  "code": "HYPERFLEET-VAL-000",
  "timestamp": "2026-12-03T12:00:00Z",
  "trace_id": "abc123def456"
}
```

---

## Best Practices

### 1. Always Include All Three Conditions

Every status update must include the Applied, Available, and Health conditions — the API rejects the request with `400 Bad Request` if any is missing (unless the report is discarded first as stale or future, which returns `204`), and aggregation and dashboards rely on the trio.

### 2. Use Meaningful Reasons

Use consistent reason codes that clearly indicate the state:

- `ResourcesCreated`, `ResourcesExist`, `PreconditionsNotMet`
- `JobSucceeded`, `JobRunning`, `JobFailed`, `PostconditionsMet`
- `AllChecksPass`, `AdapterError`, `KubernetesAPIFailure`

### 3. Provide Clear Messages

Messages should be human-readable and provide context:

- ✅ "Validation Job completed successfully after 115 seconds"
- ❌ "Done"

### 4. Let API Manage Timestamps

Don't send `last_transition_time` or `last_report_time` in requests - the API manages these automatically based on `observed_time` and condition status changes.

### 5. Always Report observed_generation and observed_time

- `observed_generation`: The resource generation you've reconciled (`>= 1`; the API discards future and stale generations)
- `observed_time`: When you observed the resource state (use current timestamp; zero or missing gets the server's time, out-of-window values are rejected)

### 6. Use Data Field for Structured Information

Use the `data` field for adapter-specific structured data that other components might need.

### 7. Handle Errors Gracefully

Report adapter errors with `Health=False` and appropriate error messages.

### 8. Always Use PUT

Report status with **PUT** only. The API applies [upsert semantics](#upsert-pattern) on the status resource: the first write creates your adapter’s entry if needed; later writes replace that entry (other adapters’ statuses on the same resource are unchanged). Repeating the same PUT is safe, so **retries after timeouts or `5xx` responses should replay the same request** rather than using a new verb or URL — with one caveat: a replay keeps the original `observed_time`, so a retry more than 30 minutes later gets `400` (see the `observed_time` window under [Adapter Status Request Fields](#adapter-status-request-fields)); a late retry needs a fresh `observed_time`. The framework builds the payload once per execution — the client's retry loop reuses the rendered bytes, so `{{ now }}` stays fixed across a request's in-flight retries; a fresh timestamp comes from a new execution (or a rebuilt payload, for hand-sent retries).

- **One URL per resource**: `PUT …/api/hyperfleet/{hyperfleetApiVersion}/{plural}/{id}/statuses` (same path every reconcile; no “create vs update” branch in the adapter; the diagram below shows the clusters example).
- **No prerequisite GET**: you do not need to read existing status before reporting.
- **Headers**: `Authorization: Bearer <token>` and `Content-Type: application/json` (see [HTTP Headers](#http-headers)).

```text
  Adapter                                      HyperFleet API
     |                                                   |
     |  PUT /api/hyperfleet/{hyperfleetApiVersion}/      |
     |      clusters/{clusterId}/statuses                |
     |                                                   |
     |  Authorization: Bearer <token>                    |
     |  Content-Type: application/json                   |
     |  -----------------------------------------------> |
     |  adapter, observed_generation, observed_time,     |
     |  conditions[], optional data, optional meta       |
     |                                                   |
     |  201 Created (created or updated)                 |
     |     — or 204 No Content if silently discarded     |
     |     (stale/future generation, stale observed_time)|
     |  <----------------------------------------------- |
```

### 9. Conditions: reason and message Are Optional

While recommended for debugging, `reason` and `message` fields in conditions are optional in the API schema.

---

## Versioning

This contract is versioned with the HyperFleet API version. Adapters must use the API version specified in their configuration (`hyperfleetApiVersion`).

**Current Version**: `v1`

---

## References

- [Kubernetes Conditions](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-conditions) - Inspiration for condition structure
- [Status Guide](../../../docs/status-guide.md) - Comprehensive status guide
- [Adapter Framework Design](./adapter-frame-design.md) - Framework architecture
