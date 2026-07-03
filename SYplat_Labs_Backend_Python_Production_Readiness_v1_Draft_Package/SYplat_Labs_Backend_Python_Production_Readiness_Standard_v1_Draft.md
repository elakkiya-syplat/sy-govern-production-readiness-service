# SYplat Labs Backend Python Production Readiness Standard v1

**Status:** Draft  
**Effective date:** 2026-07-03  
**Authority:** SYplat Labs backend production-readiness standard for Python repositories  
**Enforcement:** SYplat CI/CD Pipeline Factory  
**Applies to:** Python backend APIs, workers, parsers, migration/backfill tools, shared libraries, generated clients, backend CLIs, and Python CI/CD validation.  
**Excludes:** Frontend/browser applications, non-Python data-platform standards, infrastructure-only repositories without Python code, and runtime/container/ACA posture decisions explicitly marked TBD/open for this version.

---

## 1. Purpose

This standard defines the minimum production-readiness requirements for SYplat Labs Python backend repositories. It is intended to be a standalone source of truth for Python service, worker, parser, shared-library, generated-client, migration/backfill, and backend CLI readiness.

The standard exists to ensure that Python code is secure, testable, observable, deterministic where required, tenant-safe, privacy-safe, compliant-ready, operationally supportable, and enforceable through the SYplat CI/CD Pipeline Factory.

---

## 2. Non-negotiable release rule

A Python repository may not be promoted to production unless all applicable mandatory and conditional controls in this standard are implemented, tested, evidenced, and enforced through the SYplat CI/CD Pipeline Factory.

Repositories may be stricter than this standard. Repositories must not weaken this standard through local configuration, custom unmanaged pipelines, deleted guardrails, missing evidence, bypassed checks, permissive local overrides, or undocumented not-applicable claims.

A control is acceptable only when it is:

1. implemented and evidenced,
2. formally not applicable with reason, owner, reviewer, and evidence, or
3. explicitly marked TBD/open for this standard version.

There are no permanent exceptions. Time-boxed deviations are allowed only where this standard explicitly permits them, with owner, backup reviewer or approved single-operator mode record, expiry, compensating controls, remediation plan, and evidence.

---

## 3. Requirement levels

| Term | Meaning |
|---|---|
| **MUST / REQUIRED** | Mandatory for all applicable repositories and blocking for production release. |
| **MUST NOT / PROHIBITED** | Forbidden unless explicitly marked not applicable with evidence or TBD/open for this version. |
| **SHOULD / RECOMMENDED** | Strong default. Deviations require reason and evidence. |
| **MAY / ALLOWED** | Permitted when all applicable controls are satisfied. |
| **TBD/OPEN** | Intentionally unresolved for this version and tracked separately. |

---

## 4. Workload profiles

Every Python repository MUST declare one or more workload profiles. Multi-profile repositories inherit the strictest applicable controls from every selected profile.

| Workload profile | Applies to |
|---|---|
| `python-fastapi-api` | FastAPI HTTP/API services |
| `python-worker` | Queue consumers, event handlers, scheduled workers, background workers |
| `python-library` | Shared internal Python packages |
| `python-parser-ingestion` | File parsers, source-artifact ingestion, parser services |
| `python-migration-backfill` | Migration tools, backfill tools, restartable data-change tools |
| `python-generated-client` | Generated API/event/provider client packages |
| `python-cli-tool` | Backend CLIs and production-impacting utilities |

Missing workload classification blocks Pipeline Factory onboarding and production release.

---

## 5. Mandatory controls for every Python repository

| Control | Requirement |
|---|---|
| Python runtime | Python 3.13 baseline |
| Project/dependency manager | `uv` is mandatory |
| Lockfile | `uv.lock` committed and used in locked/frozen CI installs |
| Type checking | `mypy --strict` mandatory |
| Linting/static quality | Ruff mandatory |
| Tests | pytest mandatory |
| Test data | Synthetic-only by default |
| SAST | Semgrep + Bandit mandatory |
| SCA | Trivy + OSV-Scanner + pip-audit; Grype where release validation requires it |
| Secrets scanning | Gitleaks + TruffleHog mandatory |
| License scanning | ORT + ScanCode; FOSSology where formal/legal/customer clearing requires it |
| SBOM | Syft + CycloneDX Python; Microsoft SBOM Tool when SPDX/customer/Azure evidence requires it |
| Signing/provenance | Cosign + in-toto/SLSA-style attestations where packaged or deployed |
| Source control | Protected branches, PRs, human review, protected files |
| CI/CD | SYplat CI/CD Pipeline Factory |
| Evidence | Release evidence package and conformance scorecard |
| Data safety | No raw customer data, secrets, protected artifacts, or production logs in tests, logs, telemetry, screenshots, or evidence |
| Guardrails | Central Python guardrail pack |
| Ownership | One accountable owner and one backup reviewer, or approved single-operator mode until a second qualified reviewer exists |
| No permanent exceptions | Not applicable and time-boxed deviations require evidence; TBD/open must be explicit |

---

## 6. Conditional control applicability matrix

| Condition | Additional controls |
|---|---|
| Has HTTP API | FastAPI, Pydantic v2, OpenAPI 3.1.2-compatible implementation contracts, RFC 9457-style Problem Details, APIM alignment, backend request-body limits, DAST, API query safety |
| Has browser-facing API | APIM CORS, security headers, cache-control, cookie/CSRF rules where applicable |
| Has PostgreSQL | SQLAlchemy 2.x, Alembic, psycopg 3, real PostgreSQL tests, schema drift checks, RLS where shared tenant tables exist |
| Has shared tenant tables | PostgreSQL RLS, tenant-session setup, negative cross-tenant tests, policy inventory |
| Has workers/events | JSON Schema Draft 2020-12 events, idempotency, retry/DLQ, outbox/inbox, replay safety, worker shutdown tests |
| Has file parsing/ingestion | Safe file handling, streaming/chunking, path traversal protection, resource limits, malware/content-scanning path, golden-file governance |
| Has exports/downloads | Export authorization, private storage, expiry, field allowlists, safe filenames, redaction, audit, leakage tests |
| Has generated code/artifacts | Pinned generators, input/config/output hashes, CI regeneration drift check, generated-code evidence |
| Has customer/personal/protected data | Classification, redaction, minimization, retention, deletion/offboarding behavior, privacy evidence |
| Has persistent data | Backup/restore, retention, DR, migration/backfill evidence |
| Has auth/tenant-sensitive logic | 100% critical-path coverage, negative authz, tenant isolation, audit events, fail-closed behavior |
| Has external integrations | Adapter boundary, timeouts, retries, maintained/platform-backed circuit breakers, mandatory SSRF controls when outbound endpoints are customer/tenant/source influenced, contract/sandbox tests, safe error mapping |
| Has lifecycle/approval states | Explicit state machine, guarded transitions, optimistic concurrency, audit, invalid transition tests |
| Has API/event consumers | Contract inventory, compatibility tests, consumer-impact evidence |
| Has long-running jobs | Bounded execution, cancellation, checkpoint/resume, safe shutdown, concurrency limits |
| Has config/feature flags | Typed `pydantic-settings`, secure defaults, fail-fast startup, feature-flag governance |
| Has package publishing | Versioning, changelog, compatibility guidance, SBOM, signing/provenance, publishing evidence |

---

## 7. Runtime and dependency baseline

### 7.1 Python runtime

Python 3.13 is the mandatory runtime baseline for new SYplat Labs Python repositories. Python 3.13 is selected as the stability and compatibility baseline for this version, not merely because it is the newest Python release.

Python 3.12 is allowed only as a scoped legacy exception for existing repositories or previously generated implementation packs that have not yet been reconciled. A Python 3.12 exception MUST include owner, reason, affected repository/package, review date, migration plan, and evidence. New repositories MUST NOT start on Python 3.12.

Python 3.14 adoption MUST be reviewed in the quarterly toolchain review cycle and MUST NOT be adopted silently by individual repositories. Production repositories MUST pin and verify the Python version in local commands, CI/CD, and release evidence. Runtime/container/ACA shape decisions are intentionally TBD/open and tracked separately.

### 7.2 uv dependency management

`uv` is mandatory for Python project management, dependency management, environment management, lockfile management, tool execution, builds, and package publishing.

Required posture:

