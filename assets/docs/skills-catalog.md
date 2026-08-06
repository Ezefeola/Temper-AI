# TemperAI Skills Catalog

> Human-readable catalog for the current supported FRIDAY-centered model.
> Scope: active skills referenced by supported agent contracts.

## Workflow — FRIDAY

| Skill | Description |
|---|---|
| `friday-state-schema` | State schema, resume safety, and shared delegation rules for FRIDAY |
| `friday-prompt-excellence` | Prompt construction and recovery guidance for FRIDAY |
| `friday-discovery-communication` | FRIDAY ↔ discovery scope-approval loop contract |
| `friday-analyst-communication` | FRIDAY ↔ analyst loop contract |
| `friday-architect-communication` | FRIDAY ↔ architect loop contract |
| `friday-implementation-delegation` | FRIDAY ↔ implementation-agent delegation contract, including the direct-action close-out (the spec-debt question) |
| `friday-work-status` | What FRIDAY reads and reports when asked how the work is going |

## Discovery

| Skill | Description |
|---|---|
| `code-discovery` | Brownfield reverse-engineering: scope proposal, coverage checklist, AS-IS extraction with evidence, and artifact formats |

## Analyst

| Skill | Description |
|---|---|
| `functional-analysis` | Functional requirements analysis |
| `analyst-reasoning` | Internal self-questioning for better analysis |
| `analyst-report-formats` | Structured analyst report formats |
| `analyst-prd-template` | PRD generation template |
| `feature-decomposition` | Feature (module) decomposition from the approved PRD |
| `spec-generator` | User-story/spec generation, grouped under Features |
| `spec-delta` | Change proposal: a `DELTA.md` next to each affected artifact, the reconciliation question, and the approval stop |
| `spec-delta-apply` | Applies an approved change: merges the delta, records rationale in `HISTORY.md`, resolves affected tasks to `stale` or `obsolete` |
| `elicitation-log` | Durable log of the elicitation conversation — gaps and ambiguities, and the batch cycle that fills it (shared with the orchestrator) |

## Architect

| Skill | Description |
|---|---|
| `architect-design-workflow` | Mode A (Architectural Design) workflow — PRD analysis through document generation |
| `architect-problem-solving-workflow` | Mode B (Problem Solving) workflow — problem analysis through architectural plan |
| `architect-exploration-workflow` | Mode C (Exploration) workflow — technical conversation without stakes: no artifacts, no decisions, disposable closing summary |
| `architect-document-update-workflow` | Mode D (Document Update) workflow — reconciling the PRD-derived documents with a PRD that moved: re-derives, never re-decides |
| `architect-proposal-formats` | Structured architecture proposal and clarification formats |
| `architect-document-templates` | Templates for generated architecture and config documents |

## Backend

All .NET backend skills live under the `backend/dotnet/` technology root.
Architecture and shared skills are grouped under `backend/dotnet/`; the EF Core
data-access leaves are grouped under `backend/dotnet/orms/ef-core/`.

### `backend/dotnet/` — language, API, domain

| Skill (source path) | Description |
|---|---|
| `backend/dotnet/csharp` | Universal C# / .NET 10 conventions |
| `backend/dotnet/api` | ASP.NET Core API conventions |
| `backend/dotnet/api-docs/scalar` | Scalar API documentation provider rules |
| `backend/dotnet/api-docs/swagger` | Swagger API documentation provider rules |
| `backend/dotnet/ddd` | DDD rules for domain entities and aggregates |
| `backend/dotnet/linq` | LINQ rules |

### `backend/dotnet/architecture/` — architecture patterns

| Skill (source path) | Description |
|---|---|
| `backend/dotnet/architecture/clean` | Clean Architecture rules |
| `backend/dotnet/architecture/hexagonal` | Hexagonal Architecture rules |
| `backend/dotnet/architecture/vertical-slice` | Vertical Slice Architecture rules |
| `backend/dotnet/architecture/onion` | Onion Architecture rules |

