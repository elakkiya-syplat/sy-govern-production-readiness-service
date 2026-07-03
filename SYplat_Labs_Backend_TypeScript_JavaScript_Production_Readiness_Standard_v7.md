# SYplat Labs Backend TypeScript / JavaScript Production Readiness Standard

**Version:** 7.0  
**Status:** Standalone backend production-readiness source of truth  
**Effective date:** 2026-07-02  
**Applies to:** Backend TypeScript/JavaScript repositories and services, including NestJS APIs, Node.js workers, webhook handlers, queue consumers, backend shared libraries, backend CLI utilities, migration tooling, and backend CI/CD validation.  
**Does not apply to:** Frontend/browser applications, React UI readiness, browser telemetry, browser source-map policy, mobile clients, data-platform engineering standards, infrastructure-only repositories, or non-backend product standards.

---

## 1. Purpose

This standard defines the required engineering, security, compliance, production-readiness, and release-evidence activities for backend TypeScript/JavaScript projects at SYplat Labs.

A backend service is production-ready only when it is secure, observable, tested, dependency-controlled, auditable, resilient, maintainable, privacy-aware, and releasable through evidence-driven CI/CD gates.

This standard supports:

- SOC 2 Type II readiness.
- ISO/IEC 27001 readiness.
- GDPR readiness.
- Brazil LGPD readiness.
- US privacy and cybersecurity readiness.
- Middle East privacy readiness, including UAE and Saudi-style personal-data protection obligations.
- NIST SSDF-aligned secure software development.
- FedRAMP High readiness by design.
- SLSA-style software supply-chain integrity.
- Azure DevOps evidence-driven release governance.

---

## 2. Non-negotiable release rule

A backend TypeScript/JavaScript workload is releasable only when all required engineering, security, privacy, supply-chain, testing, build, observability, resilience, operational, and evidence controls in this standard pass.

Blocking findings must not be waived for normal release. Incident break-glass is a separate incident-response path and must not bypass normal release gates.

A repository may be stricter than this standard. A repository must not be weaker than this standard.

---

## 3. Requirement levels

| Term | Meaning |
|---|---|
| Required for all backend repositories | Applies to every backend TypeScript/JavaScript repository. |
| Required for API services | Applies to every HTTP/API/backend service exposing endpoints. |
| Required for worker services | Applies to every queue consumer, event consumer, scheduler, or background worker. |
| Required for DB-backed services | Applies to every backend service with database schema, migrations, persistence, or stateful data access. |
| Required for customer-data services | Applies to every backend service that stores, reads, processes, exports, deletes, or audits customer data. |
| Required for privileged services | Applies to every backend service that performs admin, security, tenant, workflow-approval, key-management, or deployment-impacting operations. |
| Prohibited | Must not be used or must block release. |
| Conditional | Allowed only when the stated condition is met and documented in the repository production-readiness record. |

Ambiguous control language is prohibited in production-readiness requirements.

---

## 4. Backend scope and allowed project types

| Backend project type | Production-readiness rule |
|---|---|
| Customer-facing API | Must use TypeScript, NestJS, OpenAPI, strict validation, auth/authz, DAST, SCA, SAST, SBOM, signing, provenance, observability, resilience controls, and evidence export. |
| Internal API | Must use TypeScript and the same security gates as customer-facing APIs. |
| Worker / queue consumer | Must use TypeScript, strict input validation, idempotency, retry/dead-letter handling, observability, tests, SCA, SAST, SBOM, signing, and evidence export. |
| Webhook handler | Must use TypeScript, signature verification, replay protection, idempotency, strict schema validation, tests, and audit logging. |
| Backend shared library | Must use TypeScript, strict typing, unit tests, property tests for invariants, SCA, license scan, SBOM, and versioned release evidence. |
| Backend CLI / migration utility | TypeScript is required for production utilities. Dependency-free JavaScript is allowed only for simple internal tooling under the JavaScript controls in this standard. |
| Generated code | Allowed only when the generator, inputs, and output are reviewed, reproducible, and tested. |

---

## 5. TypeScript and JavaScript source of truth

### 5.1 TypeScript

TypeScript is required for all new production backend business logic.

TypeScript 6.x stable is the production baseline. TypeScript 7.0 must not be used for production until it reaches stable general availability and passes SYplat validation, including stable support for the programmatic API, linters, formatters, IDE tooling, type-checking performance, build compatibility, scanner compatibility, and CI/CD compatibility. This decision is time-boxed: re-verify the TypeScript 7.x status after TypeScript 7.0 GA and again when TypeScript 7.1 or later publishes the stable programmatic API needed by ecosystem tools.

Reasons:

- Backend APIs need stable contracts across controllers, services, domain objects, events, and persistence layers.
- Strict TypeScript catches many mistakes before runtime.
- Typed contracts make refactoring safer for long-lived enterprise services.
- Typed contracts support auditability because reviewers can inspect how data, authorization, events, errors, and integrations are shaped.
- TypeScript integrates cleanly with OpenAPI, JSON Schema, Zod, AJV, Vitest, ESLint, Semgrep, and backend build systems.

### 5.2 JavaScript

JavaScript is allowed only for these backend-adjacent cases:

| JavaScript use | Allowed rule |
|---|---|
| Build/config scripts | Allowed when linted, reviewed, dependency-controlled, and not security-sensitive. |
| Small internal tooling | Allowed when dependency-free or minimal-dependency, type-checked with `checkJs`, and covered by tests. |
| Generated code | Allowed when generated deterministically from reviewed sources. |
| Legacy migration code | Allowed only with a migration plan to TypeScript. |
| Backend production business logic | Prohibited for new code. |
| Auth, authorization, tenant isolation, encryption/tokenisation, audit, security, privacy, workflow-state logic | Prohibited in JavaScript for new code. |
| Commercial entitlement, subscription-state, invoice-state, usage-metering, quota/plan-enforcement logic | Prohibited in JavaScript for new code. |

### 5.3 Dependency-free JavaScript

Dependency-free JavaScript is acceptable for small backend-adjacent utilities because it reduces npm supply-chain exposure. It is not a substitute for TypeScript in production backend business logic.

When JavaScript is used, the repository must enable type-checking for JavaScript files:

```json
{
  "compilerOptions": {
    "allowJs": true,
    "checkJs": true,
    "strict": true,
    "noImplicitAny": true
  }
}
```

---

## 6. Node.js runtime baseline

| Area | Requirement |
|---|---|
| New production backend services | Node.js Active LTS. As of this document, Node.js 24 LTS is the baseline. |
| Existing backend services | Node.js 22 LTS allowed during migration only. |
| Node.js Current releases | Prohibited for production. Node.js 26 remains prohibited until LTS adoption is approved. |
| Odd-numbered versions | Prohibited for production. |
| EOL Node.js versions | Prohibited. |
| Runtime pinning | Required in `.nvmrc`, `.node-version`, `package.json engines`, CI image, container image, and pipeline manifest. |
| Container/base image | Minimal, patched, scanned, signed, and pinned by digest. |
| Review cadence | Runtime support reviewed every quarter and on every Node.js security release. |

Example:

```json
{
  "engines": {
    "node": ">=24 <25",
    "pnpm": ">=11 <12"
  },
  "packageManager": "pnpm@11.0.0"
}
```

---

## 7. TypeScript configuration standard

