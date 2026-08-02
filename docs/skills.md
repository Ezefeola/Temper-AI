# Active Skills — FRIDAY-Centered TemperAI

> This catalog lists the skills actively referenced by the current FRIDAY-centered agent contracts.

## 1. How skills work

Skills are reusable instruction modules.

Agents load them to get:

- rules
- output contracts
- architecture conventions
- framework-specific standards
- delegation mechanics

In the supported TemperAI model, skills are part of the runtime contract. They are not optional reading.

## 2. FRIDAY workflow skills

| Skill | Purpose | Used by |
|---|---|---|
| `friday-state-schema` | State schema, resume safety, status rules, delegation prerequisites | `temper-friday` |
| `friday-prompt-excellence` | Delegation prompt quality and recovery prompt craft | `temper-friday` |
| `friday-discovery-communication` | Contract for brownfield discovery delegation and the scope-approval loop | `temper-friday` |
| `friday-analyst-communication` | Contract for analyst delegation and analyst loop resumption | `temper-friday` |
| `friday-architect-communication` | Contract for architect delegation and architect loop resumption | `temper-friday` |
| `friday-implementation-delegation` | Contract for task-driven implementation delegation | `temper-friday` |
| `friday-work-status` | Progress reporting from `Plan/INDEX.md`: what is done, left, blocked, and next. Read-only, on request | `temper-friday` |

## 2b. Discovery skills

| Skill | Purpose | Used by |
|---|---|---|
| `code-discovery` | Brownfield reverse-engineering protocol: scope proposal, coverage checklist, AS-IS extraction with evidence, self-audit, and artifact formats | `temper-discovery` |

## 3. Analyst skills

| Skill | Purpose | Used by |
|---|---|---|
| `functional-analysis` | Phase 1 functional analysis guidance | `temper-analyst` |
| `analyst-reasoning` | Internal self-questioning for gap detection and completeness | `temper-analyst` |
| `analyst-report-formats` | Structured reports for startup, gaps, contradictions, completion, and more | `temper-analyst` |
| `analyst-prd-template` | Exact PRD generation structure | `temper-analyst` |
| `feature-decomposition` | Phase 2 Feature (module) decomposition from the approved PRD | `temper-analyst` |
| `spec-generator` | Phase 3 user-story/spec generation, grouped under Features | `temper-analyst` |
| `spec-delta` | Phase 4 change proposal — a `DELTA.md` next to each affected artifact, the reconciliation question, and the approval stop | `temper-analyst` |
| `spec-delta-apply` | Phase 5 application of an approved change — merge into `STORY.md` / `FEATURE.md`, rationale to `HISTORY.md`, affected tasks resolved to `stale` or `obsolete` | `temper-analyst` |
| `elicitation-log` | Durable log of the elicitation conversation: gaps (Phase 1) and ambiguities (Phase 3), and the batch cycle that fills it | `temper-analyst`, `temper-friday` |

## 4. Architect skills

| Skill | Purpose | Used by |
|---|---|---|
| `architect-design-workflow` | Mode A workflow — context analysis, proposal, document offer, and generation | `temper-architect` |
| `architect-problem-solving-workflow` | Mode B workflow — problem analysis, plan, and optional plan document | `temper-architect` |
| `architect-proposal-formats` | Structured mode, proposal, clarification, and completion reports | `temper-architect` |
| `architect-document-templates` | Templates for generated architecture/configuration documents | `temper-architect` |
| `ddd-documents` | Templates and rules for `DDD-Vocabulary.md`, `domain-model.md`, and `system-architecture.md` | `temper-architect` |

## 5. Tasking and planning skills

| Skill | Purpose | Used by |
|---|---|---|
| `setup-tasks` | Generates required setup work for new projects | `temper-tasks` |
| `task-lifecycle` | Canonical task status flow (`pending → in-progress → pending-review → done`); readiness and completion procedures | `temper-backend`, `temper-frontend`, `temper-tester`, `temper-devops` |
| `bug-refactor-items` | `BUG.md` and `REFACTOR.md` format, and the triage that decides whether a bug declares a criterion | `temper-tasks` |

## 5b. Cross-cutting workflow skills

Skills with no single owning agent. They define a shared format that several contracts read or write, so they are listed once instead of under each consumer.

| Skill | Purpose | Used by |
|---|---|---|
| `criterion-format` | Canonical `### Criterion:` block — its identifier, its statement, and its `Happy` / `Edge` / `Error` scenarios | `temper-analyst`, `temper-tasks`, `temper-backend`, `temper-frontend`, `temper-tester` |
| `document-ownership` | The single table of which agent produces which project document, and the link-never-duplicate rule | `temper-architect`, `temper-docs` |

## 6. Backend skills

### Always-used backend core