### `backend/dotnet/shared/` — cross-cutting backend rules

| Skill (source path) | Description |
|---|---|
| `backend/dotnet/shared/dto-conventions` | DTO conventions |
| `backend/dotnet/shared/result-pattern` | `Result<T>` pattern |
| `backend/dotnet/shared/use-case-patterns` | Use-case conventions |
| `backend/dotnet/shared/solid-clean-code` | SOLID and clean code rules |
| `backend/dotnet/shared/backend-config-maintenance` | Keeps backend-config.md Dependencies in sync from the real .csproj |

### `backend/dotnet/orms/ef-core/` — EF Core data access

| Skill (source path) | Description |
|---|---|
| `backend/dotnet/orms/ef-core/entity-configuration` | EF Core entity configuration rules |
| `backend/dotnet/orms/ef-core/dbcontext-setup` | DbContext setup and registration rules |
| `backend/dotnet/orms/ef-core/query-best-practices` | EF Core query best practices, performance, and tricks — load whenever writing EF Core queries |
| `backend/dotnet/orms/ef-core/dbcontext-usage` | Using AppDbContext directly in use cases (Direct DbContext pattern) |
| `backend/dotnet/orms/ef-core/repository-pattern` | Repository + UnitOfWork rules (optional pattern) |
| `backend/dotnet/orms/ef-core/repository-usage` | Using existing repositories + UnitOfWork (optional pattern) |
| `backend/dotnet/orms/ef-core/bulk-operations` | Bulk insert and batch operation guidance |

### Domain language

| Skill (source path) | Description |
|---|---|
| `ddd/ubiquitous-language` | Ubiquitous language understanding |
| `ddd/documents` | Templates and rules for `DDD-Vocabulary.md`, `domain-model.md`, and `system-architecture.md` — loaded by `temper-architect` when generating them |

## Frontend

| Skill | Description |
|---|---|
| `blazor` | Blazor WebAssembly standards |
| `blazor-server` | Blazor Server standards |
| `mudblazor` | MudBlazor standards |
| `tailwind` | Tailwind styling standards |
| `bunit` | Blazor component testing |
| `angular` | Angular standards |
| `angular-material` | Angular Material standards |
| `scss` | SCSS standards |

## Tasking and workflow

| Skill | Description |
|---|---|
| `criterion-format` | Canonical `### Criterion:` block — its identifier, its statement, its `Happy` / `Edge` / `Error` scenarios, and the user-approval checkbox each scenario carries |
| `setup-tasks` | Foundational setup-task generation for new projects |
| `bug-refactor-items` | `BUG.md` and `REFACTOR.md` format, and the triage that decides whether a bug declares a criterion |
| `task-lifecycle` | Canonical task status flow and readiness/completion procedures for implementation agents |
| `plan-integrity` | Canonical integrity checklist for the `Plan/` tree: FRIDAY's Level 1 INDEX check, temper-tasks' Phase 6 self-verify, and the full read-only audit |
| `code-spec-audit` | On-demand code↔spec audit run by temper-discovery: verifies a Feature's code against its criteria and sweeps for beyond-spec behaviour, read-only with `file:line` evidence |
| `document-ownership` | Which agent produces which project document, and the link-never-duplicate rule |

## Documentation

| Skill | Description |
|---|---|
| `docs-document-templates` | Templates for `README.md`, `ARCHITECTURE.md`, `SYSTEM.md`, and `CHANGELOG.md` |

## Testing and DevOps

| Skill | Description |
|---|---|
| `dotnet-testing` | Backend and component testing guidance |
| `docker` | Docker and compose standards |
| `github-actions` | GitHub Actions standards |

## Notes

- This catalog covers the supported FRIDAY-centered model only.
- Legacy orchestrator skills are intentionally excluded from this human-facing catalog.