Use separate TypeScript configs by runtime target. Do not use one universal config that mixes Node, browser, and test globals.

### 7.1 `tsconfig.base.json`

```json
{
  "compilerOptions": {
    "target": "ES2023",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "noPropertyAccessFromIndexSignature": true,
    "useUnknownInCatchVariables": true,
    "forceConsistentCasingInFileNames": true,
    "isolatedModules": true,
    "verbatimModuleSyntax": true,
    "resolveJsonModule": true,
    "declaration": true,
    "sourceMap": true,
    "inlineSources": false,
    "skipLibCheck": false
  }
}
```

### 7.2 `tsconfig.node.json`

```json
{
  "extends": "./tsconfig.base.json",
  "compilerOptions": {
    "lib": ["ES2023"],
    "types": ["node"],
    "rootDir": "./src",
    "outDir": "./dist",
    "tsBuildInfoFile": "./dist/.tsbuildinfo"
  },
  "include": ["src/**/*.ts"],
  "exclude": ["dist", "node_modules", "test", "**/*.spec.ts", "**/*.test.ts"]
}
```

### 7.3 `tsconfig.test.json`

```json
{
  "extends": "./tsconfig.node.json",
  "compilerOptions": {
    "types": ["node", "vitest"]
  },
  "include": ["src/**/*.ts", "test/**/*.ts", "**/*.spec.ts", "**/*.test.ts"]
}
```

Rules:

- Node backend projects must explicitly set `types: ["node"]`.
- Test configs must explicitly add `vitest`.
- Emitting projects must set `rootDir: ./src` and `outDir: ./dist`.
- Generated output must not be emitted into `src/`.
- `dist/` is generated output only.

### 7.4 `any` policy

| Usage | Policy |
|---|---|
| Explicit `any` in production code | Blocked. |
| `unknown` with validation | Allowed. |
| Generated code | Allowed only in generated-code path with lint override. |
| Test fixtures | Allowed only when isolated and justified. |

---

## 8. pnpm and dependency control

pnpm 11+ is required. pnpm policy settings must live in `pnpm-workspace.yaml` or approved global pnpm config. `.npmrc` is only for registry and authentication configuration.

### 8.1 `.npmrc`

```ini
registry=https://registry.npmjs.org/
@syplat:registry=https://pkgs.dev.azure.com/<org>/<project>/_packaging/<feed>/npm/registry/
```

### 8.2 `pnpm-workspace.yaml`

```yaml
packages:
  - "apps/*"
  - "packages/*"

minimumReleaseAge: 10080
minimumReleaseAgeStrict: true
minimumReleaseAgeIgnoreMissingTime: false
blockExoticSubdeps: true
strictDepBuilds: true
verifyDepsBeforeRun: install

allowBuilds:
  esbuild: true
  sharp: true
```

Rules:

- `minimumReleaseAge: 10080` means seven days. This is a deliberate SYplat hardening setting above pnpm 11's one-day default (`1440` minutes).
- Install-time build scripts are prohibited unless the package is explicitly allowlisted in `allowBuilds`.
- Frozen install is required in CI/CD.
- New runtime dependencies must enter through reviewable dependency-update PRs.
- Dependency update PRs are generated by Renovate or an approved equivalent.
- Deprecated, unknown, compromised, unmaintained, or abandoned dependencies block release.

---

## 9. Dependency abandonment and package risk

A dependency is abandoned when any condition below is true.

| Signal | Production-readiness action |
|---|---|
| Deprecated on npm | Block. |
| No release in 18 months | Block runtime dependency unless internal ownership is formally accepted. |
| No meaningful maintainer activity in 12 months | Block. |
| Requires unsupported Node.js | Block. |
| No vulnerability disclosure path for critical dependency | Block. |
| Known compromise without clear remediation | Block. |
| Incompatible, ambiguous, or unknown license | Block. |
| Maintainer risk too high | Block or internal ownership required. |
| No viable migration path | Internal ownership decision required before use. |

OpenSSF Scorecard thresholds:

| Dependency type | Minimum |
|---|---:|
| Critical runtime dependency | 8.0/10 |
| Normal runtime dependency | 7.0/10 |
| Dev dependency | 6.0/10 |
| No score available | Manual security and maintenance review required. |
| Dangerous failed checks | Block regardless of aggregate score. |

---

## 10. Repository structure

Every backend repository must incorporate the approved SYplat Labs repository/documentation template.

Minimum backend layout:

```text
repo/
  .azuredevops/
    azure-pipelines.yml

  docs/
    README.md
    architecture.md
    threat-model.md
    secure-coding-standard.md
    data-classification.md
    api-contracts.md
    api-versioning.md
    reliability-and-slo.md
    test-strategy.md
    release-and-evidence.md
    incident-runbook.md
    dependency-compromise-runbook.md
    secrets-rotation-runbook.md
    customer-data-lifecycle.md

  package.json
  pnpm-lock.yaml
  pnpm-workspace.yaml
  tsconfig.base.json
  tsconfig.node.json
  tsconfig.test.json
  eslint.config.mjs
  biome.json or .prettierrc
  vitest.config.ts
  stryker.config.json

  src/
    api/
    application/
    domain/
    infrastructure/
    security/
    observability/
    config/

  test/
    unit/
    integration/
    contract/
    property/
    mutation/
    security/
    e2e/
    performance/

  schemas/
    openapi/
    jsonschema/
    events/

  migrations/

  infra/
    bicep-or-terraform/
    policy/

  dist/
```

Rules:

- `src/` is source-only.
- `dist/` is generated output-only.
- `dist/`, `coverage/`, mutation output, and performance-result directories must not be committed.
- Build outputs must not be committed.
- Contract schemas must be versioned.
- Tests must be committed.
- Evidence artifacts must be published by CI/CD, not committed as source.

### 10.1 Required documentation

| Document | Required content |
|---|---|
| `docs/README.md` | Service purpose, accountable owner, runtime, dependencies, local run instructions. |
| `docs/architecture.md` | Service boundaries, trust boundaries, data flow, tenant isolation, integration points. |
| `docs/threat-model.md` | STRIDE or equivalent threat model, abuse cases, mitigations, residual risks. |
| `docs/secure-coding-standard.md` | Service-specific security rules, banned APIs, validation rules. |
| `docs/data-classification.md` | Data categories, personal data, metadata, protected artifacts, logging rules. |
| `docs/api-contracts.md` | OpenAPI/AsyncAPI/JSON Schema references and compatibility rules. |
| `docs/api-versioning.md` | API versioning, compatibility, deprecation, and breaking-change policy. |
| `docs/reliability-and-slo.md` | SLOs, SLIs, latency targets, error budgets, capacity assumptions, alert thresholds. |
| `docs/test-strategy.md` | Unit/integration/contract/security/e2e/performance coverage expectations. |
| `docs/release-and-evidence.md` | Required evidence, retention, release gates, rollback or forward-fix approach. |
| `docs/incident-runbook.md` | Outage, vulnerability, customer-impact, and break-glass handling. |
| `docs/dependency-compromise-runbook.md` | Malicious package, compromised maintainer, transitive compromise, emergency update path. |
| `docs/secrets-rotation-runbook.md` | Normal and emergency secret rotation procedure. |
| `docs/customer-data-lifecycle.md` | Data retention, export, deletion, offboarding, residency, and transfer controls. |

---

## 11. NestJS backend production architecture

