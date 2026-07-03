# SY Platform API Endpoint Naming Recommendations

**Version:** 1.0  
**Status:** Finalized from current conversation  
**Valid as of:** 2026-07-01  
**Scope:** Generic REST API endpoint naming guidance for SY Platform services, including SAP IDM to Microsoft Entra ID migration APIs, workflow APIs, annotation APIs, mapping APIs, and integration APIs.

---

## 1. Final Recommendation

Use **REST-first, resource-oriented, noun-based API endpoints** with explicit major versioning in the URL path.

Recommended base pattern:

```http
/api/v1/{resource-collection}
/api/v1/{resource-collection}/{resourceId}
/api/v1/{parent-collection}/{parentId}/{child-collection}
/api/v1/{parent-collection}/{parentId}/{child-collection}/{childId}
```

For SY Platform external APIs, prefer:

```http
/api/v1/...
```

Do **not** use action/verb-style endpoints as the default:

```http
/createIntegration
/getIntegrationStatus
/approveIntegrationSuccess
/denyIntegrationSuccess
```

Instead, model actions as either:

1. HTTP methods applied to resources, or
2. child resources such as `decisions`, `validations`, `submissions`, `approvals`, or `executions`.

---

## 2. Core Naming Rules

### 2.1 Use nouns for resources, not verbs

Endpoint paths should represent resources. The HTTP method expresses the action.

Good:

```http
POST /api/v1/engagements/{engagementId}/migration-integrations
GET  /api/v1/engagements/{engagementId}/migration-integrations/{integrationId}
```

Avoid:

```http
POST /api/v1/createIntegration
GET  /api/v1/getIntegrationStatus
```

Reason: REST APIs should expose resources. `POST`, `GET`, `PATCH`, `PUT`, and `DELETE` already express the operation.

---

### 2.2 Use plural collection names

Use plural nouns for collections.

Good:

```http
/api/v1/engagements
/api/v1/migration-integrations
/api/v1/success-decisions
/api/v1/annotation-decision-cards
/api/v1/mapping-artifacts
```

Avoid:

```http
/api/v1/engagement
/api/v1/migration-integration
/api/v1/mapping-artifact
```

Exception: true singleton resources can be singular, but use them rarely and deliberately.

---

### 2.3 Use lowercase kebab-case for path segments

Use lowercase words separated by hyphens.

Good:

```http
/api/v1/migration-integrations
/api/v1/success-decisions
/api/v1/annotation-decision-cards
```

Avoid:

```http
/api/v1/migrationIntegrations
/api/v1/MigrationIntegrations
/api/v1/migration_integrations
```

Reason: kebab-case is readable, URL-friendly, and common in public REST APIs.

---

### 2.4 Use IDs only for specific resource instances

Use IDs when addressing a specific resource.

Good:

```http
GET /api/v1/engagements/{engagementId}/migration-integrations/{integrationId}
```

Avoid overloading a parent ID to mean a child resource:

```http
GET /api/v1/integration/{engagementId}
```

Reason: an engagement and an integration are different resources. The API should make this clear.

---

## 3. Versioning Decision

### 3.1 Use URL path versioning as the SY default

Use:

```http
/api/v1/...
```

Example:

```http
POST /api/v1/engagements/{engagementId}/migration-integrations
```

### 3.2 Version only major breaking API contracts

Use `v1`, `v2`, `v3`, etc. for major breaking API changes.

Do not use patch/minor versions in the URL path:

```http
/api/v1.1/...
/api/v1.0.3/...
```

### 3.3 Why path versioning instead of header versioning by default?

Header versioning is technically valid, but it is not the SY default for external APIs.

| Versioning style | Example | SY recommendation |
|---|---|---|
| Path | `/api/v1/migration-integrations` | Default |
| Query | `/api/migration-integrations?api-version=1` | Acceptable for Azure-style APIs or special cases |
| Header | `Api-Version: v1` | Use only for controlled/internal clients or deliberate content negotiation |

Path versioning is preferred because it is:

- visible in browser, logs, traces, support tickets, screenshots, APIM routes, and OpenAPI definitions;
- simpler for external consumers;
- easier to route and operate through API gateways;
- aligned with common public API practice, including Google API versioning guidance.

---

## 4. Parent/Child Resource Design