| Skill | Purpose |
|---|---|
| `dotnet-csharp` | Universal .NET and C# conventions |
| `clean-architecture` / `hexagonal-architecture` / `vertical-slice-architecture` / `onion-architecture` | Structural rules based on chosen architecture |
| `result-pattern` | Standard result handling |
| `ddd-ubiquitous-language` | Consistent domain language understanding |
| `solid-clean-code` | SOLID and maintainability rules |

### Conditional backend skills

| Skill | Purpose |
|---|---|
| `dto-conventions` | DTO structure and naming |
| `use-case-patterns` | Use-case/controller invocation rules |
| `dotnet-api` | ASP.NET Core API conventions |
| `api-docs-scalar` | Scalar API documentation provider |
| `api-docs-swagger` | Swagger API documentation provider |
| `dotnet-ddd` | Domain entities, aggregates, and events |
| `entity-configuration` | EF Core Fluent API entity configuration |
| `repository-pattern` | Repository and UnitOfWork creation |
| `dbcontext-setup` | DbContext creation and registration |
| `dbcontext-usage` | Using `AppDbContext` directly in use cases (Direct DbContext data-access pattern) |
| `dotnet-ef-core-query-best-practices` | EF Core query composition |
| `repository-usage` | Correct use of existing repositories |
| `dotnet-linq` | LINQ rules |
| `bulk-operations` | High-volume insert and batch guidance |
| `backend-config-maintenance` | Syncs backend-config.md Dependencies from the real .csproj after a package change |

## 7. Frontend skills

### Blazor path

| Skill | Purpose |
|---|---|
| `dotnet-csharp` | C# rules for Blazor work |
| `blazor` | Blazor WebAssembly standards |
| `blazor-server` | Blazor Server / interactive server rendering standards |
| `mudblazor` | MudBlazor component standards |
| `tailwind` | Tailwind styling standards |
| `bunit` | Blazor component testing |

### Angular path

| Skill | Purpose |
|---|---|
| `angular` | Angular component, service, routing, state, and test standards |
| `angular-material` | Angular Material standards |
| `scss` | SCSS styling standards |

## 8. Testing skills

| Skill | Purpose | Used by |
|---|---|---|
| `dotnet-csharp` | C# conventions for test code | `temper-tester` |
| `dotnet-testing` | xUnit, Moq, integration, and component test guidance | `temper-tester` |

## 9. DevOps skills

| Skill | Purpose | Used by |
|---|---|---|
| `docker` | Dockerfiles, compose, and container conventions | `temper-devops` |
| `github-actions` | GitHub Actions workflow conventions | `temper-devops` |

## 10. Documentation skills

| Skill | Purpose | Used by |
|---|---|---|
| `docs-document-templates` | Templates for `README.md`, `ARCHITECTURE.md`, `SYSTEM.md`, and `CHANGELOG.md`, loaded one at a time | `temper-docs` |

**Every agent now loads at least one skill.** `temper-tasks` always loads `criterion-format`; it adds `setup-tasks` for new-project setup generation and `bug-refactor-items` when the request targets a bug or a refactor.

## 11. Agent-to-skill relationship summary

| Agent | Direct skills | Conditional skills |
|---|---|---|
| `temper-friday` | all `friday-*` skills | based on routing, resume, recovery, and session state; `elicitation-log` during an analyst Phase 1 or Phase 3 loop |
| `temper-analyst` | `analyst-report-formats` | `functional-analysis`, `analyst-reasoning`, `analyst-prd-template`, `feature-decomposition`, `spec-generator`, `spec-delta`, `spec-delta-apply` by phase; `criterion-format` in Phases 3, 4 and 5; `elicitation-log` in Phases 1 and 3 |
| `temper-architect` | `architect-proposal-formats` | `architect-design-workflow` or `architect-problem-solving-workflow` by mode; `architect-document-templates` and `document-ownership` when generating documents |
| `temper-tasks` | `criterion-format` | `setup-tasks` for new projects; `bug-refactor-items` when the request targets a bug or a refactor |
| `temper-backend` | backend core skills | API, DDD, EF Core, DTO, query, docs-provider, and batch skills as required; `criterion-format` when the task declares `Implements:` |
| `temper-frontend` | stack-detection-driven | Blazor or Angular skill set only; `criterion-format` when the task declares `Implements:` |
| `temper-tester` | `dotnet-csharp`, `dotnet-testing` | `criterion-format` when the task declares `Implements:` |
| `temper-devops` | `docker`, `github-actions`, `task-lifecycle` | none in current contract |
| `temper-docs` | `document-ownership` | `docs-document-templates`, one template per document generated |

## 12. Scope note

This document intentionally describes the active FRIDAY-centered skill model only. It does not document legacy orchestrator skill families.