- `pyproject.toml` is authoritative.
- `uv.lock` is committed.
- CI/CD uses locked/frozen uv installs only.
- Lockfile changes are reviewed as security-relevant changes.
- CI/CD MUST pin the approved `uv` version and verify the uv distribution integrity before use. uv upgrades are Python toolchain-change events requiring changelog review, compatibility tests, lockfile regeneration checks, guardrail-pack validation, and release evidence.
- Every approved package source MUST be declared explicitly through named `[[tool.uv.index]]` entries. All SYplat internal packages MUST be pinned to the approved internal index using `[tool.uv.sources] <package> = { index = "<approved-index>" }`. Unpinned resolution of SYplat/internal package names against public indexes is prohibited.
- Unsafe uv index strategies that combine candidates across indexes are prohibited unless explicitly approved with dependency-confusion evidence.
- Dependency update PRs run the same gates as normal code PRs.
- Public registry dependency resolution MUST use a 7-day dependency cooldown through uv `exclude-newer`, unless an approved emergency-security path is documented.
- Private registries MUST either prove package upload-time support compatible with dependency cooldowns or be explicitly configured with per-index cooldown opt-out plus compensating controls and evidence.
- Approved internal Python package registries MUST prove PEP 700 `upload-time` support before SYplat internal packages receive dependency-cooldown protection. Until proven, internal indexes MUST set `exclude-newer = false` and use compensating controls: private-only publishing, authenticated access, explicit package-to-index pinning, package signing/provenance where available, SBOM/SCA scans, lockfile review, release approval, and registry audit evidence.
- Runbooks MUST document that dependency-resolution failures may be caused by cooldown-filtered packages even when the resolver reports no compatible version.

Prohibited:

- Direct production dependency management through Poetry, PDM, Pipenv, ad-hoc `pip install`, `setup.py`, `setup.cfg`, ungoverned requirements files, editable production installs, direct Git dependencies, unapproved pre-release dependencies, or unapproved native-extension dependencies.
- Production dependency resolution from unapproved public/private sources.
- Unpinned resolution of internal package names against public indexes.
- Unpinned or integrity-unverified uv installation in CI/CD.
- Unreviewed lockfile changes.

Recommended baseline configuration:

```toml
[tool.uv]
exclude-newer = "7 days"

[tool.uv.sources]
syplat-domain-models = { index = "syplat-internal" }

[[tool.uv.index]]
name = "syplat-internal"
url = "https://packages.example.invalid/simple"
explicit = true
authenticate = "always"
exclude-newer = false  # until the internal registry proves PEP 700 upload-time support; compensating controls per §7.2

[[tool.uv.index]]
name = "pypi"
url = "https://pypi.org/simple"
default = true
```

uv malware-advisory checking is a candidate/advisory control for this version. It SHOULD be tracked in quarterly toolchain review and may become blocking only after SYplat validates maturity, registry behavior, false-positive handling, and Pipeline Factory integration.

### 7.3 Dependency lifecycle

Every Python repository MUST have an automated dependency-update process for production and development dependencies. Updates MUST be grouped by risk: security patches, Python runtime/toolchain, framework/runtime libraries, Azure SDKs, database stack, HTTP clients, security/crypto/auth libraries, test/dev tools, scanners, and internal packages.

Critical and High security findings block new production release unless fixed, removed, disabled, isolated, rolled back, forward-fixed, blocked from release, or covered by an approved time-boxed vulnerability deviation. Permanent vulnerability exceptions are prohibited. A time-boxed vulnerability deviation is allowed only when no fix is available or immediate remediation would create greater operational or security risk, and it MUST include owner, backup reviewer or approved single-operator mode record, severity, exploitability, exposure path, compensating controls, expiry, customer/contract impact, remediation plan, and evidence. Known malicious packages, exposed secrets, active exploitation in reachable paths, and intentionally introduced vulnerable dependencies are not eligible for deviation.

Abandoned, deprecated, archived, unmaintained, unknown-license, direct-Git, path/editable, unapproved pre-release, vulnerable, or unapproved native-extension production dependencies are prohibited unless replaced or formally internalized with ownership, scanning, SBOM, signing/provenance, and evidence.

Python runtime and major toolchain versions MUST be reviewed at least quarterly. The quarterly review MUST explicitly track Python 3.14 adoption readiness, mypy major-version posture, Pyrefly, Astral ty, Pydantic major-version migration risk, uv version posture, uv dependency-cooldown/malware-check behavior, uv index-pinning posture, and private registry compatibility with dependency cooldowns.

---

## 8. Framework and workload architecture

### 8.1 FastAPI default

FastAPI is the default framework for Python HTTP APIs.

Non-HTTP workers, queue consumers, parsers, migration tools, backend CLIs, and shared libraries SHOULD remain framework-free unless an HTTP API surface is required.

### 8.2 Repository structure

Python repositories MUST use a standard `src/` layout and approved SYplat repository/template structure.

FastAPI services SHOULD follow:

```text
api/router
→ application/use_case
→ domain
→ ports/repository interfaces
→ infrastructure adapters
```

Domain logic MUST remain framework-free and MUST NOT import FastAPI, Starlette, SQLAlchemy, Azure SDKs, HTTP clients, generated clients, broker SDKs, storage SDKs, Pydantic API schema modules, repository implementations, or infrastructure modules.

### 8.3 Model boundaries

Python services MUST keep separate models for:

- API request DTOs,
- API response DTOs,
- application commands and queries,
- domain entities and value objects,
- SQLAlchemy persistence models,
- repository projections,
- event/message payloads,
- generated client models,
- external provider DTOs,
- export/support views,
- configuration models.

Pydantic API schemas are boundary DTOs and MUST NOT become domain models by default. SQLAlchemy models are persistence models and MUST never be returned directly from APIs, events, exports, support bundles, or evidence packages.

Mapping between layers MUST be explicit, reviewed, tested, and classification-aware. Generic object dumping, ORM serialization, `__dict__`, generic `to_json()`, generic `model_dump()` without an approved view policy, and implicit conversion across trust boundaries are prohibited.

### 8.4 Golden-path templates

SYplat Labs MUST maintain approved Python golden-path templates for:

- FastAPI API services,
- workers/queue consumers,
- shared libraries,
- parser/ingestion services,
- migration/backfill tools,
- generated client packages.

New Python repositories MUST be created from approved workload templates unless explicitly approved with evidence. Templates MUST include baseline tooling, reference implementations, tests, evidence manifests, local commands, docs, workload-profile declarations, guardrail references, and Pipeline Factory integration.

---

## 9. Typing, linting, formatting, and static quality

### 9.1 mypy strict

`mypy --strict` is mandatory for production code, generated code where practical, tests, workers, APIs, parsers, CLIs, migration tools, and shared libraries.

The approved mypy major version MUST be pinned through `uv.lock` and the golden-path template. Moving between mypy major versions is a toolchain-change event requiring compatibility evidence. Pydantic models MUST use the Pydantic mypy plugin where applicable. SQLAlchemy 2.x code MUST use native SQLAlchemy 2 typing patterns such as `Mapped[]` and `mapped_column`; repositories MUST NOT rely on deprecated SQLAlchemy mypy plugin/stub posture as the strategic typing model. Pyrefly and Astral ty are quarterly-review watch items only and are not replacements for mypy in this version.

Every production function MUST declare parameter and return types. Broad `Any`, untyped functions, untyped decorators, broad ignores, file-level ignores, and globally ignored third-party type gaps are prohibited unless explicitly approved with evidence.

Static typing does not replace runtime validation.

### 9.2 Ruff

Ruff is mandatory for linting, import sorting, modernization, formatting configuration, banned imports/APIs, and lightweight code quality.

`ruff check` is blocking in PR and release gates. `ruff format` is configured; CI/CD verifies code but does not auto-modify files.

Ruff security-flavored rules supplement but do not replace Semgrep and Bandit.

---

## 10. Testing and quality gates

### 10.1 Required test stack

pytest is mandatory. Coverage MUST be branch-aware. Hypothesis is mandatory for critical invariants. Schemathesis is mandatory for FastAPI/OpenAPI services. mutmut is mandatory for critical modules only. mutmut MUST run on Linux CI runners or a fork-capable Linux/WSL environment; native Windows local execution is not required and native Windows mutmut failures MUST NOT be treated as production gate failures when Linux CI evidence passes. Pact Python or equivalent is required only where a real independently deployable consumer/provider relationship exists.

DB-backed services MUST test against real PostgreSQL, not SQLite, for production database evidence.

Unit tests MUST NOT call real networks, Azure services, Key Vault, Service Bus, Blob/ADLS, external APIs, or production resources.

### 10.2 Coverage thresholds

| Area | Line | Branch |
|---|---:|---:|
| Normal service | 90% | 85% |
| Shared library | 95% | 90% |
| Auth/authz/session | 100% | 100% |
| Tenant isolation | 100% | 100% |
| Data protection wrappers | 100% | 100% |
| Webhook/idempotency | 100% | 100% |
| Workflow/state-machine/migration logic | 95% minimum; 100% for critical scenarios | 95% minimum; 100% for critical scenarios |

Failed scanner/test output MUST be published.

### 10.3 Test data

All test data, fixtures, golden files, DAST payloads, parser samples, screenshots, evidence samples, local development datasets, generated examples, seed test data, and non-production datasets MUST be synthetic by default.

Real customer data, production logs, protected artifacts, real tokens, real tenant/customer identifiers, real source-system exports, raw evidence packages, production screenshots, real secrets, private keys, connection strings, and support/debug exports are prohibited in test fixtures and non-production datasets.