### 4.1 Use nesting when the child is strongly scoped by the parent

For SY Platform, engagement-scoped resources should usually include the engagement in the path.

Recommended:

```http
POST /api/v1/engagements/{engagementId}/migration-integrations
GET  /api/v1/engagements/{engagementId}/migration-integrations/{integrationId}
```

This is better than:

```http
POST /api/v1/migration-integrations
GET  /api/v1/migration-integrations/{integrationId}
```

when the integration belongs to an engagement and tenant/engagement scoping matters.

### 4.2 Avoid excessive nesting

Do not create deeply nested paths unless each level is required for security, identity, or resource ownership.

Avoid:

```http
/api/v1/customers/{customerId}/environments/{environmentId}/engagements/{engagementId}/migration-integrations/{integrationId}/runs/{runId}/steps/{stepId}
```

Prefer shorter scoped paths when IDs are globally unique and authorization can be enforced server-side:

```http
/api/v1/engagements/{engagementId}/migration-integrations/{integrationId}
/api/v1/migration-runs/{runId}
```

---

## 5. Long-Running Operations

### 5.1 Prefer resource status in the existing resource GET when simple

For SY migration workflows, the existing integration resource can usually carry both business state and processing state.

Recommended simple pattern:

```http
POST /api/v1/engagements/{engagementId}/migration-integrations
GET  /api/v1/engagements/{engagementId}/migration-integrations/{integrationId}
```

Example GET response:

```json
{
  "integrationId": "mi-456",
  "engagementId": "eng-123",
  "status": "RUNNING",
  "currentStep": "VALIDATING_ENTRA_OBJECTS",
  "progressPercent": 65,
  "createdAt": "2026-07-01T10:00:00Z",
  "updatedAt": "2026-07-01T10:05:00Z"
}
```

### 5.2 Use separate operation resources only when needed

Use `/operations/{operationId}` only when the operation has an independent lifecycle from the business resource.

Use it for cases such as:

- multiple retry attempts for the same resource;
- import/export jobs;
- validation runs;
- file-processing jobs;
- bulk background operations;
- long-running technical processes where the operation itself must be audited separately.

Pattern:

```http
POST /api/v1/engagements/{engagementId}/migration-integrations
GET  /api/v1/operations/{operationId}
```

For the current SAP IDM to Entra ID migration integration case, the finalized recommendation is to keep it simple and use the integration resource GET unless a separate operation lifecycle is clearly required.

---

## 6. Approval, Denial, and Decision APIs

### 6.1 Do not model approve/reject as verb endpoints

Avoid:

```http
POST /api/v1/approveIntegrationSuccess
POST /api/v1/denyIntegrationSuccess
POST /api/v1/migration-integrations/{integrationId}/approve
POST /api/v1/migration-integrations/{integrationId}/deny
```

### 6.2 Model approval/rejection as a decision resource

Recommended:

```http
POST /api/v1/engagements/{engagementId}/migration-integrations/{integrationId}/success-decisions
GET  /api/v1/engagements/{engagementId}/migration-integrations/{integrationId}/success-decisions
```

Approval request:

```json
{
  "decision": "approved",
  "comment": "Validation evidence reviewed and accepted."
}
```

Rejection request:

```json
{
  "decision": "rejected",
  "comment": "Mismatch found in Entra group assignment validation."
}
```

Reason: approval and rejection are values of a governed decision resource. This supports auditability, evidence capture, lifecycle controls, and compliance.

---

## 7. Recommended Endpoint Set for SAP IDM to Entra ID Migration Integration

Finalized concise API set:

```http
POST /api/v1/engagements/{engagementId}/migration-integrations
GET  /api/v1/engagements/{engagementId}/migration-integrations/{integrationId}

POST /api/v1/engagements/{engagementId}/migration-integrations/{integrationId}/success-decisions
GET  /api/v1/engagements/{engagementId}/migration-integrations/{integrationId}/success-decisions
```

Optional, only if the operation lifecycle becomes separate:

```http
GET /api/v1/operations/{operationId}
```

---

## 8. HTTP Method Rules

