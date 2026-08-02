# TemperAI vs OpenSpec — Análisis comparativo y backlog de mejoras

> **Estado:** documento de trabajo. **DEU-01 y MEJ-01 están implementados** (ver §0); el resto sigue abierto y sin implementar.
> **Fecha del análisis:** 2026-07-31 · **Última actualización:** 2026-07-31 (Olas 0 y 1 ejecutadas)
> **Alcance analizado:** `Assets/agents/` (12 agentes), `Assets/skills/` (58 skills), `Assets/commands/` (3), `docs/`, `README.md`.
> **Referencia externa:** OpenSpec de Fission-AI (documentación pública, ver §9).
> **Cómo usar este documento:** §1–§4 es diagnóstico (leer una vez). §5–§7 es el backlog accionable: cada ítem tiene paths alternativos con trade-offs para decidir *después*, no ahora.

---

## 0. Punto de retome

> Leer esto primero al volver al tema en una sesión nueva.

### Ya implementado

| Ítem | Qué se hizo | Estado |
|---|---|---|
| **DEU-01** | JARVIS eliminado: agente, 5 skills `workflow/jarvis/*`, `.temper/jarvis-state.json`, referencias en `README.md`, `task-lifecycle/SKILL.md` y la prohibición vestigial en `temper-friday.agent.md` | ✅ Hecho |
| **MEJ-01** | Identificadores descriptivos (slug canónico, sin números, unicidad global) + autoverificación del productor + lectura defensiva del consumidor + operación de renombrado a pedido | ✅ Hecho |

**Superficie real de MEJ-01: 18 archivos, no 11.** El commit `dac1b34` (refactor feature-centric)
es posterior al análisis original e introdujo una cuarta familia de IDs (`FEAT-001`) más dos skills
nuevas. Ver §6.1.6 para la lista actualizada.

**Decisión adicional tomada al implementar:** el ID de Feature también es un slug descriptivo sin
número. La capa Feature no existía cuando se escribió la decisión 3 de §6.1.3; se le aplica el mismo
criterio.

**Replanteo sobre migración:** el análisis original hablaba de "proyectos legacy" con "tolerancia de
sólo lectura". Se descartó: no hay formato legacy, son nombres de archivo. Un proyecto con `T007`
simplemente tiene ítems con nombres poco descriptivos. Lo que sí quedó en contrato es que
`temper-tasks` **sugiere** nombres más claros cuando detecta uno vago, y el usuario decide — "dejalo
así" es una respuesta completa que el agente acepta sin reinsistir.

### Criterio que rige de acá en adelante

> **Nada que dependa de que un humano se acuerde de correrlo.** Eliminar el problema por diseño > obligación en el contrato del agente > comando externo (último recurso). Ver §8.4.

### Próximo tema a discutir

**MEJ-03 — el delta de especificación.** Es el complemento natural de MEJ-01: el delta ya existe a nivel PRD (`analyst/report-formats/SKILL.md:59`) pero **no baja a stories ni a tasks**, así que regenerar sobre un `Plan/` poblado sigue sin ser quirúrgico. MEJ-01 hace la colisión imposible y el nombre legible; no hace la regeneración incremental precisa.

### Ítems que hay que replantear antes de tocarlos

**MEJ-05** y **MEJ-09** fueron escritos asumiendo un `temper-ai validate` que ya no existe. No implementarlos como están.

---

## Índice