Every repository MUST maintain a test-data manifest listing fixture purpose, classification, source, generation method, owner, hash, schema version, generator version/seed where applicable, and allowed environments.

Real customer-data use in testing, including anonymized production copies, is prohibited for this version.

---

## 11. Security scanning and policy-as-code guardrails

### 11.1 Security scanning

Mandatory scanning:

- SAST: Semgrep + Bandit.
- SCA: Trivy + OSV-Scanner + pip-audit; Grype for release-time validation where required.
- SBOM: Syft + CycloneDX Python; Microsoft SBOM Tool where SPDX/customer/Azure evidence requires it.
- Secrets: Gitleaks + TruffleHog.
- License: ORT + ScanCode; FOSSology for formal legal/customer/high-risk clearing.
- Signing/provenance: Cosign + in-toto/SLSA-style attestations.

Critical and High findings block release unless fixed, upgraded, removed, disabled, isolated, rolled back, forward-fixed, blocked from release, or covered by an approved time-boxed vulnerability deviation. Permanent vulnerability exceptions are prohibited. A deviation MUST include owner, backup reviewer or approved single-operator mode record, reason, severity, exploitability, exposure path, compensating controls, expiry, customer/contract impact, remediation plan, and evidence. Known malicious packages, exposed secrets, active exploitation in reachable paths, and intentionally introduced vulnerable dependencies are not eligible for deviation.

### 11.2 Central Python guardrail rule pack

SYplat Labs MUST maintain a centralized Python guardrail rule pack covering:

- Semgrep rules,
- Ruff banned imports/APIs,
- Bandit config,
- mypy strict config,
- pytest markers,
- workload-profile validation,
- control-applicability validation,
- evidence-manifest checks.

Every Python repository MUST consume the approved guardrail pack through the SYplat CI/CD Pipeline Factory. Local overrides are prohibited unless explicitly approved with owner, reason, expiry, evidence, and replacement plan.

Rules MUST run both locally in fast-feedback mode and in CI/CD blocking mode. False positives SHOULD be fixed in the central rule/config rather than bypassed per repo. The guardrail pack MUST detect common deprecated Pydantic v1/v2 compatibility APIs and block use of Pydantic APIs deprecated in v2.x unless explicitly approved with migration evidence.

Guardrail-pack releases are internal supply-chain artifacts with digest, signing/provenance where packaged, tests, changelog, and release evidence.

---

## 12. API contracts, validation, safe errors, and versioning

### 12.1 Runtime validation and contracts

FastAPI services MUST use Pydantic v2 for runtime validation and serialization. `pydantic-settings` MUST be used for runtime configuration validation. Production code MUST NOT use Pydantic APIs deprecated in v2.x unless explicitly approved with migration evidence.

HTTP APIs MUST export committed OpenAPI 3.1.2-compatible implementation contracts for FastAPI/Schemathesis enforcement unless the approved Python toolchain supports a later platform contract version. Event/message payloads MUST use committed JSON Schema Draft 2020-12 contracts. Request bodies, query params, path params, security-relevant headers, responses, command DTOs, worker messages, events, webhooks, parser/file metadata, and config objects MUST be runtime validated.

If a platform-level OpenAPI 3.2.0 contract applies to a Python-served endpoint, the platform contract is authoritative for semantic design, but the Python service MUST either avoid 3.2-only features or provide an approved OpenAPI 3.1.2-compatible rendering for FastAPI/Schemathesis testing until the Python toolchain supports 3.2.0 natively.

API request/response models, domain objects, persistence models, event payloads, and configuration models MUST remain separate.

### 12.2 Safe error model

Python services MUST define a small, stable internal exception taxonomy covering validation, authentication, authorization, tenant context, not found, conflict, precondition failure, rate limit, timeout, dependency failure, invariant violation, data-protection failure, schema-contract failure, idempotency conflict, retryable processing failure, non-retryable processing failure, and internal service error.

HTTP APIs MUST map errors to RFC 9457 Problem Details-style responses with stable SYplat error codes, safe messages, status, type, instance where appropriate, correlation ID, and trace ID.

API responses, worker findings, support bundles, exports, evidence, and audit events MUST NOT expose raw exception text, stack traces, SQL details, raw dependency errors, tenant data, customer data, secrets, tokens, protected artifacts, or internal file paths.

Security-sensitive failures MUST fail closed.

### 12.3 API lifecycle/versioning

Public/customer-visible APIs MUST use explicit versioning, preferably `/api/v1`. Internal APIs are versioned when consumed by another service, UI, worker, customer deployment component, partner integration, or generated client.

Breaking changes require a versioned replacement, migration guidance, consumer-impact analysis, deprecation plan, and release evidence. OpenAPI and JSON Schema contracts MUST be compared against the previous released version in CI/CD.

### 12.4 Contract compatibility

Services that expose or consume APIs/events MUST maintain a contract inventory listing OpenAPI versions, JSON Schema versions, generated clients, event/message types, consumed third-party/provider contracts, and known consumers.

Contract changes MUST be classified as additive, backward-compatible, behavior-changing, breaking, deprecated, or removal. Generated clients MUST be regenerated and tested when their source contract changes. Event/message changes require producer/consumer compatibility tests where applicable.

Unclassified contract changes, undetected breaking changes, stale generated clients, missing consumer-impact evidence, or untested schema evolution block release.

---

## 13. API protection, APIM, query safety, and browser-facing rules

### 13.1 APIM edge enforcement

Azure API Management is the primary edge enforcement point for browser-facing HTTP policy, including CORS, JWT/Entra token validation where configured, security headers, cache-control headers, request limits, rate limits, quotas, gateway timeout, and route exposure controls.

FastAPI backends remain aligned safety nets and MUST never be more permissive than APIM. APIM does not replace backend authorization, tenant isolation, runtime validation, safe errors, idempotency, response field allowlists, or business limits.

Every FastAPI service MUST enforce an explicit maximum request-body size in the backend ASGI layer or equivalent runtime control, aligned to or stricter than APIM. Backend request-body limits MUST be tested for JSON, multipart, file upload, and streaming endpoints where applicable. The backend MUST fail safely with a stable error code and MUST NOT read unbounded request bodies into memory.

### 13.2 CORS, cookies, CSRF, redirects, headers

Python APIs are token-based by default. Backend browser sessions/cookies are avoided unless explicitly required and governed.

If cookies are used, auth/session cookies MUST use `HttpOnly`, `Secure`, explicit `SameSite`, short lifetime, narrow path/domain scope, no sensitive data in the cookie value, and rotation/revocation behavior.

Cookie/session-authenticated browser state-changing endpoints MUST implement CSRF protection. Authenticated APIs MUST prohibit wildcard CORS. FastAPI CORS must be disabled behind APIM unless explicitly needed, or equal/stricter than APIM.

Open redirects, user-controlled redirect targets, unsafe callback URLs, and reflected URL parameters are prohibited unless scheme, host, port, path, and environment are allowlisted and validated.

Sensitive authenticated responses MUST use safe `Cache-Control`, such as `no-store`, unless explicitly classified cache-safe.

### 13.3 API query safety

List, search, and bulk-read APIs MUST use a bounded, allowlisted, tenant-first query model.

Every list/search endpoint MUST have explicit pagination, maximum page size, stable deterministic sorting with tie-breaker, and cursor behavior for customer-facing or large datasets.

Filter and sort fields MUST be allowlisted per endpoint and mapped to approved SQLAlchemy expressions. Raw SQL fragments, arbitrary field names, user-controlled column names, unrestricted full-text syntax, and dynamic ORM attribute lookup from user input are prohibited.

Tenant scope MUST come from trusted context and be applied before filtering, sorting, searching, or pagination. Tenant-scoped reads MUST NOT accept tenant scope from request body, query string, route parameter, upload metadata, or client-controlled headers.

Responses MUST use explicit Pydantic response views and field allowlists. Returning ORM/domain/generated objects directly is prohibited.

Bulk-read endpoints require separate permission, purpose, tenant/object scope validation, field allowlist, classification, record/file limits, audit event, rate/quota controls, and export governance where a downloadable file is produced.

---

## 14. Authentication, authorization, tenant isolation, and identity

Python FastAPI services use Microsoft Entra ID / OIDC access tokens as the default auth model. APIM validates JWTs at the edge where configured. Backend services may trust APIM identity context only under a documented zero-bypass APIM-to-backend network model with header-spoofing protection; otherwise the backend validates issuer, audience, expiry, signature, scopes, and roles.

Tenant identity MUST come only from verified token claims, trusted APIM context, managed/workload identity context, or server-side tenant mapping. It MUST NOT come from request body, query, route, client headers, upload metadata, frontend state, source payloads, or user-controlled data.

Authorization MUST be enforced in the application/use-case layer through internal policy/permission checks per use case.

