# Diseño: `workflow/plan-integrity` — validación de integridad de `Plan/` en lectura

> Fecha: 2026-08-02 · Ítem 1 del análisis en `docs/sdd-comparison.md` (G1) y `docs/openspec-comparison.md` (§4.1)
> Estado: diseño acordado — implementado en esta misma pasada

---

## El problema (diagnóstico verificado)

La validación de `Plan/` existe pero **solo corre cuando alguien escribe**:

- `temper-tasks` Fase 6 se auto-verifica al generar tareas (10 checks).
- `spec-delta-apply` hace pre-flight al aplicar un cambio (deltas contra targets).
- Los implementadores validan **su** tarea al leerla (fila en INDEX, `Location` resuelve, work item existe, `Implements:` resuelve) — esto ya existe y no se toca.

Lo que **nadie** valida en lectura son los chequeos **transversales**, que solo corren dentro de la
Fase 6 en el momento de generar:

1. **Cobertura de criterios** — un criterio cuyo task file fue borrado a mano queda sin dueño y
   ningún implementador lo va a pisar, porque justamente no hay task que lo pise.
2. **Ciclos y referencias rotas en el grafo de dependencias** — cada implementador chequea sus
   dependencias, no el grafo.
3. **Unicidad global de slugs** — el slug es la clave de referencia de todo el sistema
   (`Dependencies:`, `Work Item ID:`, filas del INDEX, friday-state). Un duplicado no es "trabajo
   repetido" sino **identidad ambigua**. El pipeline no puede producirlo; edición manual, un merge
   mal resuelto o un conflicto de sincronización de OneDrive sí.
4. **Sincronía de status** entre task file e `INDEX.md`.
5. **Secciones `§` huérfanas** — entradas de `Pending changes` / `Pending reconciliation` colgadas.

Y además: **estados que pueden quedar estancados para siempre** porque su destrabador es un evento
que puede no ocurrir nunca:

| Estado | Quién destraba | El agujero |
|---|---|---|
| `obsolete` | decisión del usuario | se reporta una vez al aplicar el cambio; nada la vuelve a pedir |
| `stale` | FRIDAY lo re-delega | nada obliga a priorizarlo frente a trabajo nuevo |
| `in-progress` | el implementador al terminar | una sesión muerta lo deja eterno y bloquea el readiness de sus dependientes |
| `pending-review` | el usuario al aprobar | una sesión abandonada lo deja colgado |

El costo de descubrir todo esto hoy: el implementador que pisa la inconsistencia frena **a mitad de
sesión** — el momento más caro, nombrado por la propia Fase 6 ("costs a whole session").

## El diseño

Una skill `workflow/plan-integrity` con el **checklist canónico** (extraído de la Fase 6 de
`temper-tasks`, que pasa a referenciarla) y **dos niveles de ejecución**:

### Nivel 1 — chequeo de INDEX (FRIDAY, barato)

- **Cuándo:** cada vez que FRIDAY ya está leyendo `Plan/INDEX.md` por otra razón (retomar,
  delegar, responder status). Nunca abre task files para esto — INDEX + `friday-state.json` solamente.
- **Cómo reporta:** silencioso cuando está limpio; **anuncia solo si encuentra algo** (decisión del
  usuario, 2026-08-02).
- **Qué chequea:** slugs duplicados en el INDEX, `Dependencies` que nombran IDs sin fila, filas
  malformadas, y estados estancados (`in-progress` sin ciclo vivo en el state, `obsolete`/`stale`
  ignorados mientras se delega trabajo nuevo, `pending-review` sin aprobación pendiente en el state).
- **Qué hace con un hallazgo:** lo anuncia y propone la acción mínima (ofrecer auditoría nivel 2,
  recovery, o la decisión de usuario que falta). Nunca edita `Plan/` para arreglar.

### Nivel 2 — auditoría completa (`temper-tasks` en modo auditoría, cara)

- **Quién:** `temper-tasks` — el único agente cuyo contrato ya abarca todo el árbol `Plan/`.
  No se crea ningún agente nuevo.
- **Read-only:** produce un reporte de hallazgos; no arregla nada. Los fixes son trabajo aparte,
  aprobado por separado.
- **Cuándo la ofrece FRIDAY** (el usuario aprueba, como toda delegación):
  - por señal: anomalía del nivel 1, un implementador que reportó referencia rota, una recovery
    que tocó `Plan/`;
  - **punto fijo: antes de delegar la primera tarea de implementación de cada Feature** (decisión
    del usuario, 2026-08-02) — el último momento barato para descubrir un criterio sin cobertura.
- **Qué chequea:** el checklist canónico completo — el de la Fase 6 generalizado, más cobertura de
  criterios, sincronía de status task file ↔ INDEX, task files huérfanos en disco que el INDEX no
  lista, y consistencia de `§ Pending changes` / `§ Pending reconciliation` contra el disco.

### Semántica dual del checklist

El mismo checklist corre en dos momentos con expectativas distintas en dos checks:

| Check | En escritura (Fase 6) | En auditoría |
|---|---|---|
| `§ Pending reconciliation` | debe quedar vacío (toda entrada se volvió task) | una entrada es trabajo pendiente legítimo — se reporta como pendiente, no como violación |
| `§ Pending changes` | n/a (temper-tasks no aplica cambios) | toda entrada debe tener sus `DELTA.md` en disco, y todo `Changes/` en disco debe estar listado |

## Qué NO cambia

- Los chequeos locales de los implementadores (ya existen, bien puestos).
- El pre-flight de `spec-delta-apply` (valida deltas contra targets — otra cosa).
- `friday-state-schema` (valida el state file, no `Plan/`; el nivel 1 lo referencia, no lo duplica).

## Archivos tocados

| Archivo | Cambio |
|---|---|
| `assets/skills/workflow/plan-integrity/SKILL.md` | **Nuevo** — checklist canónico + niveles 1 y 2 |
| `assets/agents/temper-friday.agent.md` | Skill Loading Policy: cuándo cargar `plan-integrity` |
| `assets/agents/temper-tasks.agent.md` | Fase 6 referencia el checklist en vez de duplicarlo; nueva sección de modo auditoría; tabla de skills |
| `assets/skills/workflow/friday/implementation-delegation/SKILL.md` | Oferta de auditoría antes de la primera tarea de una Feature + línea en el pre-delegation checklist |
| `assets/docs/skills-catalog.md` | Fila nueva en "Tasking and workflow" |