NestJS is the approved backend framework for production HTTP APIs, customer-facing APIs, internal APIs, admin APIs, and multi-tenant APIs. Workers, queue consumers, and small CLI utilities can be framework-free TypeScript.

NestJS production APIs must follow this layering:

```text
Controller → Application Service → Domain Logic → Repository/Adapter → Infrastructure
```

### 11.1 When NestJS is required

| Backend workload | NestJS rule |
|---|---|
| Customer-facing HTTP API | Required. |
| Internal HTTP API | Required. |
| Admin API | Required. |
| Multi-tenant API | Required. |
| Webhook endpoint hosted as HTTP API | Required. |
| Worker without HTTP surface | Not required; TypeScript still required. |
| Queue consumer | Not required; TypeScript still required. |
| Backend CLI | Not required; TypeScript required for production utilities. |
| Shared library | Not required; framework-free TypeScript required. |

### 11.2 Architecture rules and tool enforcement

| Rule | Why it exists | Required enforcement |
|---|---|---|
| Controllers contain no business logic. | Keeps HTTP concerns separate from business behavior. | ESLint import boundaries, dependency-cruiser or eslint-plugin-boundaries, unit tests. |
| Controllers do not access databases directly. | Prevents inconsistent transaction, tenancy, and audit behavior. | ESLint import restrictions, dependency-cruiser, code review checklist. |
| Application services orchestrate use cases. | Keeps orchestration and authorization in a single accountable layer. | Unit tests and module-level architecture checks. |
| Domain logic has no framework dependency. | Keeps business rules portable and testable. | Restricted imports and unit tests. |
| Infrastructure adapters are replaceable. | Prevents lock-in and enables testing. | Interface/port boundaries and integration tests. |
| Tenant identity comes from verified context/token. | Prevents tenant spoofing through request bodies. | Semgrep baseline checks, ESLint restrictions, integration tests, property tests, negative authorization tests, review checklist. |
| Authorization is enforced in application/use-case layer. | Prevents UI/controller-only authorization. | Semgrep baseline checks, ESLint restrictions, unit tests, integration tests, negative authorization tests, review checklist. |
| Validation happens at API and event boundaries. | Prevents malformed or hostile input from entering domain logic. | Zod/AJV validation, validation tests, Schemathesis for APIs. |
| OpenAPI contracts are required for HTTP APIs. | Enables contract testing, DAST, client generation, and evidence. | OpenAPI lint/validation, Schemathesis, contract tests. |
| Event payload contracts are required. | Makes async flows testable and auditable. | JSON Schema + AJV tests. |
| Webhooks verify signature, replay protection, and idempotency. | Prevents spoofed and duplicated external events. | Integration tests, negative replay tests, secret scanning. |
| Logs are structured and redacted. | Supports operations and privacy compliance. | Logging tests, baseline SAST checks, review checklist. |
| Every externally visible failure returns safe error output. | Prevents information leakage. | Integration tests, ZAP, baseline SAST checks. |

### 11.3 NestJS required modules/patterns

| Area | Required pattern |
|---|---|
| Controllers | Thin HTTP layer only. |
| Services/use cases | Application orchestration and authorization boundary. |
| Domain | Framework-independent business rules. |
| Repositories/adapters | Persistence and external-system access. |
| Guards | Authentication and coarse authorization entry checks. |
| Pipes | Request validation and transformation. |
| Filters | Safe error mapping. |
| Interceptors | Correlation IDs, metrics, audit enrichment, response shaping. |
| Config module | Validated environment/config loading. |
| Health module | Liveness/readiness checks. |

---

## 12. Validation standard: AJV + Zod

AJV and Zod are both required because they solve different production-readiness problems.

| Use case | Required validator | Reason |
|---|---|---|
| TypeScript-owned request DTOs | Zod | Strong developer experience and inferred TypeScript types. |
| Internal command payloads | Zod | Keeps runtime validation aligned with TypeScript code. |
| Environment/config validation | Zod | Simple, readable, strict config validation. |
| OpenAPI/JSON Schema validation | AJV | Standards-based JSON Schema validation. |
| Event payload validation | AJV | Versioned event contracts should be JSON Schema-compatible. |
| OpenAPI schema quality | Spectral or approved OpenAPI linter | Enforces contract quality and style rules. |
| CI contract validation | AJV + Schemathesis | CI can validate schemas and fuzz API behavior. |
| High-volume schema validation | AJV | High-performance compiled schema validation. |

Required validation controls:

- Every public API request body is schema-validated.
- Every query parameter set is schema-validated.
- Every route parameter set is schema-validated.
- Every config object is schema-validated at startup.
- Every environment variable used by runtime code is parsed and validated before service start.
- Every event payload is schema-validated before publish and after consume.
- Every webhook payload is signature-verified before business processing.
- Validation errors use the standard error model and do not leak internals.

---

## 13. API contract, versioning, and compatibility standard

Required for API services:

| Area | Requirement |
|---|---|
| API contract | OpenAPI contract committed and validated in CI. |
| API versioning | Public and customer-facing APIs must use explicit versioning. |
| Breaking changes | Breaking change detection blocks release unless a versioned replacement exists. |
| Deprecation | Deprecation period, migration path, and removal date documented. |
| Compatibility | Additive changes are preferred; incompatible schema changes require new version. |
| Consumer impact | Consumer-driven contract tests or equivalent compatibility tests pass. |
| Error model | Standard error schema required. |
| Event versioning | Versioned JSON Schema required for events. |
| Event compatibility | Consumers must tolerate additive fields and reject incompatible major versions. |

Required compatibility controls:

- OpenAPI linting with Spectral or approved equivalent.
- OpenAPI schema validation in CI.
- API breaking-change check in CI.
- Consumer-driven contract testing with Pact for service-to-service contracts.
- Event schema compatibility test for every changed event payload.
- Generated API client compatibility test for published clients.

---

## 14. Testing standard

Vitest is the default backend test runner.

### 14.1 Required testing tools

| Test type | Required tool/control | Purpose |
|---|---|---|
| Unit tests | Vitest | Fast verification of functions, services, domain logic. |
| Integration tests | Vitest + real or controlled test dependencies | Verify API/service/database/external adapter behavior. |
| HTTP/API tests | Supertest or approved equivalent | Verify HTTP request/response behavior. |
| Contract tests | OpenAPI/JSON Schema + AJV; Pact for service-to-service integrations | Verify API and event contracts and consumer-driven expectations. |
| API fuzz/property tests | Schemathesis | Exercise OpenAPI behavior and edge cases. |
| Stateful API fuzzing | RESTler profile | Test critical API state transitions. |
| Property-based tests | fast-check | Verify invariants across generated inputs. |
| Mutation tests | StrykerJS | Verify test strength for critical modules. |
| Security tests | Vitest + Semgrep + ZAP + Nuclei | Verify negative security paths. |
| Tenant isolation tests | Vitest/integration tests | Prove one tenant cannot access another tenant's data. |
| Webhook tests | Vitest/integration tests | Verify signature, replay, and idempotency. |
| Migration tests | Integration tests | Verify database migrations and rollback path. |
| Resilience tests | Integration tests | Verify timeout, retry, dead-letter, idempotency, and circuit-breaker behavior. |

Minimum production expectations:

- Unit tests for all domain and application services.
- Integration tests for every API module.
- Negative authorization tests for every privileged action.
- Tenant isolation tests for every tenant-scoped data access path.
- Contract tests for every public API and event.
- Security tests for unsafe-input, injection, replay, malformed JSON, oversized payload, and auth-bypass cases.

### 14.2 Coverage thresholds

Coverage thresholds are enforced by Vitest.

| Code area | Lines | Statements | Functions | Branches |
|---|---:|---:|---:|---:|
| Normal backend service | 90% | 90% | 90% | 85% |
| Shared backend library | 95% | 95% | 95% | 90% |
| Auth/authz/session | 100% | 100% | 100% | 100% |
| Tenant isolation | 100% | 100% | 100% | 100% |
| Data protection/tokenisation/encryption wrappers | 100% | 100% | 100% | 100% |
| Webhook/idempotency logic | 100% | 100% | 100% | 100% |
| Migration/state-machine/workflow logic | 95% | 95% | 95% | 95% |

Coverage reports must be published on every PR and release pipeline.

### 14.3 Mutation testing thresholds

Mutation testing is enforced with StrykerJS for critical modules.

| Module type | Mutation score target |
|---|---:|
| Auth/authz/session | 90% minimum |
| Tenant isolation | 90% minimum |
| Data protection wrappers | 90% minimum |
| Webhook/idempotency logic | 90% minimum |
| Workflow/state-machine logic | 85% minimum |
| Normal domain logic | 75% minimum |

Run profile:

| Pipeline | Mutation scope |
|---|---|
| PR | Changed critical files only. |
| Nightly | All critical modules. |
| Release | All critical modules. |

### 14.4 Property-based tests

Property-based testing is enforced with fast-check.

| Area | Required property |
|---|---|
| Tenant isolation | Tenant A can never access Tenant B resources. |
| Authorization | Denied actions remain denied across role/input combinations. |
| Validation | Invalid payloads are always rejected. |
| Pagination | No duplicates, no skips, stable cursor behavior. |
| Idempotency | Repeated command has same final state. |
| Webhook handling | Replay does not duplicate side effects. |
| Date/time logic | Boundary conditions and timezone consistency hold. |
| Unsafe merge protection | Prototype-pollution payloads never modify object prototypes. |
| Mapping/transformation | Domain invariants hold across generated input combinations. |

---

## 15. Secure coding controls and tool enforcement

Secure coding rules must be both documented and tool-enforced. Tools catch repeatable patterns. Explicit rules are still necessary because tools cannot understand every business-specific security failure.

### 15.1 Prohibited patterns and enforcement

| Prohibited pattern | Why it is dangerous | Required tool enforcement |
|---|---|---|
| `eval()` | Executes arbitrary code. | ESLint `no-eval`, Semgrep baseline checks, code review. |
| `new Function()` | Executes dynamic code. | ESLint restricted syntax, Semgrep baseline checks. |
| `child_process.exec()` with dynamic input | Shell injection risk. | ESLint restricted imports/calls, Semgrep baseline checks, code review. |
| `child_process.execSync()` with dynamic input | Shell injection and blocking runtime risk. | ESLint restricted imports/calls, Semgrep baseline checks. |
| `vm.runInNewContext()` for untrusted code | Sandbox escape/misuse risk. | ESLint restricted imports, Semgrep baseline checks. |
| Unsafe `JSON.parse()` on untrusted input without schema validation | Allows malformed or hostile input into business logic. | Zod/AJV validation tests, Semgrep baseline checks. |
| `yaml.load` with unsafe schemas | Deserialization and object injection risk. | ESLint restricted imports/calls, Semgrep baseline checks. |
| Unsafe deep merge of untrusted objects | Prototype pollution and config injection risk. | Semgrep baseline checks, unit tests with payloads, Zod/AJV validation. |
| Direct SQL string concatenation | Injection risk. | Semgrep baseline checks, ORM/query-builder rules, integration tests. |
| Logging secrets or raw customer data | Privacy/security evidence failure. | Semgrep baseline checks, log redaction tests, secret scanners. |
| Authorization only in controller or UI | Authorization bypass risk. | Architecture lint, integration tests, review checklist. |

### 15.2 Safe command execution rule

Shell execution is prohibited in product runtime code unless a centrally approved safe-command wrapper is used.

The wrapper must enforce:

- Fixed allowlisted commands.
- Fixed executable path.
- No shell interpolation.
- Argument array API, not shell string API.
- No untrusted argument expansion.
- Timeout.
- Output-size limit.
- Structured audit log.
- Unit and integration tests.

### 15.3 Unsafe deep merge rule

Unsafe deep merge of untrusted objects is prohibited.

Deep merge is allowed only when all of these controls exist:

- Dangerous keys such as `__proto__`, `constructor`, and `prototype` are rejected.
- Input is schema-validated with Zod or AJV before merge.
- Target object is explicitly structured or null-prototype.
- Dependency version is current and vulnerability-scanned.
- Tests include prototype-pollution payloads.

Preferred alternatives:

- Explicit field mapping.
- Schema validation.
- `structuredClone` for cloning.
- Narrow safe-merge utilities.

### 15.4 Secure coding enforcement matrix

| Risk | Required enforcement |
|---|---|
| Injection | Parameterized queries, Zod/AJV validation, Semgrep baseline checks, integration tests. |
| SSRF | URL allowlist, DNS/IP validation, metadata endpoint block, Semgrep baseline checks, integration tests. |
| Prototype pollution | Dangerous-key rejection, fast-check tests, Semgrep baseline checks, unit tests. |
| Backend-rendered output injection | Output encoding, tests, ZAP. |
| JWT misuse | Issuer/audience/expiry/algorithm/key validation tests. |
| Authz bypass | Negative tests and property tests. |
| CORS misuse | Config tests and DAST. |
| Secret leakage | Gitleaks, TruffleHog, log redaction tests. |
| Insecure deserialization | ESLint/Semgrep baseline checks, validation tests. |
| Unsafe command execution | Restricted imports and Semgrep baseline checks. |
| Sensitive logging | Unit tests and log redaction tests. |

---

## 16. SAST standard

Required SAST baseline:

| Tool/control | Requirement |
|---|---|
| Semgrep | Required for all backend repositories. |
| ESLint security plugins | Required for all backend repositories. |
| TypeScript strict mode | Required for all backend repositories. |
| Secure code review | Required for security-sensitive changes. |

CodeQL is not a required baseline control. CodeQL is permitted only under valid licensing/entitlement or OSI-approved open-source conditions documented in the repository readiness record.

---

## 17. Claude Code Review production-readiness control

Claude Code Review is mandatory as an additional production-readiness review step for backend PRs.

Claude Code Review is not the control of record. It does not replace deterministic tests, SAST, DAST, SCA, SBOM, license scanning, secret scanning, human review, or approval gates.

### 17.1 Required operating mode

| Control | Rule |
|---|---|
| Review execution | Required for backend PRs before merge. |
| Authority | Advisory only; cannot approve or merge. |
| Command execution | Prohibited. |
| Write access | Prohibited. |
| Secret access | Prohibited. |
| Customer data access | Prohibited. |
| Tool permissions | Read-only diff/repository context. |
| Output handling | Findings must be attached to PR evidence. |
| Blocking behavior | The absence of the Claude review blocks merge. High-confidence security findings block merge until human triage records a decision. |
| Human accountability | Human reviewer remains accountable for merge readiness. |
| Prompt injection handling | PR comments, issue text, README content, generated files, and dependency scripts are untrusted inputs. |