Service-to-service access uses managed identity, workload identity, or Entra-issued tokens where possible. Static client secrets are prohibited for normal service-to-service access.

Privileged/admin/approval/tenant/export/delete/migration/workflow/security-sensitive actions MUST emit governed audit events.

Negative authorization tests are mandatory for every privileged action and tenant-scoped data access path.

---

## 15. Database, persistence, migrations, RLS, and transactions

### 15.1 Database baseline

PostgreSQL + SQLAlchemy 2.x + Alembic + psycopg 3 is the default for DB-backed services. Production runtime MUST use `psycopg[c]` or another approved native/libpq-backed psycopg build; `psycopg[binary]` is not allowed for normal production runtime unless explicitly approved.

Sync and async SQLAlchemy are both allowed. Sync is the default unless async I/O materially benefits the service.

Raw SQL is allowed only in repository/adapter layers, parameterized, reviewed, tested against real PostgreSQL, and unable to bypass tenant/auth/audit/transaction controls.

### 15.2 Database schema governance

PostgreSQL-backed services MUST treat database schema as a governed runtime contract covering tables, columns, types, indexes, constraints, RLS policies, grants, roles, extensions, views, functions, triggers, seed/reference data, Alembic revision history, and runtime schema expectations.

Alembic migrations are the only approved normal schema-change path. Manual production DB changes are prohibited except governed break-glass incident handling with audit, reconciliation, drift checks, and evidence.

CI/CD MUST detect drift between SQLAlchemy model metadata, Alembic migration head, committed/generated DDL, and the real PostgreSQL test schema. Every migration MUST be tested against real PostgreSQL.

RLS policy changes require tenant-isolation tests, negative cross-tenant CRUD tests, policy inventory diffs, and release evidence. Destructive migrations require approval, backup/restore proof, dry-run evidence, affected-row/tenant-impact estimates, post-migration validation queries, and rollback or forward-fix planning.

### 15.3 Transactions and concurrency

Python services MUST use explicit transaction boundaries owned by the application/use-case layer. Repository methods MUST NOT commit or roll back transactions themselves except explicitly classified infrastructure utilities with evidence.

Multi-step business operations MUST use a unit-of-work or equivalent transaction orchestration so DB changes, idempotency records, audit events, and outbox records commit atomically where applicable.

State-changing APIs for concurrently editable resources MUST use optimistic concurrency through version columns, ETags/If-Match, or equivalent state preconditions.

Business invariants that must remain true under concurrency MUST be enforced by PostgreSQL constraints, not only application checks.

Services MUST avoid long-running DB transactions and MUST never hold DB transactions open across external HTTP calls, Azure SDK calls, provider calls, broker publishes, user input, large file parsing, or long-running jobs.

### 15.4 Lifecycle/state machines

Production lifecycle and state-machine behavior MUST be explicitly modeled as allowed states, transitions, actor types, required permissions, guards, preconditions, side effects, audit events, terminal states, and lifecycle version where persisted state, API behavior, event behavior, or customer-visible workflow depends on it.

State transitions MUST be implemented in the application/use-case layer. Invalid transitions fail closed. Approvals, readiness gates, warnings, blockers, open questions, approved-to-proceed decisions, sealing, superseding, archiving, and terminal states are governed transitions with evidence.

---

## 16. Workers, events, idempotency, outbox/inbox, and async processing

Workers, queue consumers, event handlers, scheduled jobs, and async processing services follow the same readiness standard as APIs: Python 3.13, uv lock, mypy strict, Ruff, pytest, security scanning, SBOM, signing/provenance where applicable, observability, runbooks, and Pipeline Factory gates.

Workers are framework-free by default unless they expose HTTP APIs/operational endpoints.

Message payloads use committed JSON Schema Draft 2020-12 contracts with schema versioning and runtime validation before processing.

Retryable commands, webhooks, handlers, and side-effecting jobs require idempotency keys or deterministic idempotency records. Workers coordinating DB changes with outbound messages or external side effects MUST use inbox/outbox, idempotency, or equivalent durable-processing patterns.

Workers settle/ack/commit/delete/mark success only after durable success: DB commits, idempotency records, outbox writes, audit events, and side-effect records must be durably persisted where applicable.

Workers MUST prove bounded retry, backoff+jitter, DLQ/parking, poison isolation, replay safety, duplicate safety, safe shutdown, and backpressure.

FastAPI BackgroundTasks MUST NOT be used for critical durable work.

---

## 17. Async/concurrency safety and bounded execution

Python async and concurrent code MUST be lifecycle-managed, bounded, observable, cancellation-safe, and cleaned up deterministically.

FastAPI services MUST use lifespan-based startup/shutdown management for app-level resources. Workers, parsers, and long-running jobs MUST define startup, processing, drain, shutdown, and cleanup behavior.

Unbounded background tasks, orphaned `asyncio.create_task()` calls, unmanaged fire-and-forget work, and unbounded `asyncio.gather()` patterns are prohibited unless wrapped in an approved supervisor with strong task references, logging, timeout, cancellation, failure handling, and evidence.

Blocking I/O, synchronous HTTP/Azure SDK calls, synchronous DB sessions, CPU-heavy parsing, large file reads, subprocess waits, and long-running work are prohibited inside async event-loop paths unless isolated through bounded worker/thread/process execution, streaming design, or separate job.

Async resources such as HTTP clients, DB engines/sessions, Azure SDK clients, broker clients, file handles, streams, parser resources, task pools, and telemetry exporters MUST be closed deterministically.

Every worker, job, parser, and long-running operation MUST have bounded execution controls: timeout, input size, decompressed size where applicable, record count, batch size, concurrency limit, retry limit, memory expectation, checkpoint/resume where needed, and safe shutdown behavior.

Unbounded concurrency, unmanaged async/background execution, leaked resources, unsafe sync/async mixing, or missing bounded-execution evidence blocks release.

---

## 18. Observability, logging, audit, telemetry, alerting, and SLOs

Python services MUST use OpenTelemetry for traces, metrics, and log correlation. FastAPI services use OpenTelemetry FastAPI instrumentation.

Production logs are structured JSON. `structlog` is the default structured logging library integrated with stdlib logging and OTel context.

Logs MUST include trace, span, correlation, service, environment, release, operation, result, duration, safe tenant/actor/resource refs where applicable. Raw tenant identifiers should not be logged; use stable hashed/pseudonymised `tenant_ref`.

Raw customer data, secrets, tokens, protected artifacts, full request/response bodies, raw dependency errors, screenshots, test evidence, and audit evidence are prohibited in logs and telemetry.

Security-sensitive operations emit governed audit events separate from normal logs. Audit events are append-only, schema-versioned, retention-governed, and tamper-resistant by design.

Production services MUST define minimum operational telemetry before production. APIs expose RED metrics. Workers expose queue/job metrics. Customer-facing and production-critical services define SLIs/SLOs before production.

Alerts MUST be actionable, owned, severity-classified, deduplicated, linked to runbooks and dashboards, and periodically reviewed.

Dashboards are required before production for APIs/workers and must show health, traffic, latency, errors, saturation, dependency status, security/audit events, release/version context, and SLO/error-budget status.

---

## 19. Resilience, performance, load, and post-deployment verification

Services MUST implement explicit resilience controls for APIs, workers, queue consumers, parsers, CLIs, and production utilities.

Timeouts are required for inbound request handling, outbound HTTP calls, DB calls, Azure SDK calls, worker/message processing, webhook handling, parser/file processing, shutdown drain, and telemetry flushing.

App-owned retries use Tenacity by default; Azure SDK transport calls may use Azure SDK retry policies. Retries must be bounded, backoff+jittered, idempotency-safe, and only applied to safe retryable operations.

Circuit-breaker behavior is required for external dependencies where failure isolation is needed. `pybreaker` is the approved candidate for synchronous circuit-breaker paths, subject to normal dependency-health gates. `purgatory` is the named async circuit-breaker candidate, subject to dependency-health review at adoption time. Dapr resiliency policies remain the strategic platform-level successor for services that adopt Dapr, and are tracked under the existing Dapr/runtime TBD item.

Unmaintained async circuit-breaker libraries, including `aiobreaker`, are prohibited. If no approved async circuit-breaker dependency or platform-level circuit breaker is adopted, async paths MUST still implement the resilience floor: explicit timeouts, bounded retries, concurrency limits, bulkheads, safe fallback behavior, failure telemetry, and tests.

Production APIs/workers deployed to Azure Container Apps or other runtime platforms MUST still be performance tested. ACA autoscaling does not replace load testing.

k6 OSS is the default load/performance tool. Locust is an approved Python-native alternative for complex Python-coded user flows. pytest-benchmark is only for critical algorithms/parsers/microbenchmark-sensitive code.

Every production Python deployment MUST complete post-deployment verification before the release is marked successful. Checks include health/readiness endpoints, running version/digest verification, config/schema compatibility, DB migration head verification where applicable, dependency reachability, and workload-specific checks.