0. [**Punto de retome**](#0-punto-de-retome) ← empezar acá
1. [Contexto y objetivo](#1-contexto-y-objetivo)
2. [Inventario de TemperAI](#2-inventario-de-temperai)
3. [Qué es OpenSpec](#3-qué-es-openspec)
4. [Comparativa por dimensión](#4-comparativa-por-dimensión)
5. [Diagnóstico: los 3 gaps estructurales](#5-diagnóstico-los-3-gaps-estructurales)
6. [Backlog de mejoras (MEJ-01…MEJ-09)](#6-backlog-de-mejoras)
7. [Deuda interna detectada (DEU-01…DEU-05)](#7-deuda-interna-detectada)
8. [Priorización y roadmap sugerido](#8-priorización-y-roadmap-sugerido)
9. [Qué NO copiar de OpenSpec](#9-qué-no-copiar-de-openspec)
10. [Fuentes](#10-fuentes)

---

## 1. Contexto y objetivo

TemperAI y OpenSpec resuelven el mismo problema general —*ponerse de acuerdo en qué construir antes de escribir código con IA*— desde filosofías opuestas:

- **TemperAI**: pipeline multi-agente, con gates de aprobación, profundamente opinado sobre el stack (.NET / Blazor / Angular / EF Core).
- **OpenSpec**: capa de planificación ligera, agnóstica de stack, centrada en el *cambio* y no en el *proyecto*, sin gates rígidos.

El objetivo de este documento **no** es convertir TemperAI en OpenSpec. Es identificar qué mecanismos de OpenSpec cubren huecos reales de TemperAI, y dejar cada uno con sus caminos posibles evaluados para decidir más adelante.

---

## 2. Inventario de TemperAI

### 2.1 Agentes (12)

| Agente | `mode` | Rol | Skills que carga |
|---|---|---|---|
| `temper-friday` | primary | Orquestador soportado | 6 skills `friday/*` |
| `temper-jarvis` | primary | Orquestador legacy | 5 skills `jarvis/*` |
| `temper-analyst` | subagent | PRD (Fase 1) + User Stories (Fase 2) | 4 `analyst/*` + `spec-generator` |
| `temper-architect` | subagent | Decisiones y documentos de arquitectura | 4 `architect/*` |
| `temper-tasks` | subagent | Breakdown atómico de tareas | `setup-tasks` (sólo new project) |
| `temper-plan` | subagent | `Plan/BUILD.md` con grupos paralelos | ninguna |
| `temper-backend` | subagent | Implementación .NET | hasta 23 skills condicionales |
| `temper-frontend` | subagent | Blazor / Angular | 8 skills, según stack detectado |
| `temper-tester` | subagent | xUnit / bUnit | `csharp`, `testing` |
| `temper-devops` | subagent | Docker / GH Actions | `docker`, `github-actions` |
| `temper-review` | subagent | Auditoría de convenciones | baseline de review |
| `temper-docs` | subagent | Documentación final | ninguna |

### 2.2 Skills (58)

| Familia | Cantidad | Notas |
|---|---|---|
| `workflow/friday/*` | 6 | contrato del orquestador soportado |
| `workflow/jarvis/*` | 5 | duplicado legacy → ver **DEU-01** |
| `workflow/analyst/*` | 4 | + `spec-generator` en raíz |
| `workflow/architect/*` | 4 | |
| `backend/dotnet/*` | 23 | 4 arquitecturas, 7 leaves de EF Core, 5 shared, api/api-docs, csharp, ddd, linq, testing |
| `frontend/*` | 8 | blazor, blazor-server, angular, angular-material, mudblazor, tailwind, scss, bunit |
| `devops/*` | 3 | |
| `ddd/*` | 2 | documents, ubiquitous-language |
| raíz | 3 | `setup-tasks`, `spec-generator`, `token-budget` |

### 2.3 Artefactos que produce el pipeline

```text
Docs/
  Functional-Analysis/PRD.md                  ← temper-analyst F1
  Application/Architecture/architecture-decision.md
  Application/Architecture/backend-config.md   ← contrato de stack para temper-backend
  Application/Architecture/frontend-config.md
  Application/Domain/domain-model.md
  Application/System/system-architecture.md    ← temper-architect
  ARCHITECTURE.md / SYSTEM.md / API.md / CHANGELOG.md  ← temper-docs
Plan/
  INDEX.md                                     ← índice global de tareas
  User-Stories/US-NNN-<slug>/STORY.md          ← temper-analyst F2
  User-Stories/US-NNN-<slug>/<Categoría>/TNNN-<slug>.md  ← temper-tasks
  Bugs/ , Refactors/                           ← categorías declaradas "futuras"
  BUILD.md                                     ← temper-plan
.temper/
  friday-state.json                            ← estado de orquestación
  budget.md                                    ← tracking de tokens
```

### 2.4 Runtime

CLI propio en .NET 10: `install`, `update`, `status`, `doctor`, `skill`, `snapshot`, `incremental`, `budget`, `neuralcore`, `uninstall`. Targets: OpenCode y Claude Code.

---

## 3. Qué es OpenSpec

### 3.1 Estructura

```text
openspec/
  specs/                        ← LA VERDAD VIVA: cómo se comporta el sistema hoy
    <capability>/spec.md
  changes/
    <change-id>/
      proposal.md               ← por qué y qué cambia
      design.md                 ← enfoque técnico
      tasks.md                  ← checklist de implementación
      specs/<capability>/spec.md ← DELTA (## ADDED / MODIFIED / REMOVED Requirements)
  changes/archive/YYYY-MM-DD-<id>/  ← cambios completados
```

### 3.2 Formato de requisito

```markdown
## ADDED Requirements

### Requirement: Theme persistence
The app SHALL persist the selected theme across sessions.

#### Scenario: user toggles theme
- **WHEN** the user clicks the theme toggle
- **THEN** the app switches to dark mode and persists the choice
```

Reglas: RFC 2119 (`MUST` / `SHOULD` / `MAY`), comportamiento observable únicamente, escenarios testeables, sin detalles de implementación (esos van a `design.md`).

### 3.3 Ciclo de vida

```text
/opsx:explore  →  /opsx:propose  →  (review humano)  →  /opsx:apply  →  /opsx:verify  →  /opsx:archive
                                                                                            ↓
                                                                          delta se mergea en openspec/specs/
```

### 3.4 CLI

`openspec init | update | list | show | diff | validate <change> --strict | archive | view | config profile`

`validate --strict` es **determinista**: chequea estructura de specs y deltas antes del handoff a implementación.

### 3.5 Principios declarados

Flexible sobre rígido · iterativo sobre waterfall · simple sin ceremonia · brownfield first-class · escala de solo dev a enterprise.

---

## 4. Comparativa por dimensión

| # | Dimensión | TemperAI | OpenSpec | Ventaja |
|---|---|---|---|---|
| 1 | Unidad de trabajo | El **proyecto** (pipeline A→F) | El **cambio** (carpeta autocontenida) | OpenSpec para evolución |
| 2 | Rigidez | Gates explícitos + aprobación literal | Sin gates; review humano del proposal | TemperAI para control |
| 3 | Greenfield | Excelente (PRD→arq→tasks→build) | Adecuado | **TemperAI** |
| 4 | Brownfield | Débil (`Bugs/`, `Refactors/` declarados "futuros") | First-class (delta spec) | **OpenSpec** |
| 5 | Spec como verdad viva | No existe: PRD/stories son insumo consumido | Sí: `archive` mergea deltas en `specs/` | **OpenSpec** |
| 6 | Validación de artefactos | Sólo por LLM, y sobre el *código* (`temper-review`) | `validate --strict` determinista sobre la *spec* | OpenSpec — pero **TemperAI eligió otro camino**: eliminar la clase de error por diseño en vez de detectarla (ver MEJ-01) |
| 7 | Trazabilidad de tareas | `T001` global, `dependencies`, categoría, agente, `INDEX.md`, `BUILD.md` | `tasks.md` = checklist plano | **TemperAI** |
| 8 | Estado | `.temper/friday-state.json` (~40 campos) | Filesystem + git, revisable en PR | OpenSpec en simplicidad |
| 9 | Estándares de código | 23 skills .NET + 8 frontend | Ninguno (agnóstico) | **TemperAI** |
| 10 | Multi-agente | 10 especialistas + orquestador con routing table | Un agente ejecuta slash commands | **TemperAI** |
| 11 | Verificación post-implementación | `temper-review` (lectura, sin ejecutar) | `/opsx:verify` contra requisitos | Empate débil |
| 12 | Costo/tokens | `token-budget` + `temper-ai budget` | No gestionado | **TemperAI** |
| 13 | Portabilidad | 2 hosts, instalador .NET | ~30 asistentes, npm | **OpenSpec** |
| 14 | Memoria persistente | NeuralCore (MCP local) | No | **TemperAI** |
| 15 | Multi-repo | No | Stores (beta) | OpenSpec |
| 16 | Entrada de baja fricción | No: arranca en elicitación formal | `/opsx:explore` sin compromiso | **OpenSpec** |

---

## 5. Diagnóstico: los 3 gaps estructurales

### GAP-A — La especificación no sobrevive al build

En TemperAI, `PRD.md` y `Plan/User-Stories/` son **insumos consumidos**. Una vez que `temper-backend` implementa, ningún mecanismo reconcilia la story con el código real. La segunda feature parte de un PRD potencialmente desactualizado.

En OpenSpec, `openspec/specs/` describe el sistema *tal como está*; cada cambio es un delta que se mergea al archivar. Ciclo cerrado.

> **Consecuencia práctica:** TemperAI responde muy bien a *"construí este sistema"* y bastante peor a *"cambiá este sistema que ya existe"* — que es el 90% de la vida de un producto.

**Mejoras asociadas:** MEJ-02, MEJ-03, MEJ-04.

### GAP-B — Nada garantiza que los artefactos generados sean internamente consistentes

Hoy depende de que el LLM se acuerde:

- que `Plan/INDEX.md` sea consistente con los archivos de tarea que existen en disco;
- que el grafo de dependencias no tenga ciclos ni referencias rotas;
- que los IDs no colisionen al regenerar sobre un `Plan/` poblado;
- que cada `STORY.md` tenga criterios de aceptación, edge cases y error cases;
- que el PRD no tenga ítems `[BLOCKING RISK]` abiertos en §9;
- que `friday-state.json` sea válido contra su propio schema.

> **Resuelto parcialmente por MEJ-01** (decidido). La solución acordada **no** fue un validador externo sino atacar la causa: identificadores descriptivos con unicidad global (elimina la clase de colisión de IDs) + obligaciones de autoverificación y lectura defensiva en los contratos de los agentes (cubre referencias rotas). Ver §6 MEJ-01.
> Queda fuera de MEJ-01: consistencia del `PRD` §9 y validez del schema de estado → **MEJ-05**.

**Mejoras asociadas:** MEJ-01 *(decidido)*, MEJ-05.

### GAP-C — Cero señal objetiva de "esto funciona"

`temper-friday` tiene `bash: deny`. Ningún agente del pipeline compila ni corre tests como parte del loop; `temper-review` audita **por lectura**. El pipeline puede completarse entero con código que no compila.

**Mejoras asociadas:** MEJ-06.

---

## 6. Backlog de mejoras

> Formato de cada ítem: problema → evidencia → paths posibles con trade-offs → recomendación preliminar → esfuerzo/impacto → dependencias → decisiones abiertas → criterio de aceptación.
> **Nada acá está decidido.** Los paths están para evaluarse.

---

### MEJ-01 — Identificadores descriptivos y autoverificación en contrato

> **ESTADO: IMPLEMENTADO — 2026-07-31.** Discutido, acordado punto por punto y ejecutado.
> Reemplaza al planteo original de este ítem (comando `temper-ai validate`), que fue **descartado**.
> Ver §0 para los dos ajustes que surgieron al implementar (Feature con slug; sin concepto de "legacy").

#### 01.1 — Enfoque descartado y por qué

El planteo inicial fue un comando `temper-ai validate` que chequeara integridad referencial de los artefactos (filas de `INDEX.md` que resuelvan, sin ciclos de dependencias, IDs únicos, secciones obligatorias presentes).

**Se descartó por una razón de principio:** depende de que un humano se acuerde de correrlo. Es una muleta externa al sistema. Si el analista genera mal las stories, la respuesta correcta no es un comando que te avisa después — es que el analista genere bien las stories. **El lugar donde se arregla es el contrato del agente.**

#### 01.2 — El diagnóstico que reemplazó al validador

La discusión reveló que la falla principal no era falta de validación, sino **el diseño del identificador**.

`T007` es un contador secuencial global sin contenido semántico. Para asignar el siguiente correctamente hay que escanear todo lo existente, encontrar el máximo y sumar uno. Eso es **contabilidad** — el tipo de tarea en el que un LLM es poco confiable — y falla justo en el escenario incremental (volver a un proyecto y agregarle una feature).

Verificación del flujo incremental en el código actual:

| Eslabón | ¿Maneja lo preexistente? | Evidencia |
|---|---|---|
| PRD (Fase 1) | ✅ Delta analysis explícito | `analyst/report-formats/SKILL.md:59` |
| Stories (Fase 2) | ❌ Sin regla de continuidad; la plantilla arranca en `US-001` | `spec-generator/SKILL.md` |
| Tasks | ⚠️ Sabe saltear SETUP, pero sin regla de numeración desde el máximo | `temper-tasks.agent.md:71` |

El delta existe arriba y **no baja**. Consecuencia: regenerar stories/tasks sobre un `Plan/` poblado puede pisar artefactos o duplicar IDs.

La observación clave: **el nombre descriptivo ya existe** en la convención (`US-001-[slug]`, `T001-implement-product-entity`). Lo que se usa como identificador canónico —en `INDEX.md`, en `friday-state.json`, en la delegación— es el número pelado. El slug está ahí, pero es decorativo.

**Invirtiendo eso, el problema no se detecta: deja de existir.**

#### 01.3 — Decisiones tomadas

| # | Decisión | Fundamento |
|---|---|---|
| **1** | Validador manual como mecanismo central → **descartado** | Depende de acción humana; se arregla en el contrato del agente |
| **2** | Identificador canónico = **slug descriptivo**, para stories y tareas | Legibilidad para quien usa los agentes; el ID describe el problema que resuelve |
| **3** | **Sin número**, ni en el ID ni en el nombre de archivo | El orden de creación no aporta; `ls` alfabético sirve más para encontrar |
| **4** | **Unicidad global del slug** | La colisión pasa a ser semántica: dos `create-entity` significan que el nombre es vago → se resuelve con `create-product-entity` / `create-order-entity`. La restricción **fuerza precisión descriptiva** |
| **5** | Verificación por **contrato de agente**: productor se autoverifica + consumidor lee a la defensiva | Cero acción humana. Precedente: `temper-backend` ya "self-validates against every loaded skill's own rules" |
| **6** | Mismo criterio para `Bugs/` y `Refactors/` | Se van `BUG-001`, `REF-001` |
| **7** | Proyectos existentes: **sin migración**. No hay formato "legacy" — son nombres de archivo. `T007` es simplemente un ítem con nombre poco descriptivo | El agente **sugiere** nombres más claros cuando detecta uno vago; el usuario decide. "Dejalo así" es una respuesta completa que el agente acepta sin reinsistir |
| **8** | El renombrado a pedido lo ejecuta **`temper-tasks`**, en cualquier momento | Es el único agente cuyo contrato abarca todo el árbol `Plan/` (lee PRD + `INDEX.md` + cada `STORY.md` + cada tarea): tiene la foto completa que hace falta para elegir buenos nombres |
| **9** | El renombrado emite un **mapa de renombrado** (`id-viejo → id-nuevo`); FRIDAY lo aplica a `friday-state.json` | El especialista nunca toca estado de orquestación; el orquestador no adivina qué cambió |

#### 01.4 — Formato resultante

```text
Plan/
  INDEX.md                          ← columna ID = slug
  Setup/Backend/
    foundation.md
  Features/
    order-checkout/                 ← el Feature también es slug, sin número
      FEATURE.md
      User-Stories/
        checkout-payment/
          STORY.md
          Backend/
            process-payment.md
            create-payment-entity.md
          Testing/
            verify-payment-rejection.md
```

| Dónde | Antes | Ahora |
|---|---|---|
| `INDEX.md` columna ID | `T007` | `process-payment` |
| `dependencies:` | `[T001, T003]` | `[foundation, create-payment-entity]` |
| Carpeta de Feature | `FEAT-001-checkout/` | `order-checkout/` |
| `friday-state.json` | `current_task: "T007"` | `current_task: "process-payment"` |
| Delegación de FRIDAY | "implementá T007" | "implementá process-payment" |

**Por qué la unicidad global sale gratis:** `temper-tasks` ya lee `Plan/INDEX.md` como paso 1 de su workflow (`temper-tasks.agent.md:78`). Con el slug como columna ID, esa lectura le entrega todos los slugs existentes. Tiene la lista delante en el momento de elegir el nombre — no hay trabajo nuevo.

#### 01.5 — Reglas de contrato a incorporar

**Productor** (`temper-tasks`, `temper-analyst` Fase 2):
1. El ID es un slug descriptivo del problema que resuelve el ítem. Sin números.
2. Antes de nombrar, leer los slugs existentes en `INDEX.md`. Si el slug elegido ya existe, **el nombre es demasiado vago**: hacerlo más preciso. Nunca desambiguar con sufijos numéricos.
3. Antes de emitir el reporte de completitud: releer lo escrito y confirmar que cada fila de `INDEX.md` resuelve a un archivo real y que cada `dependencies:` apunta a un slug existente.

**Consumidor** (`temper-backend`, `frontend`, `tester`, `devops`):
4. Si el archivo de tarea no resuelve, **plantarse y reportar**. Nunca reconstruir el scope desde el título de la fila de `INDEX.md`.
   *(Esta regla sola elimina el modo de falla más caro del sistema: el agente que rellena el hueco con algo plausible y produce código correcto según convenciones que implementa otra cosa.)*

**Renombrado a pedido** (`temper-tasks`):
5. Actualiza: carpeta/archivo, columna ID y columna de ruta en `INDEX.md`, y toda `dependencies:` que apunte al ID viejo.
6. Emite el mapa `id-viejo → id-nuevo` en su reporte. **No toca `friday-state.json`.**

**Orquestador** (`temper-friday`):
7. Al recibir un mapa de renombrado, aplicarlo a `current_task`, `current_work_item_id`, `current_task_location`, `completed_tasks[]` y `pending_tasks[]`.

#### 01.6 — Superficie de cambio (actualizada al implementar)

**18 archivos.** El análisis original estimó 11 sobre el repo en `eb5ba4a`; el refactor
feature-centric (`dac1b34`) agregó la capa `FEAT`, dos skills nuevas y los comandos.

**Donde se definen las convenciones:**
- `assets/skills/feature-decomposition/SKILL.md` — **skill nueva**: slug de Feature, scaffold, `INDEX.md`, autoverificación
- `assets/skills/spec-generator/SKILL.md` — slug de story, plantilla de `INDEX.md`, autoverificación
- `assets/agents/temper-tasks.agent.md` — slug de tarea, unicidad, autoverificación, sugerencia de nombres + renombrado a pedido + mapa
- `assets/skills/setup-tasks/SKILL.md` — la tarea SETUP pasa a `foundation.md`

**Contrato del consumidor (lectura defensiva):**
- `assets/skills/workflow/task-lifecycle/SKILL.md` — **skill nueva**: es el single source of truth del lifecycle y la cargan los 4 agentes de implementación, así que la regla defensiva vive acá una sola vez en lugar de duplicarse

**Orquestación:**
- `assets/skills/workflow/friday/state-schema/SKILL.md` — formato de identificador + aplicación del mapa de renombrado
- `assets/skills/workflow/friday/implementation-delegation/SKILL.md` — delegación por slug + qué hacer cuando el agente se planta

**Consumidores y superficie de lectura:**
- `assets/agents/temper-backend.agent.md` · `temper-frontend.agent.md` · `temper-tester.agent.md` · `temper-devops.agent.md`
- `assets/agents/temper-analyst.agent.md` — genera `Plan/Features/` y el esqueleto de `INDEX.md`
- `assets/agents/temper-plan.agent.md` — `BUILD.md` router + per-Feature
- `assets/agents/temper-review.agent.md` — matriz de trazabilidad
- `assets/skills/workflow/analyst/report-formats/SKILL.md`
- `assets/skills/token-budget/SKILL.md`
- `assets/commands/temper-next.md` · `temper-status.md`

`temper-frontend.agent.md` **sí** entró, al contrario de lo que decía el análisis original: hoy
delega por ID de tarea. `temper-discovery.agent.md` y `temper-docs.agent.md` quedaron fuera: no
referencian IDs con formato.

**Consecuencia semántica a tener presente:** el ID ya no codifica orden de ejecución. Antes `T001`
corría antes que `T002`; ahora el orden vive **sólo** en `Dependencies:`. Eso quedó explícito en
`temper-tasks.agent.md` y en la sección "Execution order" de `INDEX.md`.

#### 01.7 — Criterio de aceptación

1. Un proyecto nuevo genera `Plan/` sin un solo identificador numérico.
2. Dos tareas que naturalmente se llamarían igual reciben nombres más precisos, no sufijos.
3. Sobre un `Plan/` poblado, agregar una feature no pisa ni duplica nada.
4. Un agente de implementación al que se le da una tarea inexistente **reporta y se detiene**, no improvisa.
5. Un proyecto en formato viejo sigue funcionando sin cambios, y un pedido de renombrado lo convierte dejando el estado de FRIDAY consistente.

#### 01.8 — Qué NO resuelve

- Calidad semántica del PRD, las stories o la descomposición en tareas → criterio humano y `analyst-reasoning`.
- Revisión del código → `temper-review`, MEJ-06.
- Que el delta baje del PRD a stories y tasks → **MEJ-03**. Este ítem hace que la colisión sea detectable y el nombre legible; **no** hace que la regeneración incremental sea quirúrgica. Son complementarios.

**Esfuerzo:** M · **Impacto:** Alto · **Riesgo:** Bajo
**Depende de:** DEU-01, ya decidido (eliminar JARVIS) → conviene borrar JARVIS **antes**, para no editar contratos que van a desaparecer.

---

### MEJ-02 — Change unit: carpeta de cambio para brownfield

**Problema.** GAP-A. TemperAI no tiene unidad de trabajo por debajo del proyecto. `Plan/Bugs/` y `Plan/Refactors/` están declarados como categorías *futuras* en `temper-tasks.agent.md:80`.

**Referencia OpenSpec.** `openspec/changes/<id>/` autocontenido.

**Paths posibles:**

| Path | Descripción | Pros | Contras |
|---|---|---|---|
| **A** | `Changes/<id>/` nueva, hermana de `Plan/`, con `proposal.md` + delta de stories + tareas propias | Aislamiento limpio; permite cambios concurrentes; mapea 1:1 con OpenSpec | Duplica estructura; hay que decidir cómo se relaciona con `Plan/INDEX.md` |
| **B** | Activar de verdad `Plan/Bugs/` y `Plan/Refactors/` como work item types de primera clase, sin carpeta nueva | Mínimo cambio estructural; el modelo ya lo contempla | No resuelve el delta de spec; sigue sin haber propuesta previa ni archivado |
| **C** | Híbrido: `Plan/Changes/CHG-NNN-<slug>/` como cuarto work item type junto a User-Stories/Bugs/Refactors | Coherente con el modelo existente de `INDEX.md`; un solo índice global | Requiere extender el schema de `friday-state.json` (`current_work_item_type`) |

**Recomendación preliminar:** **C** — respeta el modelo de work items ya existente y evita un segundo índice.

**Esfuerzo:** L · **Impacto:** Alto · **Riesgo:** Medio
**Depende de:** MEJ-01 (los changes deben nacer ya con slugs descriptivos, no con `CHG-001`), coordina con MEJ-03.

**Decisiones abiertas:**
- ¿Un change puede tocar varias user stories? (probablemente sí → el delta debe poder apuntar a N stories)
- ¿Qué agente genera el `proposal.md`: `temper-analyst` en un modo nuevo, o `temper-architect`?
- ¿Los changes requieren PRD, o parten directo de las stories existentes?

**Criterio de aceptación:** se puede pedir *"agregar campo X al producto"* sobre un proyecto ya construido y el pipeline produce un change autocontenido sin regenerar el PRD entero.

---

### MEJ-03 — Delta de especificación (`ADDED` / `MODIFIED` / `REMOVED`)

**Problema.** GAP-A. Hoy modificar una story implica reescribirla completa, perdiendo el registro de qué cambió y por qué.

**Referencia OpenSpec.** Delta specs con secciones `## ADDED Requirements`, `## MODIFIED Requirements`, `## REMOVED Requirements`.

**Paths posibles:**

| Path | Descripción | Pros | Contras |
|---|---|---|---|
| **A** | Adoptar el formato de OpenSpec tal cual dentro de `STORY.md` delta | Formato probado; familiar para quien venga de OpenSpec | Choca con el formato actual de user story (Como/Quiero/Para + AC) |
| **B** | Delta expresado en criterios de aceptación: `AC-ADDED`, `AC-MODIFIED`, `AC-REMOVED` | Encaja con el modelo de story existente; granularidad correcta (el AC *es* el requisito en TemperAI) | Formato propio, hay que documentarlo y enseñárselo al analyst |
| **C** | Sin delta: versionar stories completas y confiar en `git diff` | Cero trabajo | El agente no puede razonar sobre "qué cambió"; git diff no es semántico |

**Recomendación preliminar:** **B**. En TemperAI el equivalente al *Requirement* de OpenSpec no es la story, es el criterio de aceptación.

**Esfuerzo:** M · **Impacto:** Alto · **Riesgo:** Medio
**Depende de:** MEJ-02. Requiere tocar `spec-generator/SKILL.md`.

**Decisiones abiertas:**
- ¿Adoptar RFC 2119 (`MUST`/`SHOULD`/`MAY`) en los AC? Hoy el lenguaje es libre y explícitamente antitécnico.
- ¿Adoptar el formato `WHEN/THEN` de escenarios? Se solapa parcialmente con los edge/error cases actuales.
- ¿El delta se valida contra la story destino (que el AC a modificar exista)? → sí, en MEJ-01.

---

### MEJ-04 — `temper-ai archive` / `sync`: cerrar el ciclo spec ↔ código

**Problema.** GAP-A, la mitad que falta: aunque exista el delta (MEJ-03), alguien tiene que mergearlo en la spec base y archivar el cambio.

**Referencia OpenSpec.** `/opsx:archive` mergea deltas en `specs/` y mueve el change a `changes/archive/`. `/opsx:sync` reconcilia specs con el estado actual.

**Paths posibles:**

| Path | Descripción | Pros | Contras |
|---|---|---|---|
| **A** | Merge determinista por CLI (`temper-ai archive <change-id>`) | Reproducible; sin tokens; auditable | El merge de texto en Markdown es delicado; requiere formato de AC estricto |
| **B** | Agente nuevo `temper-archivist` que lee el delta y reescribe la story | Maneja ambigüedad; puede reformular | Consume tokens; no determinista; un agente más que mantener |
| **C** | Merge por CLI + verificación por LLM del resultado | Lo mejor de ambos | Doble implementación |
| **D** | `sync` inverso: leer el código implementado y actualizar las stories | Resuelve también los cambios hechos a mano fuera del pipeline | Mucho más caro y propenso a error |

**Recomendación preliminar:** **A** para v1 (requiere que MEJ-03 imponga formato estricto). **D** queda como exploración futura, no v1.

**Esfuerzo:** L · **Impacto:** Alto · **Riesgo:** Medio-Alto
**Depende de:** MEJ-02 + MEJ-03. **No tiene sentido implementarlo antes.**

**Decisiones abiertas:**
- ¿Dónde vive el archivo? ¿`Plan/Archive/YYYY-MM-DD-<id>/`?
- ¿El archivado exige que todas las tareas del change estén `complete`?
- ¿Se dispara automáticamente al cerrar el último task, o es explícito del usuario?

---

### MEJ-05 — Validación de `friday-state.json` contra su schema

**Problema.** El estado tiene ~40 campos, colas de gaps y `session_metrics` con `risk_score`. Es JSON generado por LLM sin validador. El propio agente tiene que manejar los casos "invalid or contradictory" (`temper-friday.agent.md:82`).

**Paths posibles:**

| Path | Descripción | Pros | Contras |
|---|---|---|---|
| **A** | JSON Schema formal + validación en `temper-ai validate` y en `doctor` | Determinista; detecta corrupción temprano | El schema vive en dos lugares (skill + CLI) → riesgo de divergencia |
| **B** | Generar el JSON Schema desde `friday/state-schema/SKILL.md` (single source) | Sin divergencia | Requiere parsear la skill; frágil |
| **C** | Simplificar el estado hasta que la validación sea trivial | Ataca la causa raíz, no el síntoma | Cambio grande de contrato; toca todas las skills `friday/*` |

**Recomendación preliminar:** revisar a la luz de lo decidido en MEJ-01. La decisión allí fue **no** introducir chequeos que dependan de acción humana; si eso se aplica también acá, el path A pierde fuerza y la respuesta natural pasa a ser **que FRIDAY valide su propio estado al escribirlo**, como obligación de contrato — o directamente **C** (simplificar el estado hasta que no pueda romperse).

**Esfuerzo:** S · **Impacto:** Medio · **Riesgo:** Bajo
**Depende de:** nada. **Replantear antes de decidir**: el path A fue escrito asumiendo un `temper-ai validate` que ya no existe.

---

### MEJ-06 — Señal objetiva de build/test en el loop

**Problema.** GAP-C. `bash: deny` en FRIDAY; nadie compila ni ejecuta tests dentro del flujo.

**Paths posibles:**

| Path | Descripción | Pros | Contras |
|---|---|---|---|
| **A** | Dar permiso `bash` acotado a los agentes de implementación (`dotnet build`, `dotnet test` únicamente) | Señal real, en el lugar donde se produce el error | Rompe la prohibición actual; requiere allowlist estricta por comando |
| **B** | Un `temper-ai verify` en el CLI que corra build+test y devuelva un reporte estructurado que el agente lee | FRIDAY sigue sin bash; el CLI es el que ejecuta | Requiere que el CLI conozca cómo se buildea el proyecto destino |
| **C** | Agente nuevo `temper-verify` con permiso bash, invocado como especialista más | Encaja con el modelo de un-especialista-por-sesión | Un agente más; una sesión más por ciclo |
| **D** | Delegar en CI (GitHub Actions ya generado por `temper-devops`) | Cero cambios en agentes | Loop lentísimo; el agente no ve el resultado |

**Recomendación preliminar:** **B** — preserva la invariante "FRIDAY no ejecuta" y mantiene el determinismo del lado del CLI.

**Esfuerzo:** M · **Impacto:** Alto · **Riesgo:** Medio
**Depende de:** nada.

**Decisiones abiertas:**
- ¿Quién consume el resultado: `temper-review`, el agente de implementación, o FRIDAY en el checkpoint?
- ¿Un build fallido bloquea el avance del pipeline (gate duro) o sólo se reporta?
- ¿Cómo se descubre el comando de build en proyectos no estándar?

---

### MEJ-07 — Modo `explore`: entrada de baja fricción

**Problema.** El primer paso obligatorio es `temper-analyst` en elicitación formal (gaps con severidad BLOCKING/IMPORTANT/CLARIFYING, reportes estructurados). No hay forma de "pensar en voz alta" sobre una idea sin comprometerse con el pipeline.

**Referencia OpenSpec.** `/opsx:explore` — el agente lee el codebase y sugiere enfoques, sin generar artefactos.

**Paths posibles:**

| Path | Descripción | Pros | Contras |
|---|---|---|---|
| **A** | Comando `/temper-explore` que corre en modo read-only y no persiste estado | Cero riesgo de contaminar artefactos | Un comando más |
| **B** | Modo dentro de `temper-analyst` (tercer modo, previo a Fase 1) | Reusa el conocimiento funcional del analyst | El analyst tiene prohibiciones fuertes que chocan con explorar libremente |
| **C** | Clasificación nueva en FRIDAY: request type `Exploration` que responde sin delegar | Encaja con la routing table existente | FRIDAY tiene prohibido hacer trabajo de especialista |

**Recomendación preliminar:** **A**, alineado con el agente `explore` que la routing table de FRIDAY ya menciona (`temper-friday.agent.md:130`).

**Esfuerzo:** S · **Impacto:** Medio · **Riesgo:** Bajo
**Depende de:** nada.

---

### MEJ-08 — Ejecución paralela real de `BUILD.md`

**Problema.** `temper-plan` calcula grupos de ejecución paralela; la regla "un especialista por sesión" (`temper-friday.agent.md:244`) los vuelve inejecutables. El paralelismo existe como documentación, no como comportamiento.

**Paths posibles:**

| Path | Descripción | Pros | Contras |
|---|---|---|---|
| **A** | Excepción explícita: tareas del mismo grupo sin dependencias entre sí pueden lanzarse en paralelo en una sesión | Aprovecha `BUILD.md`; gran mejora de throughput | Rompe la invariante más fuerte del orquestador; riesgo de conflictos de escritura |
| **B** | Mantener secuencial y **borrar** el concepto de grupos paralelos de `temper-plan` | Coherencia total entre doc y comportamiento | Se pierde información útil de dependencias |
| **C** | Mantener secuencial pero usar los grupos para ordenar y para reportar progreso | Cero riesgo; honesto | No mejora velocidad |
| **D** | Paralelismo sólo entre categorías disjuntas (Backend vs Frontend vs DevOps), nunca dentro de la misma | Reduce mucho el riesgo de colisión de archivos | Ganancia parcial |

**Recomendación preliminar:** **D** como punto medio, o **C** si se prioriza estabilidad. **B** sólo si se decide que el paralelismo no es un objetivo.

**Esfuerzo:** M (A/D) · S (B/C) · **Impacto:** Medio · **Riesgo:** Alto en A
**Depende de:** MEJ-01. Con slugs únicos globalmente, dos agentes concurrentes no pueden colisionar en identificadores — lo que baja bastante el riesgo del path A respecto de cuando se escribió este ítem.

---

### MEJ-09 — `temper-ai diff` y `list`: visibilidad del estado del trabajo

**Problema.** `temper-ai status` muestra estado de instalación, no estado del *trabajo*. Para saber qué falta hay que leer `INDEX.md` y `friday-state.json` a mano.

**Referencia OpenSpec.** `openspec list`, `openspec show`, `openspec diff`, `openspec view` (dashboard interactivo).

**Paths posibles:**

| Path | Descripción | Pros | Contras |
|---|---|---|---|
| **A** | `temper-ai work list` / `work show <id>` — lectura de `INDEX.md` + `friday-state.json` | Barato; ayuda tanto a la persona como al agente | Otro comando en un CLI ya grande |
| **B** | Extender `temper-ai status` con una sección de progreso de trabajo | Sin comandos nuevos | Mezcla dos conceptos distintos (instalación vs proyecto) |
| **C** | Dashboard tipo `openspec view` | Muy buena DX | Esfuerzo alto para el beneficio |

**Recomendación preliminar:** **A**. **C** queda para mucho después.

**Esfuerzo:** S · **Impacto:** Medio · **Riesgo:** Bajo
**Depende de:** conviene después de MEJ-02 para que muestre también changes.

---

## 7. Deuda interna detectada

Hallazgos que salieron del análisis pero **no** derivan de OpenSpec. Se listan porque afectan el costo de implementar lo anterior.

### DEU-01 — Duplicación FRIDAY / JARVIS

> **ESTADO: IMPLEMENTADO — 2026-07-31. JARVIS eliminado por completo.**
> Todo cambio de contrato va únicamente al flujo FRIDAY. Se borró; no hubo deprecación gradual.
> Además de lo listado abajo se limpiaron dos referencias que el análisis no había detectado:
> `assets/skills/workflow/task-lifecycle/SKILL.md` ("FRIDAY / JARVIS" en la tabla de estados) y la
> prohibición vestigial *"Never modify another orchestrator's state file"* en `temper-friday.agent.md`.
> Los assets van embebidos por `EmbeddedResource` en `TemperAI.Core.csproj`, así que los binarios
> viejos siguen conteniendo el string hasta el próximo rebuild — no es una referencia pendiente.

**Alcance de la eliminación** (verificado por búsqueda en todo el repo):

| Acción | Archivo |
|---|---|
| Borrar | `assets/agents/temper-jarvis.agent.md` |
| Borrar (carpeta completa, 5 skills) | `assets/skills/workflow/jarvis/` — `analyst-communication`, `architect-communication`, `implementation-delegation`, `prompt-excellence`, `state-schema` |
| Limpiar referencias | `README.md` — menciona JARVIS en la nota de alcance soportado y en la sección de instalación en Claude Code (`mode: primary` orchestrators) |
| Artefacto de runtime de este repo | `.temper/jarvis-state.json` |

**Lo que NO hay que tocar:**
- `src/` — **cero referencias**. El instalador no enumera agentes por nombre, así que borrar los assets alcanza.
- `docs/agents.md`, `docs/skills.md`, `assets/docs/skills-catalog.md` — ya están limpios; documentan sólo el modelo FRIDAY.
- `assets/agents/temper-friday.agent.md` — no nombra a JARVIS. Sí queda vestigial la prohibición *"Never modify another orchestrator's state file"*, que puede simplificarse o dejarse sin consecuencia.

**Efecto sobre el backlog:** la superficie de cambio de MEJ-01 baja de **15 a 11 archivos**. Todo ítem futuro se implementa una sola vez.

### DEU-02 — Inconsistencia en `token-budget/SKILL.md`
`temper-analyst` aparece dos veces con límites distintos (5.000 y 15.000) y `temper-architect` dos veces con 3.000. El total declarado (88.000) no cuadra con las filas listadas.
**Esfuerzo:** trivial. Candidato a quick win.

### DEU-03 — `temper-plan` y `temper-docs` sin skills
Ambos declaran política de skills "ninguna" (`docs/skills.md` §11). Sus contratos viven enteros dentro del `.agent.md`, lo que rompe la separación agente/skill que el resto del sistema respeta.
**A evaluar:** ¿es intencional por simplicidad, o son los dos agentes que quedaron sin refactorizar?

### DEU-04 — Tamaño de `friday-state.json`
~40 campos, colas de gaps, `pending_interaction` anidado, `session_metrics` con `risk_score` calculado. Es el punto de fallo más probable del sistema y depende de que un LLM lo mantenga bien formado.
**Relacionado con:** MEJ-05 (path C).

### DEU-05 — Agentes con "fresh context" auto-declarado
Varios agentes (`tasks`, `plan`, `review`, `tester`, `devops`) contienen la instrucción *"Before starting your work, start a NEW conversation"*. Un subagente no puede iniciar una conversación nueva; la instrucción es inejecutable tal como está escrita y depende de que el orquestador lo haga.
**A evaluar:** reformular como precondición del orquestador, no como instrucción al subagente.

---

## 8. Priorización y roadmap sugerido

### 8.1 Matriz impacto / esfuerzo

```
        Alto impacto
             │
   MEJ-01 ●  │  ● MEJ-02
   MEJ-06 ●  │  ● MEJ-03
             │  ● MEJ-04
─────────────┼───────────────  → Esfuerzo
   MEJ-05 ●  │  ● MEJ-08
   MEJ-07 ●  │
   MEJ-09 ●  │  ● DEU-01
   DEU-02 ●  │
             │
        Bajo impacto
```

### 8.2 Olas propuestas

| Ola | Ítems | Objetivo | Precondición |
|---|---|---|---|
| **0 — Higiene** | ✅ **DEU-01 (eliminar JARVIS)**, ⬜ DEU-02, ⬜ DEU-05 | Dejar la base consistente antes de construir encima. Borrar JARVIS primero evita editar contratos que van a desaparecer | — |
| **1 — Identidad** | ✅ **MEJ-01** | Identificadores legibles y a prueba de colisión + autoverificación en contrato | DEU-01 ejecutado |
| **2 — Verificación** | MEJ-06, MEJ-07 | Cerrar GAP-C y bajar la fricción de entrada | Ola 1 |
| **3 — Brownfield** | MEJ-02 → MEJ-03 → MEJ-04 | Cerrar GAP-A. **Estrictamente en ese orden** | Ola 1 |
| **4 — Higiene diferida** | MEJ-05, MEJ-09 | Replantear a la luz del criterio de MEJ-01 (nada que dependa de acción humana) | Ola 3 |
| **5 — Throughput** | MEJ-08 | Sólo si el resto está estable | Ola 3 |

### 8.3 Reglas de secuencia

- **MEJ-01 va primero** entre las mejoras. Toca 15 archivos de contrato y cambia el formato de identificador que usan todos los demás ítems; hacerlo después obligaría a rehacer trabajo.
- **DEU-01 se ejecuta antes que MEJ-01.** Ya está decidido (eliminar JARVIS); hacerlo primero evita editar 4 archivos de contrato que van a borrarse.
- **MEJ-02 → MEJ-03 → MEJ-04 es una cadena.** Implementar MEJ-04 sin MEJ-03 no tiene sentido: no hay delta que mergear.
- **MEJ-05 y MEJ-09 se replantean, no se implementan como están.** Ambos fueron escritos asumiendo un `temper-ai validate` que quedó descartado.
- **MEJ-08 va último.** Introduce concurrencia; conviene tener el resto estable antes.

### 8.4 Criterio transversal adoptado

De la discusión de MEJ-01 sale una regla que aplica a **todo** el backlog y conviene respetar al evaluar cada ítem:

> **Nada que dependa de que un humano se acuerde de correrlo.**
> Si un problema se puede eliminar cambiando el diseño (que fue el caso de los identificadores), esa es la solución. Si no, se resuelve como obligación en el contrato del agente. Un comando externo es el último recurso, no el primero.

### 8.4 Plantilla para el análisis posterior de cada ítem

Cuando se retome cada mejora, completar:

```markdown
## MEJ-XX — <título>
- Path elegido: A | B | C | D  — porque…
- Archivos a tocar: …
- Contratos que cambian: …
- Migración de proyectos existentes: …
- Cómo se prueba: …
- Riesgo de regresión sobre: …
```

---

## 9. Qué NO copiar de OpenSpec

Explícito, para no perderlo de vista cuando se retome el trabajo:

| No copiar | Por qué |
|---|---|
| **Ausencia de gates** | Los gates de aprobación de FRIDAY son la protección real contra que un agente de implementación arranque con requisitos a medias. OpenSpec lo compensa con revisión humana del proposal; TemperAI apuesta a más automatización, y con más automatización los gates valen más. |
| **Agnosticismo de stack** | Las 23 skills de backend .NET son el diferencial de TemperAI, no un lastre. OpenSpec te dice *qué* construir; TemperAI además dice *cómo debe verse el C#*. |
| **Estado sólo en filesystem** | `friday-state.json` habilita reanudación fina de loops de gaps y ambigüedades que OpenSpec no intenta. El problema es su tamaño (DEU-04), no su existencia. |
| **Un solo agente** | El modelo multi-especialista con contexto limpio por fase es una decisión de diseño costosa pero deliberada, y es lo que permite las skills condicionales. |
| **Stores / multi-repo** | Fuera del caso de uso actual. Reevaluar sólo si aparece demanda concreta. |

---

## 10. Fuentes

**TemperAI** — análisis directo del repositorio en la rama `test`, commit `eb5ba4a`:
- `Assets/agents/*.agent.md` (12 archivos)
- `Assets/skills/**/SKILL.md` (58 archivos)
- `docs/friday-workflow.md`, `docs/agents.md`, `docs/skills.md`, `README.md`

**OpenSpec** (Fission-AI):
- [Repositorio](https://github.com/Fission-AI/OpenSpec)
- [docs/concepts.md](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md)
- [docs/getting-started.md](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md)
- [validate command (DeepWiki)](https://deepwiki.com/Fission-AI/OpenSpec/6.5-validate-command)
- [OpenSpec tutorial: CLI, AGENTS.md y ejemplos](https://redreamality.com/blog/openspec-tutorial-cli-commands-agents-md-examples/)
