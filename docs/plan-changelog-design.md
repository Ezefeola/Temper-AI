# Diseño: `Plan/CHANGELOG.md` — índice global de cambios de especificación aplicados

> Fecha: 2026-08-02 · Ítem 6 del análisis (`docs/openspec-comparison.md` §4.4)
> Estado: diseño acordado — implementado en esta misma pasada

---

## El problema (diagnóstico verificado)

Cuando un cambio de especificación se aplica (Fase 5), su registro se **dispersa o se borra**:

1. La entrada en `Plan/INDEX.md § Pending changes` **se elimina** al aplicar.
2. El rationale queda en el `HISTORY.md` **de cada artefacto tocado** — correcto para "por qué esta
   regla es así", inútil para "qué cambió este mes" (habría que recorrer todos los `HISTORY.md`).
3. Los `Changes/` con los `DELTA.md` **se borran** — a propósito, su trabajo terminó.

Tres consecuencias concretas, verificadas contra los archivos:

- **`friday-work-status` promete responder _"what changed since last time"_ y no tiene fuente**: solo
  lee `INDEX.md`, donde los cambios aplicados ya no existen. Lector nombrado sin archivo que leer.
- **El template de `Docs/CHANGELOG.md` solo cubre la release inicial** (0.1.0). Cuando `temper-docs`
  regenere el changelog tras meses de cambios, no tiene de dónde sacar la evolución.
- **La unicidad del slug de cambio solo se chequea contra `§ Pending changes`** — que vive minutos.
  Un `product-discounts` reusado a los seis meses vuelve ambiguas todas las referencias históricas:
  las entradas `## [fecha] · product-discounts` de los `HISTORY.md` y los bloques
  `Obsolete since: · product-discounts` que esperan decisión del usuario.

## El diseño

**`Plan/CHANGELOG.md`** — una línea por cambio aplicado, el más nuevo arriba, sin rationale:

```markdown
# Plan Changelog

_One line per applied specification change, newest first. Written by
`workflow/analyst/spec-delta-apply` when a change is applied. This file answers what
changed and when; the why lives in each artifact's `HISTORY.md`._

- [2026-08-14] · **product-discounts** — inventory-management/register-new-product · criteria: 1 modified, 1 removed · tasks: 1 stale, 1 obsolete
```

### Deslinde con `Plan/HISTORY.md` (que ya existe)

| | `HISTORY.md` (por artefacto) | `Plan/CHANGELOG.md` (global) |
|---|---|---|
| Responde | *¿por qué esta regla es así?* | *¿qué cambió y cuándo?* |
| Contenido | `Was:` / `Why:` completos | una línea — slug, artefactos, conteos |
| Lo leen | nadie salvo pedido explícito | 3 lectores puntuales (abajo) |

Regla "link, never restate": el changelog indexa, nunca repite rationale.

### Escritor

`spec-delta-apply`, **Fase F, paso nuevo entre el carry de reconciliación y el borrado de
`Changes/`** — el registro debe existir **antes del punto de no retorno**, por la misma razón que la
reconciliación se copia antes de borrar los deltas. Idempotente en retry: si la línea del cambio ya
existe (una aplicación previa que falló después de este paso), se deja — coherente con
"already-applied is not a failure". Check nuevo en la Fase G y línea en el reporte de la Fase H.

### Lectores (los tres, cableados — sin lector el archivo nace huérfano)

| Lector | Cuándo lo abre | Cambio |
|---|---|---|
| `friday-work-status` | solo si el usuario pregunta qué cambió | fila nueva en su tabla de lecturas |
| `temper-docs` | solo al generar `Docs/CHANGELOG.md` | nota de fuente de evolución en el template |
| `spec-delta` | solo al nombrar un cambio nuevo (Fase A) | unicidad del slug también contra el histórico |

**Nadie lo carga por defecto.** Ningún implementador lo lee, FRIDAY no lo lee en startup, ninguna
fase del analyst lo toca fuera de las dos nombradas. Por eso es un archivo aparte y no una sección
del `INDEX.md`: el INDEX lo leen todos en todas las sesiones; un log que crece para siempre no puede
vivir ahí. Una línea por cambio ≈ costo de lectura trivial incluso tras cientos de cambios; si algún
día molesta, se rota por año — no ahora.

## Qué NO cambia

- `HISTORY.md` — contrato intacto (rationale-only, "do not read unless asked").
- `document-ownership` — su tabla cubre `Docs/` y README; el árbol `Plan/` se gobierna por las
  skills del pipeline, igual que `INDEX.md` y `HISTORY.md`.
- El borrado de `Changes/` y de la entrada `§ Pending changes` — igual que hoy, solo que después
  de registrar la línea.

## Archivos tocados

| Archivo | Cambio |
|---|---|
| `assets/skills/workflow/analyst/spec-delta-apply/SKILL.md` | Fase F paso nuevo + check Fase G + línea en reporte Fase H + regla absoluta |
| `assets/skills/workflow/analyst/spec-delta/SKILL.md` | Fase A: unicidad del slug también contra `Plan/CHANGELOG.md` |
| `assets/skills/workflow/friday/work-status/SKILL.md` | fila nueva: cambios ya aplicados ← `Plan/CHANGELOG.md` |
| `assets/skills/workflow/docs/document-templates/SKILL.md` | template del changelog: fuente de las entradas de evolución |