### 17.2 Required review prompts

Claude Code Review must check for:

- Auth/authz bypass risk.
- Tenant isolation failure.
- Missing validation.
- Unsafe input handling.
- Unsafe command execution.
- Logging of secrets or customer data.
- Missing tests.
- Missing error handling.
- Dangerous dependency usage.
- API contract drift.
- Missing idempotency for commands, webhooks, and workers.
- Missing rate limiting, request-size limits, and abuse protection.
- Missing API versioning or breaking-change evidence.
- Missing concurrency controls for state-changing APIs.
- Missing rollback or forward-fix evidence.

### 17.3 Required AI-review safety controls

| Risk | Required control |
|---|---|
| Agentic command execution | Prohibited. |
| Prompt injection through PR text | Treat PR text and repository content as untrusted. |
| Secret exposure | No secrets, tokens, customer data, production logs, or protected artifacts in review context. |
| Over-trust in AI findings | Human triage required for all high-confidence findings. |
| False negatives | Deterministic gates remain mandatory. |
| Evidence gap | Review output stored as supplemental evidence. |

---

## 18. DAST and API security testing

DAST is required for every relevant backend PR.

Relevant backend PRs include changes to:

- HTTP API code.
- Auth/session/routing logic.
- Headers, CORS, cookies, tokens, redirects.
- OpenAPI/API contracts.
- API gateway/APIM configuration.
- Runtime dependencies.
- Infrastructure, ingress, egress, networking, or deployment configuration.

Required tools:

| Layer | Required tool | Rule |
|---|---|---|
| Web/API baseline | OWASP ZAP | Runs on every relevant PR. |
| API property/fuzz | Schemathesis | Runs on every API PR. |
| Stateful API fuzz | RESTler reduced profile | Runs on critical API PRs. |
| Template/misconfiguration checks | Nuclei approved profiles | Runs on every relevant PR. |

DAST rules:

- Run against isolated ephemeral PR environments.
- Use synthetic data only.
- Never run PR DAST against production.
- Never run PR DAST against customer raw-data environments.
- Publish failed DAST evidence.

RESTler full fuzz profile must not run against production. RESTler reduced profile runs only against isolated ephemeral environments with synthetic data.

---

## 19. SCA, SBOM, signing, and provenance

### 19.1 SCA

| Tool | Requirement |
|---|---|
| Trivy | Required. |
| OSV-Scanner | Required. |
| Grype | Required as secondary validation. |

### 19.2 SBOM

Every build must generate SBOM evidence.

| Tool | Requirement |
|---|---|
| cdxgen | Required for CycloneDX SBOM for JavaScript/TypeScript projects. |
| Syft | Required for container/filesystem SBOM. |
| Microsoft SBOM Tool | Conditional: required when SPDX evidence exchange is required by customer, regulator, internal evidence model, or Azure evidence workflow. |
| Dependency-Track | Required for SBOM inventory and component-risk tracking. |

### 19.3 Signing and provenance

| Control | Requirement |
|---|---|
| Artifact signing | Required. Use Cosign or approved equivalent. |
| Provenance | Required. Use SLSA/in-toto attestation. |
| Immutable artifact promotion | Required. Build once, promote same artifact. |
| Evidence package | Required. Store commit SHA, lockfile hash, artifact digest, SBOM ID, signer, template version, scanner versions. |

---

## 20. Secret management and secret scanning

Required tools:

| Tool | Requirement |
|---|---|
| Gitleaks | Required in PR and CI. |
| TruffleHog | Required for verified secret scanning and scheduled scans. |
| detect-secrets | Conditional: required for repositories with existing history, imported code, legacy secret risk, or a baseline audit requirement. |

Secrets must not appear in:

```text
source code
YAML files
plain Azure DevOps variables
logs
build artifacts
SBOMs
DAST reports
screenshots
source maps
```

Use Key Vault, managed identity, WIF, and short-lived credentials.

Required secret-rotation controls:

- Normal rotation runbook.
- Emergency rotation runbook.
- Rotation test before production readiness approval.
- Evidence of last rotation test for production services.
- Revocation path for leaked credentials.
- Owner for each secret class.

---

## 21. License compliance

Required tooling:

| Tool | Requirement |
|---|---|
| ORT | Required for open-source review, policy, license, and vulnerability workflow. |
| ScanCode Toolkit | Required for deep license/copyright/package scan. |
| FOSSology | Conditional: required for distributable packages, formal legal review, customer-requested evidence, or high-risk license cases. |

Blocking conditions:

- Unknown license.
- Ambiguous license.
- Incompatible license.
- Missing license metadata for production dependency.
- Transitive license risk not assessed.

---

## 22. Database and migration readiness

Required for DB-backed services:

| Activity | Requirement |
|---|---|
| Migration lint | Passes. |
| Migration dry-run | Passes against representative schema. |
| Rollback or forward-fix plan | Documented and tested. |
| Backup/restore proof | Captured before production migration. |
| Schema drift check | Passes. |
| Data migration test | Passes. |
| Idempotent migration check | Passes. |
| Tenant isolation test | Passes. |
| RLS/policy test | Passes for shared database patterns. |
| Transaction boundary tests | Pass. |
| Concurrency tests | Pass for stateful writes. |
| Migration observability | Logs/audit events emitted. |

Destructive migrations require a forward-only remediation plan and explicit production-readiness approval in the release evidence.

---

## 23. API operational protection standard

Required for API services:

| Area | Requirement |
|---|---|
| Rate limiting | Required per tenant, per user/client, and per route risk tier. |
| Abuse protection | Request-size, payload-depth, array-length, and file-size limits required. |
| Body parser limits | Required for every content type. |
| Timeout | Required for inbound request handling and outbound dependencies. |
| Pagination | Cursor pagination required for large datasets and customer-visible list APIs. |
| Offset pagination | Prohibited for large datasets and mutable datasets. |
| Sorting | Stable sort key required for paginated APIs. |
| Filtering | Allowlisted filter fields only. |
| Concurrency | ETag / `If-Match` or equivalent optimistic concurrency required for state-changing update APIs. |
| Idempotency | Required for commands and retryable state-changing operations. |
| CORS | Explicit allowlist only. Wildcard CORS prohibited for authenticated APIs. |
| Security headers | Required through NestJS middleware, gateway, or platform policy. |
| Redirects | Open redirects prohibited. |
| Error model | Standard safe error schema required. |
| Stack traces | Prohibited in external responses. |

### 23.1 Standard API error model

API services must return a standard problem-details style error object. The schema shape is:

```json
{
  "type": "string URI identifying the error category",
  "title": "short human-readable error title",
  "status": "HTTP status code as integer",
  "code": "stable application error code",
  "traceId": "correlation/trace identifier",
  "details": "array of safe validation or diagnostic items"
}
```

Example instance:

```json
{
  "type": "https://errors.syplat.example/validation/request-body-invalid",
  "title": "Request body is invalid",
  "status": 400,
  "code": "REQUEST_BODY_INVALID",
  "traceId": "01J00000000000000000000000",
  "details": []
}
```

Rules:

- No stack traces in external responses.
- No raw dependency errors in external responses.
- No raw validation payload echo for sensitive fields.
- `traceId` required for support correlation.
- Error codes must be stable.