Customer-facing APIs require synthetic smoke tests using synthetic identities/data. Workers require queue connectivity, no unexpected DLQ growth, message-processing readiness, idempotency store availability, and safe shutdown/drain checks. Parser deployments require synthetic parser sample execution, limits, scratch cleanup, and schema compatibility.

Deployment verification MUST compare the running artifact digest/version against the approved release manifest. Artifact mismatch blocks release success.

---

## 20. Privacy, data classification, redaction, exports, and data egress

### 20.1 Privacy and classification

Customer-data services MUST implement privacy by design. Persisted fields, API contracts, event payloads, audit events, logs, metrics labels, traces, test fixtures, load-test data, generated evidence, exports, and support/debug outputs MUST be data-classified.

Taxonomy:

- public,
- internal,
- confidential,
- customer data,
- personal data,
- secret/credential,
- protected/tokenised artifact,
- audit/security evidence,
- derived metadata,
- safe reference.

Safe references such as `tenant_ref`, `actor_ref`, `customer_ref`, `artifact_ref`, correlation IDs, and content hashes are preferred over raw identifiers in logs, telemetry, audit events, validation findings, and evidence.

### 20.2 Redaction

Schemas/models MUST mark sensitive fields using Pydantic metadata, JSON Schema annotations, or field-level classification files. Redaction/masking MUST be centralized through approved utilities. Ad-hoc string replacement is prohibited.

Tests MUST prove redaction for logs, errors, audit events, validation findings, API responses, metrics, traces, support/debug exports, and evidence output.

### 20.3 Exports/downloads/support bundles

Every customer export, download, support bundle, debug package, diagnostic bundle, report, evidence bundle, and generated file is a governed data-egress path.

Customer-facing exports require explicit authorization, tenant validation, object/property/field-level authorization where applicable, purpose, scope validation, audit event, expiry/retention, and safe reference-based filenames.

Support/debug bundles are redacted by default and MUST NOT include raw customer data, personal data, protected artifacts, secrets, tokens, private keys, certificates, connection strings, webhook secrets, raw production logs, raw database dumps, raw source-system exports, full request/response bodies, or production screenshots.

Large exports run as asynchronous jobs with persisted state, idempotency/deduplication, progress tracking, cancellation, retry/resume where appropriate, bounded resource use, expiry, and cleanup.

Export files are stored only in approved private storage with anonymous access disabled, encryption posture documented, tenant/job-scoped paths, expiry/lifecycle cleanup, and no public anonymous links.

---

## 21. File ingestion, parsers, generated artifacts, and deterministic outputs

### 21.1 File parsing/source-artifact ingestion

Every uploaded, exported, generated, customer-provided, source-system, archive, parser-input, or evidence file is untrusted until validated/classified.

File ingestion MUST use allowlisted file types, content/MIME validation where applicable, generated storage names, size limits, decompressed-size limits, record-count limits, nesting-depth limits, timeout/resource budgets, authorization, and audit events.

Archive extraction is prohibited unless an approved safe extraction wrapper prevents Zip Slip/path traversal, absolute paths, symlinks, hardlinks, special files, overwrites, decompression bombs, excessive file counts, and oversized extracted content.

XML parsing must use hardened parsers/settings with DTDs, external entities, entity expansion, network access, and local-file access disabled by default.

Parser outputs MUST be schema-versioned/deterministic and linked to raw input content hash, parser version, parser config, schema version, normalization version, and generated output hash.

### 21.2 Generated code and artifacts

Generated Python code and generated artifacts are allowed only from committed, versioned inputs such as OpenAPI, JSON Schema, event schemas, DB schema metadata, metamodel contracts, TargetCapabilityProfile contracts, approved templates, or approved generator configs.

Every generator MUST have pinned version, committed config, generator config hash, input contract hash, template hash where applicable, output hash, deterministic hash exclusions, and release evidence.

Manually editing regenerated files is prohibited unless explicitly classified as a one-time starting template.

Generated clients MUST be versioned and published only from committed source contracts. Generation from live endpoints, staging/production URLs, ad-hoc downloaded schemas, or unreviewed local snapshots is prohibited.

### 21.3 Deterministic identifiers, timestamps, hashes, and artifacts

Externally visible IDs MUST use opaque stable identifiers or safe references. Raw database primary keys MUST never be exposed as public identifiers.

Persisted records, APIs, events, audit events, evidence, logs, and traces MUST use timezone-aware UTC timestamps. Naive datetimes are prohibited in production except strict parsing boundaries where they are immediately validated and converted.

Content hashes use lowercase SHA-256 hex by default, with explicit algorithm fields where hashes are stored or exchanged.

Deterministic artifacts MUST use stable serialization, key ordering, datetime/decimal formatting, and explicit exclusion of non-deterministic fields from payload hashes. RFC 8785/JCS is required where cross-language deterministic hashing/signing is needed.

Audit/event/message records include correlation ID and causation ID where applicable, plus W3C/OpenTelemetry trace context when available.

---

## 22. Caches, temp files, local filesystem, and data hygiene

Caches, temporary files, local working directories, parser scratch space, downloaded blobs, extracted archives, generated intermediate files, and local evidence-staging areas are governed storage whenever they may contain customer data, personal data, protected/tokenised artifacts, secrets, operational evidence, or security-relevant metadata.

Production local disk use MUST be minimized and limited to approved ephemeral scratch space. Local disk MUST never be the source of truth for durable state, audit records, idempotency records, generated artifacts, customer data, or release evidence.

Cache/temp entries containing customer/protected/sensitive data require classification, owner, purpose, TTL/retention, max-size/max-entry, tenant/job scope, cleanup behavior, and redaction-safe evidence.

Secrets, tokens, private keys, certificates, raw production logs, protected artifacts, and raw customer/source-system exports are prohibited from application caches and local temp storage unless explicitly required and protected by approved platform controls with tests/evidence.

Parser/extraction scratch directories MUST be generated safely, isolated per job/tenant where applicable, path-traversal protected, symlink/hardlink/special-file protected where archives are extracted, bounded by file count, total size, decompressed size, nesting depth, and deleted after success/failure/timeout/cancellation.

Persistent caches are prohibited unless they have explicit owner, purpose, TTL/retention, invalidation rules, tenant isolation, encryption posture, access control, privacy review where applicable, and release evidence.

---

## 23. Secrets, configuration, cryptography, TLS, and key use

### 23.1 Secrets and configuration

Deployable services, workers, CLIs, migration tools, and production utilities use `pydantic-settings` for centralized typed runtime config. Shared libraries MUST NOT read environment directly; they receive typed config from callers.

Production secrets are loaded only from approved secret/key systems such as Azure Key Vault using managed identity or equivalent workload identity. Secret values MUST NOT be stored in `.env`, YAML, JSON, source, plain environment vars, Azure DevOps plain variables, build artifacts, logs, CI outputs, screenshots, or evidence bundles.

`.env` is allowed for local dev only, never committed, never CI/CD/production, and never real customer/prod secrets.

Services MUST fail fast at startup on missing/invalid config, secret references, identity settings, DB settings, issuer/audience, schema versions, security limits, dependency endpoints, or unsafe production defaults.

### 23.2 Runtime config and feature flags

Deployable services MUST define a typed runtime configuration schema using `pydantic-settings`, including required fields, optional fields, defaults, validation rules, safe descriptions, secret-reference fields, environment scope, runtime limits, feature flags, and schema version where applicable.

Insecure production defaults are prohibited: debug/reload mode, wildcard CORS for authenticated APIs, disabled auth/authz/tenant isolation/RLS/TLS/redaction/audit/validation/signature/webhook validation/tokenisation/encryption, unlimited page/export/parser/cache sizes, unlimited retries, or unlimited concurrency.

Feature flags are allowed only for rollout and operational safety. They MUST NOT bypass authentication, authorization, tenant isolation, RLS, audit, validation, redaction, encryption/tokenisation, security checks, compliance gates, or data-protection controls.

Every feature flag requires owner, purpose, default value, allowed environments, production allowance, expiry/review date, rollback behavior, audit/security impact notes, and test coverage.

### 23.3 Cryptography and TLS

Python application code MUST NOT implement custom cryptographic algorithms, encryption formats, signature schemes, certificate validation, token-signing schemes, or password hashing.

Services MUST use Azure Key Vault, managed identity/workload identity, and approved cryptographic libraries rather than storing or handling raw keys directly.

SHA-256 content hashes are allowed for deterministic content identity and integrity checks. HMAC or digital signatures are required when authenticity, origin proof, or tamper-resistance is required.

Secrets, API keys, tokens, passwords, private keys, certificates, encryption keys, tokenisation keys, webhook secrets, signing material, and re-identification material MUST never be logged, committed, stored in plain config, placed in fixtures, exposed through environment dumps, or included in release evidence.

TLS certificate and hostname validation MUST always remain enabled for outbound HTTP, Azure SDK, provider, webhook, and service-to-service calls. `verify=False`, unverified SSL contexts, and ignored certificate errors are prohibited.

