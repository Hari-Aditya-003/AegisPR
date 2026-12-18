# AegisPR V1 — Architecture decision records

**Status:** Proposed for owner approval. Reviewed source baseline `db06ccc090c6c977968683152635daa14f7056f1`. Companion [architecture.md](architecture.md).

These decisions concern the original V1 trusted-operator application and token-free developer CLI. The complete-product production plan is maintained in [AegisPR V2](https://github.com/Hari-Aditya-003/AegisPR-V2-Apart-Research). Each decision below is proposed; keep existing V1 evidence and source history available for reproducibility.

## ADR-V1-001 — Preserve V1 as a trusted executable verification baseline

**Context.** V1 implements generated tests, base/head execution, output confirmation, model-proposed repairs, proof and pre-push CLI. V2 inherits the V1 history and adds a distinct safe workspace.

**Decision.** Retain the original Git repository and V1 entrypoints. Make V2 the main product development base after approval, and reuse V1 verifier, test/repair and CLI logic in V2's isolated general execution profile.

**Alternatives and consequence.** Rewriting V1 or merging duplicate trees risks loss of working functionality and research provenance. Preserve the V1 read/write scope and compatibility fixtures; record future contributions separately. [Architecture §1](architecture.md#1-product-scope-and-version-relationship).

## ADR-V1-002 — Retain the Python/Next.js trusted-host stack

**Context.** V1 already has FastAPI/Pydantic orchestration, Next.js/React proof UI, NumPy/CuPy lexical ranking, Docker and a local SQLite report/ledger.

**Decision.** Preserve current technologies and domain contracts. Extract reusable verification logic through typed adapters where required. Supported dependency upgrades must pass existing tests. Keep CPU fallback and CLI functional.

**Alternatives and consequence.** A microservice split or a rewrite adds unnecessary operating overhead for the trusted local deployment. V2 provides the team-oriented PostgreSQL/job and individual authentication roadmap. [Architecture §§2–3](architecture.md#2-architecture-and-technology-stack).

## ADR-V1-003 — Deterministic evidence and repeated regression verification

**Context.** Assertion base/head results and stable output-mode observations are the V1 evidence paths. Model intent votes remain advisory, and only output changes currently receive two confirmation reruns per side.

**Decision.** Preserve the V1 comparison/status semantics and the evidence scope. Propose equivalent repeated assertion confirmation and explicit contract/environment validation before claiming a newly reproduced regression. Retain bounded mutation screening and output confirmation evidence. Human review adjudicates intent where the contract is uncertain.

**Alternatives and consequence.** Using model opinion alone would weaken the product's evidence semantics. Add repeated stable, flaky and error/skip cases to acceptance tests; measure overhead. [Architecture §4](architecture.md#4-verification-and-repair-workflow).

## ADR-V1-004 — Keep generated repair explicit and isolated

**Context.** V1 supports a generated repair for a reproduced regression, with bounded patch validation and separate repair checks in an ephemeral head checkout.

**Decision.** Preserve explicit operator request, safe path/command policy, patch check/application in isolated workspace and required suite/generated/build/lint checks. Retain repair evidence and allow human-controlled patch export. Require complete passing evidence for `FIX_VERIFIED` within scope.

**Alternatives and consequence.** Applying patches directly to a user's working tree or remote branch would increase risk and reduce reproducibility. Use immutable repair lineage, regression fixtures and preserve failed/skipped checks. [Architecture §4](architecture.md#4-verification-and-repair-workflow).

## ADR-V1-005 — SQLite compatibility and durable local workflow

**Context.** V1 report and budget stores use SQLite WAL; current API starts in-process background tasks and updates JSON run state. The trusted operator workflow needs restart recovery and local portability.

**Decision.** Retain existing SQLite schemas and run JSON contracts, add versioned jobs/events/evidence revisions and bounded single-operator concurrency. Transactionally admit local jobs, recover expired leases, reconcile ambiguous spend, retain immutable historical reports and back up both database files consistently.

**Alternatives and consequence.** PostgreSQL is appropriate for V2's multi-user foundation. For V1 a required external DB would reduce local CLI/self-host simplicity. Verify schema migration, restart recovery and report/ledger totals. [Architecture §5](architecture.md#5-database-schema-and-data-models).

## ADR-V1-006 — Private deployment access and execution boundary

**Context.** Existing Docker socket authority is privileged, build-time dependencies can execute code and V1 uses a single owner token.

**Decision.** Maintain a trusted-private profile, exact-origin access, protected server secrets and private network. Use explicit build trust, bounded subprocess/runtime policies, no guest credentials/socket/runtime egress. Preserve static public demonstration and isolated keyless judge profile. Broader arbitrary code execution and organization-level auth require the V2 hardened runner and access design.

**Alternatives and consequence.** Public multi-tenant access to V1's privileged orchestrator would expose the trusted host. Add local quotas/build-disk boundaries and containment checks; release gates should keep broader execution disabled until the V2 independent boundary is verified. [Architecture §7](architecture.md#7-security-reliability-and-performance) · [Security](docs/security.md).

## ADR-V1-007 — Keep V1 model routes and credit controls explicit

**Context.** V1 uses Nebius Nemotron with a model-free fallback, optional configured cross-model intent votes and a persistent budget ledger. Historical provider experiments have limited scope.

**Decision.** Retain default Lightning candidate and configured alternatives with current USD 20 lifetime development estimate, USD 0.25 per run and five-attempt caps, conservative reservations and zero automatic paid retries. Verify pricing and consent before additional live work; preserve model-free CLI/judge behavior. Model choice requires controlled measured quality and cost, rather than assuming the recorded Super trial generalizes.

**Alternatives and consequence.** Automatic fallback or unbounded model ensembles can exhaust budget. Test concurrent reservations, missing usage, malformed output and cache fingerprints. [Architecture §6](architecture.md#6-api-contracts-and-integrations) · [Model budget](docs/model-budget.md).

## ADR-V1-008 — Preserve REST, SSE and token-free CLI compatibility

**Context.** Browser proof UI and local developer workflow depend on the existing `VerificationRun` schema, `/api/verifications` paths and CLI options.

**Decision.** Keep the existing REST routes and SSE JSON snapshot behavior while introducing additive jobs/event IDs and explicit error states. Retain `aegispr verify`, optional trusted `--docker-tests`, and `aegispr compare-gpu` bounded artifact comparisons. Keep V1 API private and separate from the V2 public safe workspace.

**Alternatives and consequence.** A breaking API rewrite would disrupt existing reports and CLI users. Protect current contract tests and add restart/idempotency checks. [Architecture §6](architecture.md#6-api-contracts-and-integrations).

## ADR-V1-009 — Controlled release and research validation

**Context.** V1 has CI, public static evidence, keyless judge stack, seeded cases and controlled historical runs. These establish scoped functionality but are not independent real-PR accuracy measurements.

**Decision.** Extend existing regression and deployment tests with durability, security, repeated assertion and evidence lineage cases. Keep ordinary CI keyless and pinned. Approve any real-PR research spend separately, with independent labels, exact SHAs, raw outcomes, false alarms, abstention, latency and cost. Preserve historical evidence and attribution.

**Alternatives and consequence.** Expanding the product on synthetic results or connectivity alone could overstate capabilities. Record actual evidence before broader claims. [Architecture §§8–9](architecture.md#8-deployment-and-cicd).

## Owner approval

| Review item | Status |
| --- | --- |
| V1 trusted-private scope and preservation of original code/history | Pending |
| Recommended V2 main development base with gated integration of V1 execution/repair | Pending |
| V1 local durability, repetition and evidence improvements | Pending |
| Private deployment security, model limits and research validation | Pending |

No implementation or paid research is approved by these records. Record the owner decision and date before starting the maintenance plan.
