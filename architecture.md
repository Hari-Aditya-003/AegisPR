# AegisPR V1 — System architecture

| Field | Value |
| --- | --- |
| Reviewed baseline | [`db06ccc090c6c977968683152635daa14f7056f1`](https://github.com/Hari-Aditya-003/AegisPR/commit/db06ccc090c6c977968683152635daa14f7056f1) |
| Status | Repository architecture review and proposed V1 maintenance plan, awaiting owner approval |
| Scope | Trusted private PR verifier, generated tests, repair, local CLI and reproducible research evidence |
| Companion | [V1 decisions.md](decisions.md) |
| Complete product roadmap | [AegisPR V2](https://github.com/Hari-Aditya-003/AegisPR-V2-Apart-Research) |

## 1. Product scope and version relationship

V1 converts a review claim into an experiment on two Git commits. It ingests a public GitHub pull request, selects relevant source context, asks an explicitly configured Nemotron model for targeted tests, executes equivalent experiments on the base and head revisions, then records scoped findings and a proof card. It supports optional model-generated repair verification and a token-free local developer CLI.

V2 was derived from this exact baseline and contains its history and trusted verification profile. V2 introduces a separate safe evidence workspace, public curated fixtures, exact-SHA source review, signed receipts, provider routing and benchmark/GitHub App integration. V1 remains particularly valuable for the generated-test, isolated patch and developer CLI workflows. The recommended complete-product base is V2 with V1 verification logic integrated behind an independently isolated execution boundary. See the V2 [provenance record](https://github.com/Hari-Aditya-003/AegisPR-V2-Apart-Research/blob/6b41fb584f5b198ec9245b3d29b24ce462755296/PRIOR_WORK.md).

| Requirement | Current V1 capability | Improvement proposed for V1 |
| --- | --- | --- |
| PR identity and change context | Canonical HTTPS public GitHub URL, exact base/head commit fetch, file/profile detection and import-based impact graph | Persist complete coverage and input/tool versions; reject oversize work explicitly |
| AI-generated test | Nebius Nemotron structured hypotheses, assertion/output tests, bounded refinement | Retain contracts and compare oracle validity/repeat stability |
| Differential execution | Base/head in separate Docker worktrees and images; output differences get two confirmation reruns per side | Repeated confirmation for assertion failures and matched environments |
| Repair | Model patch validation, isolated application, existing/generated/build/lint checks, human-controlled patch export | Preserve immutable repair history and independently validate required checks |
| Developer CLI | `aegispr verify`, optional repeated Docker suite, `aegispr compare-gpu` | Maintain token-free deterministic compatibility |
| Reproducibility | Typed run, logs, exact commits, proof card, SQLite history and spending ledger | Durable job/attempt state, evidence digests and backups |
| Access | Single trusted private deployment access token and rate limits | Keep private network and trusted operator scope; use V2 individual identity for team product |
| Research | Twelve seeded cases and historical controlled-PR records | Repeat independent labeled cases when approved with measured budget |

The October 26 recorded Super-model controlled PR run generated an executable changed-function test, confirmed stable output change and ended `INCONCLUSIVE` on intent. V1 includes repair functionality, but the recorded controlled trial does not establish general model-generated repair success. The 12 synthetic cases are reproducible fixture coverage. [Historical controlled run](docs/live-pr-super-comparison-2026-10-26.md) · [Feature audit](docs/FEATURE_AUDIT.md) · [User journeys](docs/user-journeys.md).

## 2. Architecture and technology stack

```mermaid
flowchart LR
  User[Trusted developer / operator] --> UI[Next.js workspace]
  User --> CLI[Local CLI]
  Public[Public static guide] -->|handoff to private app| UI
  UI -->|authenticated REST and SSE| API[FastAPI orchestrator]
  API --> GH[GitHub REST and Git]
  API --> Rank[Private CUDA ranker or CPU]
  API --> Model[Nemotron via Nebius]
  API --> DB[(SQLite run history and budget ledger)]
  API --> Docker[Trusted host Docker daemon]
  Docker --> Base[Base image / sandbox]
  Docker --> Head[Head image / sandbox]
  Docker --> Repair[Isolated patch verification]
  CLI -->|optional opted-in suite| Docker
```

| Boundary | Existing stack | Responsibility |
| --- | --- | --- |
| UI | Next.js App Router, React, TypeScript, React Flow | PR submission, access code, timeline, impact graph, findings, proof card, repair result |
| Backend | Python 3.12, FastAPI, Pydantic, Uvicorn, httpx | GitHub ingestion, orchestration, policy, provider calls, result classification, persistence |
| Ranking | NumPy locally, optional CuPy CUDA worker | Deterministic hashed term-document cosine ranking, device metadata and CPU fallback |
| Model gateway | Nebius OpenAI-compatible Token Factory, Nemotron | Bounded structured hypotheses, tests, refinement, advisory intent votes and repair proposal |
| Execution | Git worktrees and controlled Docker CLI | Profile-specific image build and runtime tests, validated generated paths, bounded logs and cleanup |
| Database | SQLite WAL, typed JSON run records and separate integer micro-USD ledger | Durable local report history and credit reservation |
| Deployment | OCI/Docker Compose, trusted Linux/Dell/Tailscale installation, separate keyless judge stack | Operator-private app, optional GPU, public static guide with controlled evidence |
| CI | GitHub Actions, pytest, Vitest, Playwright, website tests | Contract/regression tests, dependency checks, controlled Docker acceptance |

Keep this stack for V1 maintenance because the actual product is a small trusted self-host tool and local CLI. PostgreSQL, individual OIDC and a separately isolated multi-tenant runner belong to the V2 production roadmap. Preserve interfaces so V1 verification and CLI components can be reused. Package baselines are in [backend requirements](backend/requirements.txt), [frontend lockfile](frontend/package-lock.json) and [current CI](.github/workflows/ci.yml).

## 3. Modular repository structure

```text
AegisPR/
├── backend/app/
│   ├── main.py                 # FastAPI entrypoint
│   ├── cli.py                  # token-free developer CLI
│   ├── config.py               # environment configuration
│   ├── agents/orchestrator.py  # workflow and stage states
│   ├── github/                 # URL parsing and metadata retrieval
│   ├── schemas/verification.py # typed report and test models
│   ├── services/               # Git, sandbox, model, ranker, stores and budget
│   ├── verification/           # differential, local, mutation and GPU comparison
│   └── evaluation/             # seeded dataset
├── backend/tests/
├── frontend/app/               # landing and verification report routes
├── frontend/components/        # proof, form, timeline and controls
├── frontend/lib/               # API bindings and typed models
├── frontend/tests/ and e2e/    # frontend acceptance
├── gpu-worker/                 # isolated lexical ranking service
├── demo-repositories/          # controlled fixture
├── evals/seeded-prs/            # 12 synthetic test cases
├── website/                    # static guide, demo and historical evidence
├── scripts/                    # trusted Dell, judge and acceptance operations
├── docker-compose.yml          # private trusted live profile
├── docker-compose.cpu.yml      # CPU override
├── docker-compose.judge.yml    # credential-free controlled execution profile
└── docs/                       # original technical documents and evidence
```

Use typed Pydantic contracts at the API boundary, repository and provider adapters for side effects, deterministic differential functions for verdicts and explicit workflow stages for orchestration. Future extraction should keep `VerificationRun`, CLI options and endpoint behavior compatible. Restrict privileged execution to the selected deployment profile.

## 4. Verification and repair workflow

1. Validate `https://github.com/{owner}/{repo}/pull/{number}` and fetch metadata, base/head SHAs, repository clone URL and change information. Clone/fetch only authorized canonical public GitHub sources.
2. Detect language/framework/package manager/test/build/lint commands. Current defaults cap changed files at 100, diff at 120,000 characters. Rank bounded changed-file context; record CPU/GPU backend and create import-neighborhood impact edges.
3. Build model plan with hypotheses and at most two bounded experiments. Validate test IDs, commands, new safe file paths and executable content. Model-free or unsupported scope yields analysis-only or skipped evidence as appropriate.
4. Create fresh base/head worktrees. Execute the same final generated test on exact commits. Base test failure permits up to two eligible, budgeted refinement attempts; retain refinement evidence. Record status, command context, source, exit code, output and duration for both sides.
5. Deterministically compare results. Output-mode `AEGISPR_OUTPUT=` JSON observations must match schema and counts. A detected output change requires two additional successful matching observations per side. Optional intent votes or root-cause explanation use bounded ledger and remain advisory. One changed Python line mutant may be evaluated under the existing mutation rules.
6. Persist run, findings, stage timing, impact graph, actual accelerator and accounting. `VERIFIED_WITHIN_SCOPE` communicates the evidence actually collected.
7. Authorized operator explicitly requests repair of reproduced regression. Generate a bounded unified patch, validate allowed paths and `git apply --check`, apply it to ephemeral head workspace, execute existing tests, generated tests, build and lint independently. Store patch and checks. Only complete required passing checks permit `FIX_VERIFIED`; failed/skipped required checks preserve regression state.

```mermaid
sequenceDiagram
  actor Reviewer
  participant A as Private API
  participant Git as GitHub/Git
  participant M as Nebius
  participant S as Docker sandbox
  participant DB as SQLite
  Reviewer->>A: POST verification URL
  A->>DB: Store QUEUED run
  A-->>Reviewer: 202 + run id
  A->>Git: Resolve and fetch exact commits
  A->>M: Bounded plan request (if configured)
  A->>S: Run identical validated test on base/head
  S-->>A: Execution evidence
  A->>DB: Save deterministic classification
  Reviewer->>A: Read evidence and SSE progress
  opt Reproduced regression and operator repair request
    Reviewer->>A: POST repair
    A->>M: Generate scoped patch
    A->>S: Validate and run required repair checks
    A->>DB: Save repair result
  end
```

| Evidence | Current V1 result |
| --- | --- |
| Assertion base pass / head fail | `REGRESSION` finding; run `REGRESSION_FOUND` |
| Assertion both fail | `PRE_EXISTING_FAILURE` |
| Assertion both pass | `NO_FAILURE_REPRODUCED` |
| Assertion base fail / head pass | `POSSIBLE_IMPROVEMENT` |
| Stable output difference | `BEHAVIOR_CHANGE`; overall `INCONCLUSIVE` absent a confirmed contract/regression |
| Missing proof, unstable output or incompatible result states | `INCONCLUSIVE` (or analysis-only when no executable plan/sandbox) |
| Workflow exception or unavailable environment | `ENVIRONMENT_ERROR` at run boundary; individual execution errors remain visible |
| All required repair checks pass | `FIX_VERIFIED` within the recorded scope |

The definitive behavior is in [orchestrator](backend/app/agents/orchestrator.py), [comparison](backend/app/verification/differential.py), [sandbox](backend/app/services/sandbox.py) and [verification schemas](backend/app/schemas/verification.py). The proposed maintenance gate extends confirmation to assertion-based regression outcomes and records exact environment/test hashes.

## 5. Database schema and data models

Existing single-operator persistence consists of two SQLite databases. `VerificationStore` writes a Pydantic JSON report atomically per update; `InferenceBudget` reserves attempts and estimated micro-USD under `BEGIN IMMEDIATE`. Preserve both volumes and the existing schema/IDs when adding migrations. [Store](backend/app/services/store.py) · [Ledger](backend/app/services/inference_budget.py).

| Database/table | Physical columns |
| --- | --- |
| `aegispr.sqlite3` / `verification_runs` | `id TEXT PRIMARY KEY`, `payload TEXT NOT NULL`, `updated_at TEXT NOT NULL` |
| `inference-budget.sqlite3` / `inference_costs` | `id TEXT PRIMARY KEY`, `run_id TEXT`, `stage TEXT`, `model TEXT`, `charge INTEGER`, `state TEXT`, input/output token integers, optional `fingerprint` and JSON `response` |

The `VerificationRun` JSON contains these logical entities and relations. The database currently embeds these records; the relationships are enforced by application schemas/workflow, with ledger and report in separate files.

| Entity | Identity and fields | Relationship |
| --- | --- | --- |
| VerificationRun | UUID, PR URL, evidence mode, status, timestamps, model, error | Parent of summary/profile, stages, findings, metrics and repair |
| PullRequestSummary | owner/repository/PR number, exact base/head commits, URL/refs, title/change counts | 1 summary per ingested run |
| RepositoryProfile | languages, framework, package manager, test/install/build/lint commands | 1 per analyzed run |
| VerificationStage | stage key, state, detail, timestamp | Many per run |
| Hypothesis | run-scoped ID, risk type, description, affected files, strategy | Many per run |
| GeneratedTest | run-scoped test ID, hypothesis ID, safe path, framework, test source, mode/command | Many hypotheses/tests per run; each test belongs to hypothesis |
| Finding | UUID, hypothesis/test ID, classification, severity, location, optional advisory intent/root cause/mutation info | Belongs to run and test |
| TestExecution | branch, commit, status, exit code, stdout/stderr, duration, environment | Base/head, confirmations, refinements, mutation and repair executions |
| RepairResult | finding ID, patch, status, summary, list of RepairCheck | At most one current repair per run |
| RepairCheck | name, command and TestExecution | Many per repair |
| VerificationMetrics | counts, actual accelerator, analysis/sandbox time, model usage and cost | 1 aggregate per run |
| InferenceCost | invocation ID, run ID, stage/model, reservation/charge/state, tokens and cached response | Many attempts per run; logical link across stores |

```mermaid
erDiagram
  VERIFICATION_RUN ||--o| PR_SUMMARY : pins
  VERIFICATION_RUN ||--o| REPOSITORY_PROFILE : detects
  VERIFICATION_RUN ||--o{ VERIFICATION_STAGE : tracks
  VERIFICATION_RUN ||--o{ HYPOTHESIS : contains
  HYPOTHESIS ||--o{ GENERATED_TEST : proposes
  GENERATED_TEST ||--o{ FINDING : yields
  FINDING ||--o{ TEST_EXECUTION : records
  FINDING ||--o| REPAIR_RESULT : targets
  REPAIR_RESULT ||--o{ REPAIR_CHECK : verifies
  VERIFICATION_RUN ||--|| VERIFICATION_METRICS : summarizes
  VERIFICATION_RUN ||--o{ INFERENCE_COST : accounts
```

**Proposed V1 maintenance schema additions** preserve the JSON report interface. Add versioned SQLite migrations for `verification_jobs(id,run_id,kind,request_digest,state,attempt,lease_expires_at,created_at,updated_at)`, `verification_events(run_id,seq,stage,state,detail,created_at)` with PK `(run_id,seq)`, and `evidence_revisions(id,run_id,revision,parent_digest,payload_digest,created_at,payload)` with unique `(run_id,revision)`. Index run update time and budget run/state/fingerprint. Store review + job + initial event atomically, recover expired leases, reconcile ambiguous model charges, and retain repair revisions. A local-only bounded worker can claim via SQLite write transaction; multi-user compatibility is V2's PostgreSQL migration. Export existing signed-unaware V1 records as historical data with original provenance. Never manufacture a missing original test/environment hash.

## 6. API contracts and integrations

The current API is `app.main:app`. All `/api/*` production routes require an operator bearer access code, with 401 on invalid token and 503 if missing configuration. `/health` is a bounded deployment health check. [API](backend/app/main.py) · [Frontend types](frontend/lib/types.ts).

| Method/path | Contract |
| --- | --- |
| `GET /health` | Deployment/GPU/sandbox/model configuration and degraded state |
| `POST /api/verifications` | `{pull_request_url,focus?,test_command?}` → 202 `VerificationRun`; 5/minute current rate limit |
| `GET /api/verifications?limit=20` | Recent typed runs, bounded 1–100 |
| `GET /api/verifications/{run_id}` | Full run or 404 |
| `GET /api/verifications/{run_id}/events` | Server-sent `verification` JSON snapshots; one-second polling and terminal stop |
| `GET /api/verifications/{run_id}/findings` | Typed findings with paired execution data |
| `GET /api/verifications/{run_id}/impact` | `{nodes,edges}` impact graph |
| `POST /api/verifications/{run_id}/repair` | `{finding_id?,instructions?}` → 202 run; invalid state 409, 2/minute |
| `GET /api/budget` | App-estimated spend, token/attempt/cache totals and configured caps |

```json
{"pull_request_url":"https://github.com/example-org/example-repo/pull/42","focus":"Changed behavior of the pricing function"}
```

Retain these contracts. Proposed additive `job_id`, `job_state`, event sequence and idempotency key support durable local resume while keeping legacy `status`. Require review and repair jobs to reserve a capacity slot and enforce deadlines. Stream compact state updates from persisted events and allow authenticated snapshot reload after reconnect. Keep private routes on private ingress.

| External dependency | Purpose and controls |
| --- | --- |
| GitHub REST/Git | Canonical public PR, exact commit fetch, HTTPS-only bounded subprocess environment; optional read token |
| Nebius Token Factory | Configured Nemotron; default Lightning and optional four-model intent ensemble. server key, bounded contexts, priced admission and no automated paid retries |
| GPU worker `/rank`, `/health` | Bounded lexical ranking via private token on internal network, fallback to NumPy CPU |
| Docker engine / registries and package mirrors | Trusted build of approved Python/Node profiles; runtime network disabled; use digest/lockfile validation, build quotas and restricted egress in future |
| Tailscale / private deployment | Trusted operator access to local/Dell host; use TLS/private network and protected credentials |
| GitHub Actions / Pages | Keyless CI, static guide, controlled evidence and demo |

Current V1 budget defaults USD 20 total, USD 0.25 per run, five provider attempts, zero automatic SDK retry, 45-second provider timeout. Reserve before sends, allow only priced models, cache exact inputs and retain uncertain charges. No new paid experiment is authorized by this document. [Budget policy](docs/model-budget.md).

## 7. Security, reliability and performance

The V1 orchestrator has host-equivalent Docker socket authority in its trusted deployment. Runtime containers omit the socket/credentials and networking, use non-root and restricted resources. Build-time dependency resolution has network access and may execute dependency code. Consequently all live PR/build operation remains restricted to trusted operators and trusted-to-build repositories. Keep static public website separate. [Security model](docs/security.md).

| Concern | Current protection / proposed V1 gate |
| --- | --- |
| Auth | Separate server-side access token, constant-time comparison, exact CORS, no browser model key; keep private firewall/Tailscale/TLS and rotate code. Individual identity for multi-user product belongs to V2. |
| Prompt/command injection | Treat source/model output as untrusted, validated paths/no-follow writes, controlled commands, strict schema, bounded logs and no automatic write-back. Review secret redaction before provider calls. |
| Host escape | Runtime network disabled, caps dropped, resource/timeout limits and cleanup. Dedicated trusted host, restricted build mirroring and stronger VM isolation are required for general multi-user execution in V2. |
| Unbounded PR/clone | Validate host and paths, exact SHA, file/diff/output caps. Add clone/disk/time quotas and explicit coverage limitation. |
| Job restart and contention | Current background task and mutable run snapshots can leave queued/running work interrupted. Add durable local lease, job limits and append-only evidence updates. |
| Cost | Atomic reservation, capped attempts, uncertain charge retention and exact cache. Reconcile provider ledger and avoid duplicate paid sends on job recovery. |
| Availability | CPU ranker fallback, environment/error/analysis-only outcomes, bounded dependency and subprocess timeouts. Keep single-host mode documented, backup and restore both DBs before deployment. |
| Reproducibility | Pin source commits, test plan, dependency locks/image digest, tool versions and stage evidence. Add explicit receipt/evidence digest export for cross-version integration. |

Proposed starting maintenance objectives are one active trusted execution job per host, bounded queue of 10, metadata reads p95 under 500 ms on the actual local installation, admission p95 under one second, daily consistent backups and tested restoration of data/budget. Runtime default 300 seconds per sandbox, 2 GiB RAM, 2 CPUs. Benchmark before raising throughput. Optimize dependency image cache and repository reuse only with immutable matching inputs and safe isolation. Review latency depends on real GitHub/model/build workloads. These are proposed test targets rather than measured service guarantees.

## 8. Deployment and CI/CD

| Profile | Current deployment | Purpose |
| --- | --- | --- |
| Trusted developer CLI | Install editable backend locally, `aegispr verify --repo ... --base ...`; optional `--docker-tests` only trusted source | No provider cost, inspect committed changes and optional test/performance checks |
| Trusted private app | `docker-compose.yml`, backend/frontend/GPU worker, private tokens and persistent `aegis-data`/workspace volumes | Live model-generated review and repair on authorized trusted host |
| CPU profile | `docker-compose.cpu.yml` override | Explicit fallback without NVIDIA runtime |
| Keyless controlled judge | `docker-compose.judge.yml`, loopback ports, fixed Python/Node examples and manual repair | Reproducible controlled Docker evidence with zero paid model calls |
| Static website | `website/dist`, Pages workflow | Public guide, illustration and read-only dated evidence |

Maintain server-side `NEBIUS_API_KEY`, `API_ACCESS_TOKEN`, `GPU_WORKER_TOKEN`, optional `GITHUB_TOKEN` and separate data volumes. Use restricted secret/backup storage, image and package pinning, scoped deploy access and smoke health. [Runbook](docs/RUNBOOK.md) · [Judge build](docs/judge-test-build.md).

Existing CI runs pytest, Vitest, TypeScript and production build, Playwright, GPU-worker CPU tests, CLI Docker acceptance, secret/dependency scans and a keyless full-stack judge build. Add SQLite migration/recovery tests, bounded local queue tests, assertion flakiness/matched environment, schema compatibility and evidence revision checks. CI remains keyless for ordinary PRs. Optional live model/GPU/real PR research tests require protected environment and approved spend. After successful release tests, pin the exact commit/image manifests and retain existing DB/ledger/backups. Restore previous tested compatible image/configuration if deployment health fails.

## 9. Version-specific roadmap and risk review

| Priority | V1-specific risk | Proposed action / acceptance |
| --- | --- | --- |
| Critical | Docker socket and build-time code on trusted host | Keep private; never expose untrusted multi-user builds; use V2's future standalone hardened runner for broader execution. |
| High | Shared owner code and background task state | Maintain private profile, durable local queue/recovery and single-operator quotas. |
| High | Assertion regression may be flaky; output confirmation limited by contract | Repeat equivalent base/head checks and retain uncertainty; independent contract and human intent review. |
| High | Model repair may be unsupported or incomplete | Keep explicit operator approval, bounded patch scope and mandatory repair check evidence. |
| High | Split JSON run/ledger stores and overwritten repair | Versioned import/revisions, backups, transaction-safe admission and accounting reconciliation. |
| Medium | GitHub/rank/model availability, build time and dependency pressure | Bounded retries/read work, CPU degradation, no automatic paid send retry, controlled caching/quotas. |
| Medium | Seeded evidence/controlled PR overgeneralization | Versioned independent research benchmark, record false positives, abstentions, time/cost and negative outcomes. |

Recommended sequence after approval: reproduce current keyless V1 acceptance, add local job/receipt lineage safeguards where needed, harden trusted deployment, preserve CLI/generated-test/repair contracts, then integrate reusable verifier/domain components into V2's gated general executor workflow. V2 receives the shared multi-user production architecture. V1 remains the reproducible private baseline and source of the stronger executable verification workflow.

This review is based on source and historical documentation at the stated revision. No new runtime, paid provider call, deployment or test result was executed as part of this architecture review. All proposed maintenance changes await approval in [decisions.md](decisions.md).