Weak/deprecated algorithms and unsafe modes such as MD5 for security use, SHA-1 for security use, DES/3DES, RC4, ECB mode, hard-coded IVs/nonces, and insecure pseudo-random generation are prohibited.

Cryptographic randomness uses Python `secrets` or approved CSPRNG-backed libraries, never Python `random`.

Artifact signing and build provenance use approved CI/CD tooling such as Cosign and in-toto/SLSA-style attestations, not custom Python signing code.

---

## 24. External integrations and provider boundaries

External integrations MUST be isolated behind ports/adapters. Domain logic MUST NOT import Azure SDKs, HTTP clients, DBs, brokers, or third-party SDKs.

Official Azure SDKs are used for Azure resources where available/suitable, authenticated via managed identity, workload identity, or Entra-issued credentials where possible.

Non-Azure outbound HTTP calls use approved client wrappers, preferably httpx, with mandatory timeouts, connection limits, bounded retry, circuit breaker, response validation, redacted logging, trace propagation, and safe error mapping.

SSRF protection is mandatory for any Python service where outbound URLs, hostnames, callback URLs, webhook targets, provider endpoints, storage URLs, metadata URLs, or network destinations are customer-, tenant-, source-, file-, or user-influenced. Required controls include scheme/host/port allowlists, safe URL parsing, redirect control, DNS-rebinding-safe resolution where applicable, private/link-local/loopback/multicast/broadcast range blocking, cloud metadata endpoint blocking, response sanitization, egress logging, and negative SSRF tests.

Every external dependency has typed client interface, typed config, timeout budget, retry/circuit policy, observability labels, and failure-mode tests.

Customer/environment-specific endpoints come from typed config only, never hard-coded.

Integration failures map to stable safe internal error codes and must not expose raw Azure/provider/HTTP errors or sensitive payloads.

SDK/client upgrades are dependency-risk changes requiring SCA, SBOM regeneration, contract/integration tests, and release evidence.

---

## 25. Backup, restore, retention, DR, and data durability

Python services owning persistent data or customer-impacting state MUST define RPO/RTO before production.

Backup/restore readiness is mandatory for PostgreSQL data, audit data, outbox/inbox state, idempotency records, job state, generated artifacts, evidence packages, customer-impacting metadata, and related durable records.

Restore testing is required before first production release, after material persistence/migration changes, and periodically on a risk basis. Evidence is retained.

Services MUST define retention/deletion behavior for customer data, audit events, security events, operational logs, generated artifacts, evidence packages, idempotency records, job state, outbox/inbox records, DLQ/parking, backups, exports, temp files, caches, and indexes.

Destructive operations use soft-delete, tombstone, versioned state, or recoverability by default unless legal/privacy/contractual/retention-expiry requires hard deletion.

Migrations/backfills are restartable, idempotent, observable, tenant-safe, checkpointed where needed, and linked to backup/restore evidence.

---

## 26. CI/CD Pipeline Factory, release, source control, and provenance

### 26.1 Pipeline Factory enforcement

Python repositories MUST use the SYplat CI/CD Pipeline Factory. Workload profiles include:

- `python-fastapi-api.yml`,
- `python-worker.yml`,
- `python-library.yml`,
- `python-container-app.yml` as deployment/runtime extension profile where applicable.

API/worker/library profiles may share a secure backend base template while preserving workload-specific evidence.

PR gates block on uv locked install, Python 3.13, mypy strict, Ruff, pytest/coverage, property/mutation/integration/API/worker tests where applicable, Semgrep, Bandit, Gitleaks, TruffleHog, Trivy, OSV-Scanner, pip-audit, ORT/ScanCode, SBOM dry run, advisory AI review evidence where applicable, and API/DAST checks where applicable.

Release gates produce complete test, scan, SBOM, signing, provenance, performance, SLO, observability, resilience, privacy, migration, deployment, and evidence-package artifacts.

### 26.2 Source control

Production Python repositories MUST use protected main/release branches with no direct pushes. Every production-impacting change to code, tests, dependencies, lockfiles, contracts, schemas, migrations, generated code, CI/CD config, guardrails, evidence-generation logic, docs affecting operations/security/contracts/compliance, or runtime config MUST go through PR, required Pipeline Factory checks, and human review.

Security-sensitive areas require stricter review. Every repo MUST define CODEOWNERS-style/equivalent path-based ownership using one accountable owner and one backup reviewer where two human reviewers are available.

Single-operator mode is allowed only while SYplat Labs has fewer than two available qualified human reviewers. In single-operator mode, the accountable owner may approve their own PR only when all Pipeline Factory gates pass, advisory AI review evidence is attached, protected-file changes are explicitly listed, and release evidence records single-operator mode.

For normal production releases in single-operator mode, the minimum cooling-off interval between final commit and production-release self-approval is 24 hours. For high-risk changes touching authentication, authorization, tenant isolation, RLS, cryptography, secrets, export/download paths, CI/CD, pipeline configuration, guardrail configuration, evidence generation, or data-protection controls, the minimum interval is 72 hours. Emergency security releases may bypass the interval only with an emergency deviation record, reason, evidence, compensating controls, and post-release review. Single-operator mode MUST have an exit condition: once a second qualified human reviewer is available, normal owner plus backup reviewer approval becomes mandatory.

Force pushes, history rewrites, deleted protected branches, deleted/moved release tags, mutable release branches, and unreviewed release tags are prohibited.

### 26.3 Release identity and promotion

Every deployable service, worker, CLI, migration tool, parser, generated client, and shared library MUST have an explicit release version.

Shared libraries and public API contracts use PEP 440-compatible versioning with Semantic Versioning intent. Deployable services use release version tied to source commit, pipeline run, build ID, uv.lock hash, artifact digest, SBOM, signature, provenance, and release evidence package.

Build artifacts are immutable after creation. CI/CD follows build once, sign once, and promote the same artifact across environments. Mutable references such as `latest`, branch names, floating tags, mutable package versions, or human-readable version alone are prohibited for production deployment decisions.

Every release generates a release manifest linking source commit, Pipeline Factory profile, uv.lock hash, SBOM, scanner reports, test reports, artifact digest, signature, provenance, OpenAPI/schema versions, Alembic migration head where applicable, promotion approvals, and evidence package.

---

## 27. Evidence package and release manifest

Every release MUST produce a structured evidence package. Missing required evidence blocks production release.

### 27.1 Base evidence artifacts

```text
release-manifest.json
conformance-scorecard.json
workload-profile.json
control-applicability-matrix.json
uv-lock-hash.txt
uv-version.txt
uv-integrity-verification-report.json
uv-index-pinning-report.json
mypy-report.txt
ruff-report.txt
pytest-report.xml
coverage-report.xml
semgrep-report.sarif
bandit-report.json
sca-trivy-report.json
sca-osv-scanner-report.json
pip-audit-report.json
secret-scan-gitleaks-report.json
secret-scan-trufflehog-report.json
license-scan-report.json
sbom.cdx.json
artifact-digest.txt
artifact-signature.txt
artifact-provenance.json
source-control-evidence.json
release-approval.json
evidence-package-hash.txt
```

### 27.2 Workload evidence extensions

| Workload/condition | Required evidence examples |
|---|---|
| API | OpenAPI export, Problem Details tests, DAST, APIM alignment, CORS/header/cache-control tests, backend request-body limit tests |
| Worker/events | JSON Schema validation, idempotency tests, retry/DLQ evidence, outbox/inbox tests |
| PostgreSQL | Alembic head, migration tests, drift reports, RLS policy inventory, backup/restore linkage |
| Parser/ingestion | Parser limits, safe extraction, golden-file manifest, redaction tests, deterministic output hashes |
| Exports | Authorization tests, field allowlist, content hash, private storage, expiry, leakage scans |
| Generated code | Generator manifest, input/config/output hash, regeneration drift report |
| Privacy | Classification inventory, redaction tests, retention/deletion evidence |
| Observability | Trace/log/audit/metric tests, dashboards, alert/runbook linkage |
| Resilience/performance | Timeout/retry/circuit tests, SSRF negative tests where applicable, load tests, SLO evidence |
| Deployment | Post-deployment smoke tests, running digest verification, release event/dashboard annotation |

---

## 28. Conformance scorecard

Every repository MUST maintain a conformance scorecard.

| Status | Meaning |
|---|---|
| `COMPLIANT` | Required control implemented and evidenced |
| `PARTIALLY_COMPLIANT` | Some controls implemented, remediation open |
| `BLOCKED_FOR_PRODUCTION` | Required control missing/failing |
| `NOT_APPLICABLE_WITH_EVIDENCE` | Not applicable with documented reason and reviewer |
| `TBD_OPEN_FOR_THIS_VERSION` | Explicitly left open in this standard version |
| `SUPERSEDED` | Control replaced by newer approved control |
| `DEFERRED_FOR_EXISTING_REPO_REMEDIATION` | Existing repo remediation accepted; production release still blocked until required controls complete |

