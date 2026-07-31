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
| `friday-implementation-delegation` | FRIDAY ↔ implementation-agent delegation contract |
| `friday-session-mode-recommendation` | Recommends `clean session` vs `continue here` |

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

## Architect

| Skill | Description |
|---|---|
| `architect-design-workflow` | Mode A (Architectural Design) workflow — PRD analysis through document generation |
| `architect-problem-solving-workflow` | Mode B (Problem Solving) workflow — problem analysis through architectural plan |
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

## Testing and DevOps

| Skill | Description |
|---|---|
| `dotnet-testing` | Backend and component testing guidance |
| `docker` | Docker and compose standards |
| `github-actions` | GitHub Actions standards |
| `setup-tasks` | Foundational setup-task generation for new projects |
| `task-lifecycle` | Canonical task status flow and readiness/completion procedures for implementation agents |

## Notes

- This catalog covers the supported FRIDAY-centered model only.
- Legacy orchestrator skills are intentionally excluded from this human-facing catalog.
