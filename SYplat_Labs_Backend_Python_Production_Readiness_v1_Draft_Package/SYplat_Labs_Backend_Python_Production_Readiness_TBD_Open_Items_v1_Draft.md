# SYplat Labs Backend Python Production Readiness TBD/Open Items v1

**Status:** Draft  
**Effective date:** 2026-07-03  
**Applies to:** Python backend production-readiness topics intentionally left open for this standard version.  
**Relationship to main standard:** This file is separate from `SYplat_Labs_Backend_Python_Production_Readiness_Standard_v5_Draft.md`.

---

## 1. Purpose

This file records Python production-readiness decisions that were intentionally left TBD/open for this version. These items must not be silently filled in by individual repositories or local teams. They require future SYplat standard-level decisions.

The presence of TBD/open items does not weaken any finalized mandatory control in the main Python standard.

---

## 2. Open runtime/container/ACA posture decisions

| ID | Open item | Status | Notes |
|---|---|---|---|
| PY-TBD-001 | Python container image final baseline | TBD/open | Do not force a final base-image choice in this version. |
| PY-TBD-002 | Azure Container Apps runtime posture | TBD/open | Deployment runtime shape remains open. |
| PY-TBD-003 | ACA probes | TBD/open | Probe implementation details remain open. Health/readiness behavior remains mandatory. |
| PY-TBD-004 | ACA scaling configuration | TBD/open | Scaling thresholds, KEDA/scaler details, and replica posture remain open. |
| PY-TBD-005 | Dapr posture | TBD/open | Dapr usage is not required or prohibited by this version. |
| PY-TBD-006 | ACA ingress / revision / traffic splitting | TBD/open | Do not force ingress/revision/traffic-splitting posture in this version. |
| PY-TBD-007 | Process model | TBD/open | Worker/process model details remain open. |
| PY-TBD-008 | CPU / memory / replica sizing | TBD/open | Sizing defaults remain open; load/performance evidence remains mandatory. |
| PY-TBD-009 | Deployment runtime-shape decisions | TBD/open | Related deployment runtime shape choices remain open. |
| PY-TBD-010 | FIPS 140-validated cryptographic module posture for FedRAMP-scoped deployments | TBD/open | Decide whether Python runtime images, OpenSSL linkage, cryptography wheels, base images, and deployment environments must use FIPS 140-2/140-3 validated cryptographic modules for FedRAMP-scoped deployments. This interacts with container image baseline, base-image selection, Azure environment posture, and customer-specific federal deployment scope. |
| PY-TBD-011 | Runtime AI/LLM/agent usage controls | TBD/open | Prompt/data boundaries, model-output safety, agent tool-call governance, retrieval safety, runtime model/provider governance, AI interaction evidence, and tenant/customer-data protection for Python services that call LLMs, agents, embedding models, rerankers, OCR/model APIs, or AI workflows. Intentionally open for this version. Must be resolved before any Python service embeds runtime LLM/agent behavior in a production path. |

---

## 3. Controls not weakened by TBD/open status

The following finalized controls remain mandatory even while runtime/container/ACA posture is open:

| Control | Remains mandatory? |
|---|---:|
| Python 3.13 baseline, with scoped Python 3.12 legacy-exception governance where applicable | Yes |
| uv-managed project and locked build | Yes |
| committed `uv.lock` | Yes |
| no embedded secrets | Yes |
| startup configuration validation | Yes |
| safe runtime configuration | Yes |
| SBOM generation | Yes |
| SCA scanning | Yes |
| secret scanning | Yes |
| license scanning | Yes |
| artifact signing where packaged/deployed | Yes |
| provenance where packaged/deployed | Yes |
| image scanning where container images are produced | Yes |
| hardened runtime posture where applicable | Yes |
| FedRAMP/FIPS posture remains unresolved but must not be claimed complete until resolved | Yes |
| APIM/backend alignment where HTTP APIs are exposed | Yes |
| health/readiness behavior | Yes |
| post-deployment verification | Yes |
| runtime AI/LLM/agent controls must be resolved before production runtime LLM/agent behavior | Yes |
| release evidence package | Yes |
| SYplat CI/CD Pipeline Factory enforcement | Yes |

---

## 4. Repository behavior while items are open

Repositories must not invent weaker local standards for open items.

Allowed:

- Use a service-specific runtime configuration where required, if it does not weaken mandatory controls.
- Document local runtime assumptions in ADRs and release evidence.
- Be stricter than the eventual standard, provided the stricter choice is compatible with Pipeline Factory and security controls.

Prohibited:

- Treating open runtime/container decisions as permission to skip image scanning, SBOM, startup validation, health/readiness, secrets controls, post-deployment verification, or release evidence.
- Hard-coding runtime settings without documentation and evidence.
- Committing secrets or environment-specific production config.
- Using local runtime choices to bypass Pipeline Factory.
- Claiming production readiness because an item is TBD/open while related mandatory controls are missing.

---

## 5. Future resolution process

When SYplat resolves these TBD/open items, the standard update must include:

1. new versioned standard document,
2. changelog entry,
3. decision rationale,
4. workload applicability,
5. required implementation posture,
6. prohibited patterns,
7. required tests,
8. required CI/CD evidence,
9. migration/remediation guidance for existing repos,
10. Pipeline Factory compatibility update,
11. conformance scorecard update.

Repositories must then update their conformance scorecards from `TBD_OPEN_FOR_THIS_VERSION` to the new applicable status.

---

## 6. TBD/open conformance status

Use this conformance status for open items:

```json
{
  "control_id": "PY-TBD-001",
  "status": "TBD_OPEN_FOR_THIS_VERSION",
  "reason": "Runtime/container/ACA baseline intentionally left open in Python standard v5 draft.",
  "evidence_ref": "SYplat_Labs_Backend_Python_Production_Readiness_TBD_Open_Items_v5_Draft.md"
}
```

This status is valid only for the listed TBD/open items and must not be used for mandatory finalized controls.

---

## 7. Changelog

| Version | Date | Change |
|---|---:|---|
| v1 Draft | 2026-07-03 | Initial TBD/open-items file generated for Python runtime/container/ACA posture decisions intentionally left open. |