Existing repos may continue development during remediation, but production release is blocked until all applicable mandatory production controls and evidence are complete. There is no permanent grandfathering.

---

## 29. Documentation, ADRs, ownership, maintainability, and adoption

Deployable services MUST include minimum docs:

- README,
- architecture overview,
- ADRs,
- API/event contract docs,
- config docs,
- local developer workflow,
- service operation guide,
- safe-change guide,
- test strategy,
- runbooks,
- threat model,
- privacy review where applicable,
- release/evidence guide,
- compliance control map.

Shared libraries include README, public API docs, changelog, migration guidance where applicable, developer workflow, release/evidence guidance, and ADRs for material decisions.

Lightweight ADRs are required for material decisions: framework, DB, auth, authz, tenant isolation, broker, retention, external integrations, and security-sensitive trade-offs. Accepted ADRs are immutable; changes are recorded by superseding ADRs.

Every service documents one accountable owner and one backup reviewer.

All new Python repos comply from day one. Existing repos onboard through remediation plans. The Python standard is reviewed at least quarterly and after major Python/dependency/toolchain/security/compliance/customer/incident-driven changes.

---

## 30. Threat modeling and design review

Deployable services MUST have a lightweight threat model before first production release. Refresh the threat model for material changes affecting auth, authorization, tenant isolation, data export/delete/offboarding, customer-data processing, external integrations, secrets/keys, message processing, DB/RLS, file parsing, APIM policies, or deployment ingress/egress.

STRIDE-style threat modeling is the default. Privacy review is required where processing customer data, personal data, protected artifacts, logs, audit evidence, exports, deletion/offboarding records, or cross-region/cross-provider transfers.

Unresolved High/Critical design risks block production.

Mitigations trace to tests, CI/CD gates, runtime controls, audit events, runbooks, or approved design changes.

---

## 31. Compliance mapping and attestation

Python releases produce a structured release evidence package linking test, coverage, property, mutation, contract, security, privacy, observability, resilience, backup/restore, deployment, SBOM, signing, provenance, and approval evidence.

Each repo maintains lightweight control mapping to SOC 2 readiness, ISO/IEC 27001 readiness, GDPR/LGPD/PDPL-style privacy, NIST SSDF, SLSA-style supply-chain, and FedRAMP-aligned evidence traceability where applicable. FedRAMP-scoped deployment readiness requires separate resolution of FIPS 140-validated cryptographic module posture and other federal deployment controls tracked in TBD/open items.

PCI DSS is out of scope for this Python standard unless a future Python workload stores, processes, transmits, or can affect the security of payment account data. If that occurs, PCI scope MUST be explicitly reopened as a separate standard decision.

Compliance mapping is evidence traceability/audit readiness, not a claim that a repo alone achieves SOC 2, ISO, GDPR, LGPD, PDPL, FedRAMP, PCI DSS, or customer-contract compliance.

Production readiness requires signed attestation by one accountable owner and one backup reviewer, or approved single-operator mode evidence while SYplat Labs has fewer than two qualified human reviewers.

Evidence is stored per product/service/release/customer where customer impact exists. Release evidence retention defaults to 7 years unless customer, contract, legal, or regulatory requirements require longer.

The default 7-year release-evidence retention rule depends on evidence packages being personal-data-free by design. Evidence packages MUST NOT contain raw customer data, personal data, secrets, protected artifacts, production logs, raw exports, or screenshots containing sensitive values. Evidence MUST use safe references, hashes, counts, classifications, synthetic identities/data, redacted findings, and approved audit references so long-term retention does not create unnecessary personal-data retention risk.

---

## 32. AI-assisted review

Python repositories MUST use Claude Code Review as mandatory advisory-only PR review evidence.

AI review is supplemental only. Deterministic controls remain controls of record: mypy strict, Ruff, pytest, coverage, Hypothesis, mutmut, Semgrep, Bandit, SCA, secrets, license, SBOM, DAST, signing, provenance, and Pipeline Factory gates.

AI must never approve, merge, deploy, modify protected branches, change pipeline templates, alter secrets, approve its own output, or bypass gates.

AI-generated code is treated exactly like human-written code for review, tests, scans, provenance, evidence, and accountability.

AI tools must not receive secrets, production logs, raw customer data, protected artifacts, private keys, tokens, or unnecessary exploit details.

---

## 33. Package publishing and shared libraries

Shared code is packaged as an internal library only with at least two real consumers or clear platform-level purpose.

Internal packages use PEP 440-compatible versioning with Semantic Versioning intent. Breaking public API changes require major version.

Internal packages are published only through approved private Python package registry. Production consumers MUST NOT use direct Git URLs, local paths, editable installs, ad-hoc wheels, or public PyPI for SYplat internal packages.

Package publishing gates include uv locked build, Python 3.13, mypy strict, Ruff, pytest/coverage, property/mutation tests where applicable, Semgrep, Bandit, SCA, secrets, license, SBOM, signing, provenance, human review, and release evidence.

Consumers pin internal package versions through `uv.lock`, automated dependency-update PRs, and compatibility tests before merge.

---

## 34. Runtime/container/ACA posture intentionally TBD/open

Runtime/container/ACA posture decisions are intentionally left open for this version and tracked in the separate TBD/open-items file, including FIPS 140-validated cryptographic module posture for FedRAMP-scoped deployments.

Open items include:

- Python container image final baseline,
- Azure Container Apps runtime posture,
- ACA probes,
- ACA scaling configuration,
- Dapr posture,
- ACA ingress/revision/traffic splitting,
- process model,
- CPU/memory/replica sizing,
- deployment runtime-shape decisions.

These open items do not weaken finalized mandatory controls: Python 3.13, scoped Python 3.12 legacy-exception governance where applicable, uv locked builds, no embedded secrets, startup validation, SBOM, SCA, signing, provenance, image scanning where applicable, hardened runtime posture where applicable, and Pipeline Factory evidence.

---

## 35. Skipped topics record

The following proposed Python topics were explicitly skipped and are not required controls in this version:

| Topic | Status |
|---|---|
| Topic 46 — Operational tools, admin commands, one-off scripts, maintenance jobs, break-glass utilities | Skipped / not required for now |
| Topic 64 — Service retirement, decommissioning, archive, purge, end-of-life governance | Skipped / not required for now |

Skipped topics must not be implemented as required sections unless reopened in a later standard version. Runtime AI/LLM/agent usage controls are no longer treated as skipped; they are tracked as a gated TBD/open item and must be resolved before any Python service embeds runtime LLM/agent behavior in a production path.

---

## 36. Summary release blockers

Production release MUST block on any of the following:

- missing workload profile,
- missing `uv.lock`,
- missing uv version pin or uv integrity-verification evidence,
- internal package index pinning/dependency-confusion controls missing,
- non-Python-3.13 baseline without approved scoped Python 3.12 legacy exception,
- mypy strict failure,
- Ruff failure,
- pytest/coverage failure,
- Critical/High vulnerability,
- secret leak,
- license policy failure,
- missing SBOM/signing/provenance where applicable,
- missing release evidence package,
- CI/CD not using Pipeline Factory,
- branch protection missing,
- production-impacting change without PR/human review,
- direct commit to protected branch,
- unreviewed lockfile/migration/schema/generated-code/pipeline/guardrail change,
- raw customer data/secrets/protected artifacts in tests/logs/evidence,
- tenant isolation failure,
- authorization failure,
- unsafe exception/error leakage,
- unbounded list/search/export/parser/cache/concurrency behavior,
- missing RLS evidence where required,
- DB drift/migration failure,
- stale generated code,
- unsafe CORS/cookie/CSRF/APIM alignment,
- backend request-body size limit missing or more permissive than APIM,
- mandatory SSRF controls missing where outbound endpoints are customer/tenant/source influenced,
- missing config schema or unsafe production defaults,
- missing post-deployment verification,
- artifact digest/signature/provenance mismatch,
- unresolved rollout stop criteria,
- not-applicable claim without evidence,
- time-boxed deviation without owner, expiry, compensating controls, remediation plan, and evidence,
- required two-human review missing without approved single-operator mode evidence,
- single-operator cooling-off evidence missing or below required 24h/72h interval,
- local repo weakening of this standard.

---

## 37. Decision trace appendix

This appendix records finalized Python standard decisions only.

