# Diseño: el PRD entra al circuito de cambios (opción C — híbrido por nivel)

> Fecha: 2026-08-02 · Ítem PRD, surgido al implementar el ítem 6
> Estado: diseño acordado (opción C elegida por el usuario) — implementado en esta misma pasada
> Premisa del usuario: **el PRD siempre debe tener la definición completa del producto, sin faltantes** — las Features y user stories nacen de él.

---

## El problema (diagnóstico verificado)

**F1 — El PRD queda congelado tras la Fase 1.** Ningún camino posterior lo escribe: ni las Fases
4/5 (`spec-delta` y `spec-delta-apply` no lo mencionan — grep limpio), ni las rutas de cambio de
FRIDAY. La única vía que lo actualiza — Fase 1.2, delta de PRD ante input nuevo — no aparece en la
tabla "Detecting A Change Request" de `friday-analyst-communication`.

**F2 — Las rutas para capability nueva chocan con las reglas de las fases destino.** FRIDAY ruteaba
"comportamiento nunca especificado en Feature existente" → Fase 3, y "área nueva sobre PRD
aprobado" → Fase 2. Pero la Fase 3 tiene prohibido escribir stories no trazables al PRD §4, y la
Fase 2 particiona el §4 — un área que no está en el PRD no tiene de dónde salir. Y aunque se
escribiera, `temper-tasks` la rechazaría ("DO NOT create tasks for anything NOT in PRD §4").

**F3 — Fase 4 y Fases 2/3 reclamaban el mismo caso.** `spec-delta` admitía deltas con Features
agregadas (nivel proyecto) y stories agregadas (nivel Feature), mientras FRIDAY mandaba story nueva
→ Fase 3 y Feature nueva → Fase 2. Dos mecanismos para el mismo caso, y ninguno tocaba el PRD.

## El diseño (opción C)

Ruteo por nivel del cambio:

| Cambio | Ruta | El PRD |
|---|---|---|
| Criterios de una story existente (comportamiento) | Fase 4/5, como hoy | No se toca — granularidad por debajo del §4 |
| **Story agregada a una Feature existente** | **Fase 4/5** | El cambio incluye **siempre** un `DELTA.md` del PRD (§4 gana la capability) |
| **Story o Feature eliminada** | **Fase 4/5** | Ídem — §4 pierde la(s) capability(ies) |
| **Área / Feature nueva** | **Fase 1.2 primero** (elicitación + delta de PRD) → **Fase 2 incremental** para el área nueva → Fase 3 sus stories | Actualizado y aprobado **antes** de tocar `Plan/` |

Decisiones que lo sostienen:

1. **La Fase 4 ya no agrega Features.** `spec-delta` deja de aceptar `ADDED` a nivel proyecto —
   una Feature nueva son varias capabilities y eso necesita elicitación real (gaps, roles,
   contradicciones), que es maquinaria de Fase 1, no un delta mecánico. Las remociones de nivel
   proyecto sí siguen siendo Fase 4.
2. **El delta del PRD es un `DELTA.md` más del mismo cambio**: vive en
   `Docs/Functional-Analysis/Changes/DELTA.md`, se registra en `§ Pending changes` con los demás,
   se aprueba en el mismo gate y se aplica en el mismo turno. Secciones `ADDED / MODIFIED /
   REMOVED Capabilities` contra el §4, con `Was:`/`Why:` obligatorios igual que los criterios.
3. **Acoplamiento obligatorio**: un delta que agrega o quita una story, o quita una Feature, sin su
   delta de PRD en el mismo cambio, es inválido — regla non-negotiable en `spec-delta`.
4. **Un delta `ADDED` de user story carría la story completa** (título, capability para el §4, y
   sus criterios) — igual que `MODIFIED` carría el criterio completo. Es lo que mantiene la
   aplicación mecánica: Fase 5 crea el `STORY.md` desde el delta. Sus tareas las crea
   `temper-tasks` después, como con los criterios `ADDED`.
5. **El rationale del PRD va a `Docs/Functional-Analysis/HISTORY.md`** — fila nueva en la tabla de
   historias de `spec-delta-apply`, mismas reglas (rationale-only, no leer salvo pedido).
6. **Fase 2 incremental**: cuando `Plan/INDEX.md` ya existe con Features, `feature-decomposition`
   decompone **solo** las capabilities del §4 que ninguna Feature existente posee, propone solo las
   Features nuevas, y anexa al INDEX sin tocar las existentes. Nunca reagrupa lo aprobado.
7. **La auditoría verifica el invariante nuevo**: check C13 en `plan-integrity` — cada capability
   del §4 pertenece a exactamente una Feature, y cada story corresponde a una capability del §4.
   La sincronía PRD ↔ Plan/ deja de ser una esperanza y pasa a ser auditable.

## Qué NO cambia

- La Fase 1.2 en sí (delta analysis + elicitación + regeneración del PRD) — ya hace lo que este
  diseño necesita; solo faltaba rutearle los casos.
- `spec-generator` — sus reglas de trazabilidad al §4 vuelven a ser coherentes solas.
- `temper-tasks` — su validación contra el §4 vuelve a ser coherente sola.
- Cambios de criterios (comportamiento) — siguen sin tocar el PRD.

## Archivos tocados

| Archivo | Cambio |
|---|---|
| `assets/skills/workflow/analyst/spec-delta/SKILL.md` | niveles (PRD sí, Features-added no), formato del delta de PRD y de story completa, regla de acoplamiento |
| `assets/skills/workflow/analyst/spec-delta-apply/SKILL.md` | aplicar capabilities al §4, fila de HISTORY del PRD, checks Fase G |
| `assets/skills/workflow/friday/analyst-communication/SKILL.md` | tabla de ruteo: story nueva → Fase 4; área nueva → Fase 1.2 → Fase 2 incremental |
| `assets/agents/temper-analyst.agent.md` | tabla de detección + reglas de cambio (acoplamiento PRD) |
| `assets/skills/feature-decomposition/SKILL.md` | modo incremental (Plan/ existente) |
| `assets/skills/workflow/plan-integrity/SKILL.md` | C11 incluye `Docs/Functional-Analysis/Changes/`; check nuevo C13 (sincronía PRD §4 ↔ Plan/) |