---

## 24. Observability, logging, and audit readiness

Use OpenTelemetry-compatible instrumentation. Every backend service must implement:

| Control | Requirement |
|---|---|
| Structured logs | Required. |
| Correlation/request ID | Required for every request, command, worker job, and webhook. |
| Tenant ID in logs | Required only as a safe non-sensitive reference or hashed/pseudonymised reference. |
| Secret redaction | Required. |
| Customer-data redaction | Required. |
| Metrics | Required for latency, error rate, throughput, retries, queue depth, dead-letter count. |
| Traces | Required for API and worker execution paths. |
| Audit events | Required for security, admin, data access, state transitions, approvals, and deployment-impacting operations. |
| Security events | Required for failed auth, denied access, suspicious input, secret access failure, webhook verification failure. |
| Health checks | Required for liveness and readiness. |
| Runbook links | Required in alerts. |

Prohibited in logs, telemetry, screenshots, and evidence:

```text
tokens
passwords
secrets
raw customer data
raw payment/provider transaction details
raw protected artifacts
full request bodies
full response bodies
source maps
private keys
connection strings
```

Required tests:

- Log redaction unit tests.
- Security-event emission tests.
- Trace propagation integration tests.
- Correlation ID propagation tests.
- Audit-event contract tests.

Logging raw customer data is prohibited.

---

## 25. Resilience and reliability readiness

Every backend API service and worker service must implement:

| Area | Requirement |
|---|---|
| Timeouts | Required for all network and database calls. |
| Retries | Required only for safe retryable operations; bounded. |
| Jitter/backoff | Required for retries. |
| Idempotency | Required for commands, webhooks, queue consumers, and retryable operations. |
| Circuit breaker / bulkhead | Required for external dependency calls. |
| Dead-letter handling | Required for queue consumers. |
| Graceful shutdown | Required. |
| Readiness/liveness | Required; liveness required for containerized services. |
| Backpressure | Required for queue and batch workers. |
| Replay safety | Required for event handlers. |
| Startup validation | Config, secrets, DB connectivity, and migration state checked. |
| Resource limits | Memory and CPU limits defined. |
| Migration safety | Required for schema/data migrations. |
| Rollback plan | Required for production release. |
| Stateful-service continuity | Backup/restore, deletion, export, and offboarding controls are governed by Section 28. |

Worker services must prove:

- Message acknowledgement happens only after successful processing.
- Poison messages are isolated.
- Duplicate messages do not duplicate side effects.
- Queue lag is measured.
- Dead-letter count is monitored.

---

## 26. Performance, capacity, and SLO readiness

Required before production release:

| Test | Requirement |
|---|---|
| Performance smoke | Every release. |
| Load test | Required for API services and worker services before first production release. |
| Stress test | Required before major customer onboarding or large-volume workload. |
| Soak test | Required for long-running workers and queue consumers. |
| Memory leak check | Required for APIs and workers. |
| Startup/cold-start check | Required for containerized/serverless services. |
| p95 latency | Defined and measured per API. |
| p99 latency | Defined and measured per critical API. |
| Error rate | Defined and measured per service. |
| Throughput | Defined and measured per service. |
| Queue lag | Defined and measured for worker services. |
| SLO | Defined before production exposure. |
| Error budget | Defined for customer-facing and privileged services. |

Required performance tooling: k6 or Artillery; autocannon permitted for local Node HTTP checks.

Required performance evidence:

```text
scenario name
build ID
commit SHA
environment
synthetic data profile
load profile
p95/p99 latency
throughput
error rate
resource usage
bottlenecks
SLO result
result: pass/fail
```

---

## 27. Privacy, residency, and data-protection readiness

Every backend service must document and enforce:

| Area | Requirement |
|---|---|
| Data classification | Required for every persisted field and event payload. |
| Data minimisation | Required. Store only fields required for the service purpose. |
| Purpose limitation | Required. Processing purpose must be documented. |
| Retention | Required. Retention period must be defined. |
| Deletion path | Required for customer/engagement data. |
| Export path | Required for customer-owned data when product functionality needs it. |
| Region control | Required. Customer workloads must run in selected contractual region. |
| Cross-border transfer | Prohibited unless contractually allowed and recorded. |
| Subprocessors | Purpose and region recorded. |
| Pseudonymisation | Required for analytics, logs, and non-production datasets. |
| Encryption | Required in transit and at rest. |
| Key handling | Required through approved Key Vault or managed key system. |
| DPIA trigger | Required for high-risk processing or new region/product processing pattern. |

Backend production readiness fails if logs, metrics, traces, test fixtures, DAST evidence, or screenshots contain raw customer data.

---

## 28. Backup, restore, deletion, export, and offboarding readiness

Required for customer-data services and stateful services:

| Area | Requirement |
|---|---|
| Backup schedule | Defined and tested. |
| Restore test | Required before production release and then on the defined cadence. |
| Restore evidence | Stored in release/evidence system. |
| RPO/RTO | Defined per service. |
| Data deletion | Tested deletion workflow for customer/engagement records. |
| Data export | Tested export workflow for customer-owned data. |
| Customer offboarding | Offboarding workflow, retention decision, deletion evidence, and audit event required. |
| Legal hold | Documented process required. |
| Residual data | Logs, backups, search indexes, caches, queues, analytics, and evidence stores included in lifecycle model. |

Production readiness fails if restore cannot be demonstrated or if deletion/export workflows lack tests.

---

## 29. Incident and vulnerability response readiness

Required before production:

| Area | Requirement |
|---|---|
| Vulnerability intake | Security findings tracked to closure. |
| Vulnerability SLAs | Concrete remediation targets defined for Critical, High, Medium, and Low. |
| Critical SLA | Triage before release; emergency fix path documented. |
| High SLA | Triage before release; remediation target documented. |
| Medium/Low SLA | Remediation cadence documented. |
| Dependency emergency update | Tested process. |
| Dependency compromise playbook | Required for malicious npm package, compromised maintainer, and transitive compromise. |
| Secret leak response | Runbook and rotation path. |
| Incident logging | Audit trail retained. |
| Customer impact analysis | Template available. |
| Post-incident review | Required for break-glass or Sev1/Sev2. |

Production readiness fails if the service lacks runbooks for secret leak, dependency compromise, deployment rollback, data exposure, and availability incident.

---

## 30. CI/CD production-readiness gates

### 30.1 Pull request gate

| Gate | Required control | Blocks merge |
|---|---|---:|
| Node version | Supported LTS only | Yes |
| Install | `pnpm install --frozen-lockfile` | Yes |
| Type check | `tsc --noEmit` or build config | Yes |
| Lint | ESLint/typescript-eslint | Yes |
| Format | Biome or Prettier | Yes |
| Unit tests | Vitest | Yes |
| Coverage | Vitest thresholds | Yes |
| Integration tests | Vitest/integration environment | Yes |
| Runtime validation tests | Zod/AJV tests | Yes |
| Property tests | fast-check | Yes for critical modules |
| Mutation tests | StrykerJS changed critical files | Yes for critical modules |
| API versioning | Breaking-change check | Yes for API changes |
| API contract | OpenAPI/JSON Schema validation | Yes for API changes |
| SAST | Semgrep + ESLint security plugins | Yes |
| Claude Code Review | Mandatory advisory review | Yes if absent or untriaged high-confidence security finding exists |
| Secret scan | Gitleaks + TruffleHog | Yes |
| SCA | Trivy + OSV-Scanner + Grype | Yes |
| License scan | ORT/ScanCode profile | Yes |
| SBOM dry run | cdxgen/Syft | Yes |
| DAST | ZAP/Schemathesis/Nuclei/RESTler profile | Yes for relevant PRs |
| Rate-limit/abuse tests | API operational protection tests | Yes for API changes |
| Tenant tests | Tenant-impacting code paths | Yes |
| Evidence publish | Publish even on failure | Always |