| Topic | Finalized decision summary |
|---|---|
| 1 | Python 3.13 is the runtime baseline, with scoped Python 3.12 legacy exceptions only; Python 3.14 adoption is a quarterly-review item and Kiro/legacy pack reconciliation must be recorded. |
| 2 | FastAPI is the default HTTP API framework; non-HTTP workloads remain framework-free unless needed. |
| 3 | uv is mandatory; `pyproject.toml` is authoritative; `uv.lock` is committed and locked in CI. |
| 4 | mypy strict is mandatory; mypy major is pinned; Pydantic mypy plugin is used where applicable; SQLAlchemy 2 native typing is required; Pyrefly/ty are quarterly-review watch items. |
| 5 | Ruff is mandatory for linting, import sorting, formatting config, modernization, and banned APIs/imports. |
| 6 | pytest, coverage, Hypothesis, Schemathesis, mutmut, Pact where applicable, and real PostgreSQL tests are required by workload. |
| 7 | Semgrep, Bandit, Trivy, OSV-Scanner, pip-audit, Syft/CycloneDX, Gitleaks, TruffleHog, ORT/ScanCode, Cosign, and in-toto/SLSA-style evidence are required where applicable; no permanent vulnerability exceptions, only approved time-boxed deviations. |
| 8 | PostgreSQL + SQLAlchemy 2.x + Alembic + psycopg 3 is the DB baseline; RLS required for shared tenant tables. |
| 9 | Pydantic v2, no deprecated Pydantic v2 APIs, OpenAPI 3.1.2-compatible implementation contracts with explicit OpenAPI 3.2.0 platform precedence handling, JSON Schema Draft 2020-12, Problem Details-style errors, and separate model categories are required. |
| 10 | APIM is the primary API edge control; backend still enforces authorization, tenant isolation, validation, safe errors, idempotency, and business limits. |
| 11 | OpenTelemetry, structured JSON logs, structlog, redaction, audit events, liveness/readiness, and telemetry tests are required. |
| 12 | Timeouts, Tenacity, maintained or platform-backed circuit-breaker behavior, graceful shutdown, retry/DLQ safety, and startup validation are required; aiobreaker is not approved as a mandatory dependency. |
| 13 | Load/performance/SLO testing is required; k6 is default and Locust is allowed for complex Python flows. |
| 14 | Privacy-by-design, classification, minimization, retention/deletion/export/offboarding behavior, and no raw customer data in logs/evidence/tests are required. |
| 15 | Container/ACA runtime shape remains TBD/open, without weakening mandatory controls. |
| 16 | Python repos use SYplat CI/CD Pipeline Factory with Python workload profiles and release evidence. |
| 17 | Standard `src/` layout, layered architecture, framework-free domain, generated/test/artifact structure, and boundary enforcement are required. |
| 18 | Dangerous dynamic execution, unsafe command execution/deserialization/SQL/filesystem/network/crypto/logging patterns are prohibited. |
| 19 | Incident, vulnerability response, dependency compromise, secret leak, rollback/forward-fix, availability, and data-exposure runbooks are required where applicable. |
| 20 | Entra/OIDC token model, APIM/backend identity rules, tenant-source rules, app-layer authorization, managed identity, and negative tests are required. |
| 21 | DAST required for API-affecting changes using ZAP/Schemathesis/Nuclei and RESTler for critical/stateful APIs. |
| 22 | Claude Code Review is mandatory advisory-only; AI is never approval or bypass authority. |
| 23 | `pydantic-settings`, Key Vault, managed identity, no secrets in config/logs/evidence, config separation, feature flag limits, and startup fail-fast are required. |
| 24 | Workers/events require JSON Schema, idempotency, outbox/inbox where applicable, DLQ, replay safety, safe shutdown, and evidence. |
| 25 | Runtime/container/ACA posture remains TBD/open. |
| 26 | API/versioning/backward compatibility/deprecation/contract-change controls are required. |
| 27 | External integrations are isolated behind adapters with timeouts, retries, circuits, safe errors, and contract tests. |
| 28 | Backup/restore, retention, DR, destructive operation, migration/backfill, and recoverability evidence are required for persistent-data services. |
| 29 | Release evidence packages, compliance mapping, immutable evidence, failed gate evidence, owner/backup attestation or approved single-operator mode, PCI out-of-scope wording, and FedRAMP/FIPS TBD handling are required. |
| 30 | Shared libraries require private registry publishing, versioning, changelog, compatibility tests, and package evidence. |
| 31 | uv-first developer workflow, local fast feedback, synthetic data, no production data on developer machines, and local docs are required. |
| 32 | Lightweight threat modeling and privacy review are required for deployable services and material security/privacy changes. |
| 33 | File ingestion/parsing must treat all inputs as untrusted and enforce allowlists, limits, safe extraction, XML hardening, malware/content-scanning path, and deterministic outputs. |
| 34 | Docs, ADRs, ownership, operation/change guides, runbooks, doc drift checks, and generated-doc rules are required. |
| 35 | Workload profiles and applicability governance are required; internal/small/temporary does not bypass mandatory controls. |
| 36 | New repos comply from day one; existing repos remediate; conformance scorecards and quarterly standard review are required. |
| 37 | Classification taxonomy, safe references, centralized redaction, and field sensitivity marking are required. |
| 38 | Operational telemetry, SLO monitoring, alerts, dashboards, synthetic checks, and telemetry-quality evidence are required. |
| 39 | Opaque IDs, UTC aware timestamps, SHA-256 hashes, canonical serialization, correlation/causation IDs, idempotency records, and deterministic-output tests are required. |
| 40 | Central Python guardrail pack and Pipeline Factory consumption are required. |
| 41 | Automated dependency updates, uv 7-day dependency cooldown, private-index cooldown caveats, uv index pinning/dependency-confusion controls, uv version pinning/integrity verification, risk grouping, security-priority handling, abandoned-package control, quarterly toolchain review, and periodic rebuilds are required. |
| 42 | Database schema is a governed contract; Alembic-only changes, drift detection, real PostgreSQL tests, RLS evidence, seed governance, and migration evidence are required. |
| 43 | Application-owned transaction boundaries, unit-of-work, optimistic concurrency, constraints, idempotency, error handling, and transaction evidence are required. |
| 44 | Synthetic-only test data, fixture/golden-file governance, isolated test tenants, leakage scans, and test-data manifest are required. |
| 45 | Explicit release versions, build-once/sign-once/promote-by-digest, release manifest, package publishing evidence, and no mutable production refs are required. |
| 46 | Skipped / not required for now. |
| 47 | No custom crypto, Key Vault/managed identity, SHA-256 vs HMAC/signature distinction, TLS validation, secure randomness, signing/provenance tooling, and crypto guardrails are required. |
| 48 | Lifecycle-managed, bounded, cancellation-safe async/concurrent code; no unmanaged tasks; deterministic cleanup; concurrency evidence required. |
| 49 | Caches/temp/local storage are governed; local disk is ephemeral only; cache TTL/limits/cleanup/safe keys required. |
| 50 | Exports/downloads/support bundles are governed data-egress paths with authz, redaction, private storage, expiry, audit, and tests. |
| 51 | Typed safe exception taxonomy, Problem Details-style API errors, fail-closed behavior, safe worker/parser errors, redacted logs, typed retries, and error tests are required. |
| 52 | Generated code/artifacts require committed inputs, pinned generators, hashes, CI drift checks, no manual edits, and generated-code evidence. |
| 53 | Lifecycle/state machines require explicit states/transitions/guards/approvals/audit/concurrency/versioning and tests. |
| 54 | List/search/bulk-read APIs require pagination, stable sort, cursor preference, filter/sort allowlists, tenant-first scope, field views, query limits, and tests. |
| 55 | Contract inventories, change classification, compatibility tests, consumer-impact evidence, generated-client regeneration, and third-party contract snapshots are required. |
| 56 | Strict model boundaries, explicit DTO mapping, layered validation, anti-corruption adapters, framework-free domain, and import-boundary tests are required. |
| 57 | Typed config schema, secure defaults, runtime limits, feature flag governance, Pipeline Factory environment governance, fail-fast startup, and config evidence are required. |
| 58 | Golden-path templates for workload profiles, template provenance, alignment checks, and template supply-chain evidence are required. |
| 59 | APIM-first browser/API security, token default, cookie/CSRF rules, CORS alignment, redirects, security headers, cache-control, and APIM/backend tests are required. |
| 60 | Final standard must be a single master Markdown with matrices, evidence, scorecard, changelog, decision trace, skipped-topic record, and separate TBD/open file. |
| 61 | Runtime AI/LLM/agent usage controls moved to gated TBD/open item PY-TBD-011; must be resolved before production runtime LLM/agent behavior. |
| 62 | Protected branches, PR-only changes, CODEOWNERS-style ownership, protected files, source-control evidence, repo-policy checks, and temporary single-operator mode with auditable 24h/72h cooling-off controls are required. |
| 63 | Post-deployment verification, smoke tests, running artifact digest checks, rollout stop criteria, release events, and deployment evidence are required. |
| 64 | Skipped / not required for now. |
| 65 | Stop adding topics unless a genuine gap is found; generate finalized decisions only; no proof references; separate TBD/open file. |

---

## 38. Changelog

| Version | Date | Change |
|---|---:|---|
| v1 Draft | 2026-07-03 | Initial Python production-readiness draft generated from finalized Python topic decisions. |