| HTTP method | Use for | Example |
|---|---|---|
| `GET` | Read a resource or collection | `GET /api/v1/engagements/{engagementId}/migration-integrations/{integrationId}` |
| `POST` | Create a resource or submit a command-like resource | `POST /api/v1/engagements/{engagementId}/migration-integrations` |
| `PATCH` | Partially update a resource | `PATCH /api/v1/migration-integrations/{integrationId}` |
| `PUT` | Replace an entire resource where appropriate | `PUT /api/v1/configurations/{configurationId}` |
| `DELETE` | Delete/cancel/remove where business rules allow | `DELETE /api/v1/drafts/{draftId}` |

For governed workflows, prefer explicit child resources over ambiguous updates when auditability matters.

Example:

```http
POST /api/v1/engagements/{engagementId}/migration-integrations/{integrationId}/success-decisions
```

is better than:

```http
PATCH /api/v1/engagements/{engagementId}/migration-integrations/{integrationId}
```

when the action must create a durable approval/rejection record.

---

## 9. HTTP Status Code Guidance

| Scenario | Recommended status |
|---|---:|
| Resource created synchronously | `201 Created` |
| Long-running workflow accepted | `202 Accepted` |
| Resource read successfully | `200 OK` |
| Validation error | `400 Bad Request` or `422 Unprocessable Entity` |
| Unauthenticated | `401 Unauthorized` |
| Authenticated but not allowed | `403 Forbidden` |
| Resource not found | `404 Not Found` |
| Invalid lifecycle transition | `409 Conflict` |
| Rate limit exceeded | `429 Too Many Requests` |
| Unexpected server error | `500 Internal Server Error` |
| Dependency unavailable | `503 Service Unavailable` |

Example: if an approver tries to approve a migration integration that is not in `SUCCESS_PENDING_APPROVAL`, return:

```http
409 Conflict
```

---

## 10. Lifecycle State Naming

Use explicit state names in response bodies, not in endpoint paths.

Good:

```json
{
  "status": "SUCCESS_PENDING_APPROVAL"
}
```

Avoid:

```http
GET /api/v1/success-pending-approval-integrations/{integrationId}
```

Recommended status examples:

```text
SUBMITTED
RUNNING
VALIDATION_FAILED
SUCCESS_PENDING_APPROVAL
APPROVED
REJECTED
FAILED
CANCELLED
```

---

## 11. Query Parameters

Use query parameters for filtering, sorting, pagination, and sparse field selection.

Examples:

```http
GET /api/v1/engagements/{engagementId}/migration-integrations?status=RUNNING
GET /api/v1/engagements/{engagementId}/migration-integrations?pageSize=50&continuationToken=...
GET /api/v1/engagements/{engagementId}/migration-integrations?sort=-createdAt
```

Do not use query parameters for primary resource identity when the resource has a stable identifier.

Avoid:

```http
GET /api/v1/migration-integrations?integrationId=mi-456
```

Prefer:

```http
GET /api/v1/engagements/{engagementId}/migration-integrations/{integrationId}
```

---

## 12. API Contract and DTO Rules

Every endpoint should have explicit request and response DTOs.

Minimum requirements:

- request schema;
- response schema;
- error schema;
- status codes;
- authorization requirements;
- idempotency behavior;
- audit behavior;
- correlation ID behavior;
- rate-limit behavior.

Example error response:

```json
{
  "error": {
    "code": "INVALID_LIFECYCLE_TRANSITION",
    "message": "The integration is not ready for a success decision.",
    "correlationId": "01J...",
    "details": []
  }
}
```

---

## 13. Security, Audit, and Compliance Naming Implications

For SY Platform, endpoint naming is not only aesthetics. It affects security and auditability.

Required implications:

- Include `engagementId` in the path when it materially strengthens scoping, authorization, and audit trails.
- Do not rely on a client-provided `engagementId` in the request body when the path already identifies the engagement.
- Validate that the authenticated principal has access to the engagement and resource.
- Treat approval/rejection as durable decision records, not transient action calls.
- Capture approver identity, timestamp, decision, comment, evidence references, and correlation ID.
- Use idempotency keys for non-idempotent `POST` operations where retries are expected.
- Never expose raw customer secrets, source credentials, tokens, or sensitive payloads in URLs.

---

## 14. Anti-Patterns to Avoid