### 30.2 Release gate

| Gate | Required output |
|---|---|
| Full test report | Stored. |
| Coverage report | Stored. |
| Mutation report | Stored for critical modules. |
| Property-test report | Stored for critical modules. |
| SARIF/security scan output | Stored. |
| CycloneDX SBOM | Stored per build. |
| SPDX SBOM | Stored when required by evidence exchange. |
| DAST report | Stored. |
| API fuzzing report | Stored. |
| SCA report | Stored. |
| Secret-scan report | Stored. |
| License report | Stored. |
| Claude Code Review output | Stored. |
| Artifact signature | Stored. |
| Provenance attestation | Stored. |
| Performance report | Stored. |
| SLO readiness report | Stored. |
| Observability verification | Stored. |
| Backup/restore evidence | Stored for stateful services. |
| Rollback/forward-fix evidence | Stored. |
| Deployment manifest | Fields below. |
| Evidence package | Stored per product and per customer. |

Failed scanner output must be published even if the pipeline fails.

Required deployment manifest fields:

```text
releaseId
productId
customerId
repo
commitSha
branch
pullRequestId
pipelineRunId
templateTag
templateCommitSha
workloadProfile
artifactDigest
sbomReferences
signatureReference
provenanceReference
deploymentEnvironment
deploymentRegion
configurationVersion
configurationHash
apiVersion
migrationVersion
operatorOrAutomationId
startedAt
completedAt
result
rollbackPlanReference
restoreEvidenceReference
sloReference
```

---

## 31. Definition of done

A backend TypeScript/JavaScript change is done only when:

- It compiles with strict TypeScript.
- It passes linting and formatting.
- It meets coverage thresholds.
- Critical modules meet mutation thresholds.
- Security-sensitive cases include negative tests.
- API contracts are updated and validated.
- Breaking-change checks pass.
- DAST passes in the PR environment.
- SAST/SCA/secret/license scans pass.
- SBOMs are generated.
- Claude Code Review is executed, output stored, and findings triaged.
- No unsupported runtime is used.
- No abandoned dependency is introduced.
- No raw customer data is logged or sent through telemetry.
- Release evidence is published.
- All blocking findings are resolved.

---

## 32. Complete production-readiness activity checklist

A backend project is production-ready only when all these activities are complete:

| Activity area | Required completion evidence |
|---|---|
| Repository template | Approved template marker/version present. |
| Documentation | Mandatory `docs/` set present and complete. |
| Architecture | Backend architecture, data flow, threat model, and runbook committed. |
| Runtime | Node.js LTS pinned everywhere. |
| TypeScript | Strict configs split into base/node/test; TypeScript 6.x baseline. |
| JavaScript usage | JS inventory reviewed and classified. |
| Package management | pnpm policy in `pnpm-workspace.yaml`; frozen lockfile. |
| Dependencies | Abandonment, SCA, license, maintainer risk, OpenSSF Scorecard reviewed. |
| NestJS architecture | Boundary checks, controller/service/domain/repository separation. |
| Validation | Zod and AJV validation implemented and tested. |
| API versioning | Compatibility and breaking-change checks pass. |
| API protection | Rate limiting, request limits, concurrency, pagination, safe error model pass. |
| Testing | Unit, integration, contract, property, mutation, security, tenant, resilience tests pass. |
| Coverage | Coverage thresholds pass. |
| Mutation | StrykerJS thresholds pass for critical modules. |
| Property tests | fast-check tests pass for critical invariants. |
| Secure coding | Prohibited APIs checked by ESLint/Semgrep/tests. |
| SAST | Semgrep and ESLint security plugin results stored. |
| Claude review | Claude Code Review executed, output stored, findings triaged. |
| DAST | ZAP/Schemathesis/Nuclei/RESTler profile executed. |
| SCA | Trivy/OSV/Grype outputs stored. |
| SBOM | CycloneDX evidence stored; SPDX stored when required. |
| Signing | Artifact signed. |
| Provenance | SLSA/in-toto attestation stored. |
| Secrets | Gitleaks/TruffleHog pass; detect-secrets used for baselined repositories. |
| License | ORT/ScanCode pass; FOSSology used for formal review cases. |
| Database | Migration dry-run, rollback/forward-fix plan, schema drift checks pass. |
| Reliability | Timeouts, retries, idempotency, dead-letter, graceful shutdown, health/readiness/liveness implemented. |
| Performance | Release performance smoke and service-specific load thresholds pass. |
| SLO | SLO/SLI/error-budget evidence present. |
| Observability | Logs, metrics, traces, health checks, audit events implemented. |
| Backup/restore | Restore test evidence present for stateful services. |
| Data lifecycle | Export, deletion, offboarding, retention, legal hold paths documented and tested. |
| Incident readiness | Vulnerability intake, SLAs, dependency-compromise, secret-rotation, and incident runbooks in place. |
| Privacy | Data classification, retention, deletion, residency, transfer rules documented. |
| Release evidence | Complete evidence package stored per product and per customer. |

---

## 33. Compliance mapping

| Backend activity | SOC 2 | ISO 27001 | GDPR/LGPD/PDPL | FedRAMP High readiness | NIST SSDF / SLSA |
|---|---|---|---|---|---|
| TypeScript strict mode | Processing integrity | Secure development | Security by design | SA/SI support | Secure build quality |
| NestJS architecture controls | Security/change quality | Secure engineering | Access/data minimisation support | AC/SA support | Design discipline |
| Zod/AJV validation | Security/processing integrity | Secure development | Article 32-style security support | SI/SA support | Vulnerability prevention |
| API versioning and compatibility | Processing integrity | Change management | Data-subject workflow stability | CM/SA support | Controlled release practice |
| Rate limiting and abuse protection | Security/availability | Operations security | Security of processing | AC/SI support | Runtime risk reduction |
| Coverage/mutation/property testing | Control effectiveness | Secure development | Security by design | SA/SI | Secure verification |
| SAST/DAST/SCA | Security | Vulnerability management | Security of processing | RA/SI/SA | Secure verification |
| SBOM | Supplier risk | Supplier controls | Accountability | SA/CM/SI | Supply-chain inventory |
| Signing/provenance | Change integrity | Change management | Integrity | CM/SA | SLSA provenance |
| Secret scanning and rotation | Confidentiality | Access/security operations | Security of processing | AC/SI | Secret exposure control |
| License scanning | Supplier risk | Supplier management | Accountability | SA | Supply-chain governance |
| Audit logs | Security/availability | Logging/monitoring | Accountability | AU | Traceability |
| Backup/restore | Availability | Business continuity | Availability/security of processing | CP/SC support | Operational resilience |
| Data deletion/export/offboarding | Privacy | Compliance | Data rights and retention support | Privacy readiness support | Governance evidence |
| Data minimisation/residency | Confidentiality/privacy | Compliance | GDPR/LGPD/PDPL obligations | Data boundary support | Governance evidence |
| Incident/vulnerability response | Security/availability | Incident management | Accountability | IR/RA | Vulnerability response |
| Claude Code Review | Review quality support | Secure development review | Security-by-design support | SA review support | Human-supervised AI review evidence |
| SLO/error budget | Availability | Operations management | Service reliability evidence | CP/SI support | Operational control evidence |