| Anti-pattern | Example | Better |
|---|---|---|
| Verb endpoint | `/createIntegration` | `POST /migration-integrations` |
| Hidden parent scope | `GET /integration/{engagementId}` | `GET /engagements/{engagementId}/migration-integrations/{integrationId}` |
| Approve/reject as verbs | `/approveIntegrationSuccess` | `POST /success-decisions` |
| Too-deep nesting | `/customers/{c}/envs/{e}/engagements/{g}/...` | Keep only necessary scope |
| Header versioning by default | `Api-Version: v1` | `/api/v1/...` |
| Status in path | `/running-integrations` | `?status=RUNNING` |
| SemVer in path | `/api/v1.0.3/...` | `/api/v1/...` |
| ORM exposed directly | response equals DB row | response DTO |

---

## 15. Questions You Should Have Asked But Did Not Ask

These are not blockers for the naming standard, but should be answered before final OpenAPI/implementation:

1. Are API consumers only the SY UI, or will customers and partners call these APIs directly?
2. Are `integrationId` values globally unique across all engagements, tenants, and environments?
3. Should approval/rejection be single-decision only, or should multiple decision records be allowed with supersession?
4. Should `success-decisions` require evidence references, not only comments?
5. What exact lifecycle states are allowed for migration integrations?
6. Should approval/rejection require optimistic concurrency using `ETag` / `If-Match`?
7. Should creation APIs require an `Idempotency-Key` header?
8. Who is authorized to create, view, approve, reject, cancel, and retry integrations?
9. Should API paths expose tenant IDs, or should tenant scope always come from Entra token claims?
10. Are operation resources needed for validation runs, retry attempts, file imports, or bulk execution jobs?
11. What pagination model is standard: cursor, continuation token, or offset?
12. What audit/evidence fields are mandatory in every decision response?
13. What error-code taxonomy should be standardized across SY APIs?
14. Should cancellation be modeled as `POST /cancellation-requests` rather than `DELETE` or `PATCH`?
15. Which APIs are public, partner-facing, customer-facing, or internal-only?

---

## 16. Proof and Source Basis

This standard is based on the following current guidance and SY decisions:

1. Microsoft REST API design guidance recommends resource-oriented URI naming and using nouns for resources; HTTP methods carry the action semantics.
2. Microsoft REST API design guidance describes asynchronous operations using `202 Accepted` and status endpoints for long-running work.
3. Azure API Management supports path, query-string, and header versioning, but SY has selected path versioning as the default because it is clearer for external APIs.
4. Google API versioning guidance uses major versions such as `v1` in the URI path and discourages minor/patch-style URL versioning.
5. SY Platform project instructions establish REST-first APIs, Azure-native design, Microsoft Entra ID, strong security, observability, CI/CD, and production-grade implementation as defaults.
6. SY Python implementation standards require explicit API versioning such as `/api/v1/...`, DTOs, correlation/request IDs, input validation, consistent errors, pagination, idempotency for retryable non-idempotent operations, authentication/authorization documentation, and rate-limit/error-code documentation.

Reference links:

- Microsoft Learn — Best practices for RESTful web API design: https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design
- Microsoft Learn — Versions in Azure API Management: https://learn.microsoft.com/en-us/azure/api-management/api-management-versions
- Microsoft Learn — Publish multiple API versions in Azure API Management: https://learn.microsoft.com/en-us/azure/api-management/api-management-get-started-publish-versions
- Google AIP-185 — API Versioning: https://google.aip.dev/185
- Google AIP-131 — Standard methods: Get: https://google.aip.dev/131
- Google AIP-122 — Resource names: https://google.aip.dev/122

---

## 17. Final SY Standard

Use:

```http
/api/v1/{plural-resource-collection}
/api/v1/{plural-resource-collection}/{resourceId}
/api/v1/{parent-collection}/{parentId}/{child-collection}
/api/v1/{parent-collection}/{parentId}/{child-collection}/{childId}
```

For SAP IDM to Entra ID migration integration, use:

```http
POST /api/v1/engagements/{engagementId}/migration-integrations
GET  /api/v1/engagements/{engagementId}/migration-integrations/{integrationId}

POST /api/v1/engagements/{engagementId}/migration-integrations/{integrationId}/success-decisions
GET  /api/v1/engagements/{engagementId}/migration-integrations/{integrationId}/success-decisions
```

Use `/api/v1/operations/{operationId}` only when the operation itself has a separate lifecycle from the main business resource.