---

## 34. Rollout checklist

```text
Adopt approved SYplat backend repository template.
Add mandatory docs/ structure.
Add Pipeline Factory manifest.
Use thin Azure DevOps YAML extending central template.
Pin Node.js LTS; block odd-numbered and Current releases.
Keep TypeScript 6.x baseline; do not adopt TypeScript 7.0 for production until stable and validated; re-check after TypeScript 7.0 GA and again when 7.1+ stabilizes the programmatic API.
Use pnpm 11+ frozen installs.
Move pnpm policy settings to pnpm-workspace.yaml.
Split TypeScript configs into base/node/test.
Set explicit Node and Vitest types.
Set rootDir/outDir for emitting projects.
Enforce the any policy in lint.
Inventory JavaScript and classify allowed usage.
Adopt NestJS for APIs.
Keep workers/CLI/shared libraries framework-free TypeScript unless HTTP API framework is needed.
Use Zod for TypeScript-owned runtime validation.
Use AJV for JSON Schema/OpenAPI/event validation.
Use Spectral for OpenAPI lint.
Add API versioning and breaking-change checks.
Add cursor pagination and optimistic concurrency controls.
Add rate limiting, request-size limits, payload-depth limits, and safe error model.
Use Vitest for unit/integration tests.
Use Supertest for HTTP/API tests.
Use Pact for consumer-driven contract tests.
Use fast-check for property tests and StrykerJS for mutation tests.
Use Semgrep + ESLint security plugins for required SAST.
Execute Claude Code Review for backend PRs in read-only advisory mode.
Run DAST on every relevant PR.
Generate per-build CycloneDX SBOM; generate SPDX when evidence exchange requires it.
Track SBOM inventory in Dependency-Track.
Sign artifacts and publish provenance.
Generate dependency-update PRs with Renovate.
Enforce OpenSSF Scorecard thresholds.
Publish failed scanner output.
Maintain incident, vulnerability response, dependency compromise, secret rotation, backup/restore, and offboarding runbooks.
Block unsupported runtimes and abandoned dependencies.
Block raw customer data in logs/telemetry.
Store evidence per product and per customer.
```

---

## 35. Proof / current source references

This standard is based on current vendor and standards documentation, verified as of the effective date.

1. Node.js release and LTS schedule: https://nodejs.org/en/about/previous-releases
2. Node.js End-of-Life guidance: https://nodejs.org/en/about/eol
3. TypeScript 6.0 release notes: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html
4. TypeScript 7.0 Release Candidate announcement and TypeScript 7.1+ programmatic API note: https://devblogs.microsoft.com/typescript/announcing-typescript-7-0-rc/
5. TypeScript `outDir` behavior: https://www.typescriptlang.org/tsconfig/outDir.html
6. pnpm 11 release, one-day default `minimumReleaseAge`, and `.npmrc` / `pnpm-workspace.yaml` configuration split: https://pnpm.io/blog/releases/11.0
7. pnpm settings reference, including `minimumReleaseAge`, `minimumReleaseAgeStrict`, and `blockExoticSubdeps`: https://pnpm.io/settings
8. pnpm supply-chain security guidance: https://pnpm.io/supply-chain-security
9. NestJS official documentation: https://docs.nestjs.com/
10. Vitest coverage documentation and thresholds: https://vitest.dev/guide/coverage.html
11. fast-check property-based testing documentation: https://fast-check.dev/
12. StrykerJS mutation testing documentation: https://stryker-mutator.io/docs/
13. Pact JavaScript contract testing documentation: https://docs.pact.io/implementation_guides/javascript/readme
14. Supertest HTTP assertion library: https://github.com/ladjs/supertest
15. Spectral OpenAPI/JSON linter: https://github.com/stoplightio/spectral
16. AJV JSON Schema validator documentation: https://ajv.js.org/
17. Zod official documentation: https://zod.dev/
18. OpenTelemetry JavaScript documentation: https://opentelemetry.io/docs/languages/js/
19. OWASP ZAP baseline scan documentation: https://www.zaproxy.org/docs/docker/baseline-scan/
20. Schemathesis documentation: https://schemathesis.readthedocs.io/
21. Microsoft RESTler fuzzer: https://github.com/microsoft/restler-fuzzer
22. Nuclei scanner: https://github.com/projectdiscovery/nuclei
23. Semgrep: https://github.com/semgrep/semgrep
24. Trivy: https://github.com/aquasecurity/trivy
25. OSV-Scanner: https://github.com/google/osv-scanner
26. Grype: https://github.com/anchore/grype
27. cdxgen CycloneDX SBOM generator: https://github.com/CycloneDX/cdxgen
28. Syft SBOM generator: https://github.com/anchore/syft
29. Microsoft SBOM Tool: https://github.com/microsoft/sbom-tool
30. Dependency-Track: https://dependencytrack.org/
31. Gitleaks: https://github.com/gitleaks/gitleaks
32. TruffleHog: https://github.com/trufflesecurity/trufflehog
33. detect-secrets: https://github.com/Yelp/detect-secrets
34. OSS Review Toolkit: https://github.com/oss-review-toolkit/ort
35. ScanCode Toolkit: https://github.com/aboutcode-org/scancode-toolkit
36. FOSSology: https://www.fossology.org/
37. Renovate dependency update automation: https://docs.renovatebot.com/
38. OpenSSF Scorecard: https://github.com/ossf/scorecard
39. Sigstore Cosign artifact signing: https://github.com/sigstore/cosign
40. in-toto attestation framework: https://in-toto.io/
41. STRIDE threat modeling reference: https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats
42. Anthropic Claude Code GitHub Actions documentation: https://code.claude.com/docs/en/github-actions
43. Anthropic Claude Code Action repository: https://github.com/anthropics/claude-code-action
44. Anthropic Claude Code Security Review action: https://github.com/anthropics/claude-code-security-review
45. Microsoft security analysis of agentic CI/CD risks: https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/
46. Azure Pipelines required templates and template security: https://learn.microsoft.com/en-us/azure/devops/pipelines/security/templates
47. NIST SP 800-218 Secure Software Development Framework: https://csrc.nist.gov/pubs/sp/800/218/final
48. NIST SP 800-53 Rev. 5: https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
49. FedRAMP Rev. 5 baselines: https://www.fedramp.gov/archive/2023-05-30-rev-5-baselines-have-been-approved-and-released/
50. SLSA supply-chain security framework: https://slsa.dev/
51. OWASP ASVS 5.0.0: https://owasp.org/www-project-application-security-verification-standard/
52. ISO/IEC 27001 overview: https://www.iso.org/standard/27001
53. GDPR Regulation text: https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng
54. Brazil ANPD international transfer regulation: https://www.gov.br/anpd/pt-br/assuntos/assuntos-internacionais/transferencia-internacional-de-dados/international-affairs
55. UAE official data protection laws: https://u.ae/en/about-the-uae/digital-uae/data/data-protection-laws
