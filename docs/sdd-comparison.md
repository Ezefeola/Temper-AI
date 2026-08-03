# TemperAI vs. Spec Driven Development — Análisis comparativo

> Fecha: 2026-08-02
> Alcance: los 10 agentes de `assets/agents/` y las skills de `assets/skills/` que gobiernan el pipeline de especificación (criterion-format, spec-generator, spec-delta, spec-delta-apply, task-lifecycle, feature-decomposition, elicitation-log).

---

## 1. Principios de Spec Driven Development y cómo TemperAI los cumple

| # | Principio SDD | Implementación en TemperAI | Veredicto |
|---|---|---|---|
| 1 | **La spec es la única fuente de verdad** | El bloque `### Criterion:` (skill `workflow/criterion-format`) es la unidad canónica de comportamiento. Las tareas lo referencian por slug en `Implements:` y tienen **prohibido copiar su texto** — anti-drift explícito. Los agentes de implementación leen la regla desde el `STORY.md`, nunca desde la tarea. | ✅ Cumplido con rigor superior al promedio |
| 2 | **Intención antes que implementación** | Pipeline gateado: Discovery (brownfield) → PRD (Fase 1) → Features (Fase 2) → User Stories (Fase 3) → Arquitectura → Tareas → Implementación. FRIDAY prohíbe saltear fases ("Never skip Phase 2/3"). | ✅ Cumplido |
| 3 | **Separación what/how — specs agnósticas de implementación** | Reglas de tolerancia cero en `spec-generator` y `temper-tasks`: sin códigos HTTP, sin tipos, sin nombres de clases, sin rutas, sin capas, sin paths. Los errores se expresan como condiciones de negocio ("la operación se rechaza"), nunca "returns 400". | ✅ Cumplido — es de lo más estricto del ecosistema |
| 4 | **Trazabilidad requisito → tarea → código → test** | Cadena completa: PRD §4 → Feature → Story → Criterion → `Implements:` de la tarea → escenarios Happy/Edge/Error → tests del tester. Cobertura obligatoria: todo criterio debe aparecer en al menos una tarea; una tarea sin criterio asignable **detiene y reporta**. | ✅ Cumplido |
| 5 | **Aprobación humana en cada puerta** | FRIDAY define palabras de aprobación explícitas, rechaza aprobación por entusiasmo/silencio, un agente por sesión, checkpoint obligatorio tras cada especialista. La implementación termina en `pending-review`; solo el usuario (vía FRIDAY) marca `done`. | ✅ Cumplido — más estricto que Spec Kit u OpenSpec |
| 6 | **Los cambios pasan primero por la spec (spec-first change)** | Fases 4/5 del analyst: regla de detección ("si el artefacto ya existe en `Plan/`, es un cambio, no una generación"), `DELTA.md` con ADDED/MODIFIED/REMOVED, gate de aprobación, aplicación en el mismo turno, propagación a tareas (`stale`/`obsolete`) y reconciliación de datos existentes. | ✅ Cumplido — y va más lejos que SDD estándar (ver §3) |
| 7 | **Specs verificables/testeables** | Todo criterio exige statement asertivo + escenarios Given/When/Then verificables por un humano sin leer código. El tester mapea escenarios → tests con convención de nombres. | ✅ Cumplido en el formato; ⚠️ ver gap G2 sobre el cierre del ciclo |
| 8 | **Validación continua de consistencia** | Validación **en escritura**: `temper-tasks` Fase 6 (self-verify de 10 checks), pre-flight de `spec-delta-apply`, regla "one pending change per target". Pero **no existe validación en lectura ni global**: nada detecta un `Plan/` roto por edición manual o drift entre sesiones. `spec-delta-apply` lo reconoce como riesgo residual explícito. | ⚠️ Parcial — ver gap G1 |
| 9 | **Spec viva que evoluciona con el producto** | `HISTORY.md` conserva el rationale de cada cambio; `Was:`/`Why:` en los deltas; el elicitation log sobrevive al artefacto que produjo. | ✅ Cumplido |

---

## 2. Análisis por agente

| Agente | Rol SDD | Fortalezas | Observaciones |
|---|---|---|---|
| `temper-friday` | Orquestador y guardián de las puertas | Gates de aprobación explícitos, clasificación de requests, estado persistente mínimo, checkpoint obligatorio, prohibiciones absolutas de implementar. La regla "aprobar y aplicar un cambio son un solo turno" codifica la filosofía anti-comandos. | El contrato es largo; la carga real vive en skills bajo demanda, lo cual es correcto. |
| `temper-discovery` | Entrada brownfield — spec desde código | AS-IS puro con evidencia `file:line`, scope gate con el usuario, coverage self-audit, `open-questions.md` en vez de inventar intención. Nunca escribe el PRD. | Solo corre en la **entrada** al workflow. No hay re-discovery para detectar drift código↔spec posterior (gap G4). |
| `temper-analyst` | Dueño de la especificación (5 fases) | Elicitation log persistente (las preguntas sobreviven la sesión), reportes estructurados, detección de contradicciones bloqueante, clasificación de incertidumbre, self-questioning antes de preguntar al usuario. Fases 4/5 = cambio spec-first. | El mejor agente del set desde la óptica SDD. |
| `temper-architect` | Decisiones técnicas post-spec | Justificación trazable al contexto, anti over-engineering, no posee la decisión. No lee specs ni produce `design.md` (eliminado del pipeline deliberadamente). | La arquitectura traza al PRD, no a los criterios — decisión consciente que simplifica, a cambio de que ningún documento técnico referencie criterios concretos. |
| `temper-tasks` | Puente spec → ejecución | `Implements:` como única conexión (sin copias), cobertura total obligatoria, slugs descriptivos sin números, self-verify de integridad, reconciliación de datos pendientes, renames con mapa para FRIDAY. | Es hoy el único "validador" de la integridad de `Plan/` — pero solo corre cuando genera tareas (gap G1). |
| `temper-backend` / `temper-frontend` | Implementación fiel a spec + skills | Skills como ley, checkpoint de skills cargadas antes de codificar, build gate, validación contra las reglas de cada skill cargada, nunca marca `done`, stop-and-ask ante lo no cubierto. | El **modo direct-action** es un escape del SDD sin reconciliación posterior (gap G3). |
| `temper-tester` | Verificación de escenarios | Lee los criterios de `Implements:` completos; los labels Happy/Edge/Error son el mapa spec → casos de test; determinismo obligatorio. | Nada marca los checkboxes `- [ ]` de los escenarios (gap G2). |
| `temper-devops` / `temper-docs` | Soporte | `document-ownership` evita duplicación entre agentes ("link, never restate") — coherente con fuente-única. | Sin observaciones SDD relevantes. |

---

## 3. Donde TemperAI supera al SDD estándar

1. **Propagación de cambios a trabajo ya hecho.** Los estados `stale`/`obsolete` con bloque `Stale since:` (qué criterio cambió, qué remover, qué no tocar) no existen en Spec Kit ni en OpenSpec. Es la pieza que evita que un cambio de spec deje código viejo conviviendo con el nuevo.
2. **Reconciliación de datos existentes.** `§ Pending reconciliation`: cuando un cambio de regla deja datos ya almacenados en violación, el usuario decide en el gate y eso se vuelve tarea trazada al mismo criterio. Ninguna metodología SDD popular contempla esto.
3. **Aplicación en el mismo turno de la aprobación.** Elimina por diseño el estado "aprobado pero no aplicado" — el modo de falla clásico del `archive` manual.
4. **Un cambio pendiente por artefacto.** Previene (en vez de detectar) el conflicto silencioso de dos deltas sobre el mismo criterio.
5. **Disciplina de elicitación.** Log persistente con estados (`open`/`answered`/`resolved`/`follow-up`), transcripción literal de respuestas del usuario, prohibición de re-elicitar de memoria.

---

## 4. Gaps contra los principios SDD

### G1 — No hay validación de integridad en lectura (principio 8)
Toda la validación de `Plan/` ocurre **cuando alguien escribe**: temper-tasks al generar, spec-delta-apply al aplicar. Nadie valida al **leer**: si el usuario edita un `STORY.md` a mano, borra una carpeta o un `Implements:` queda colgado entre sesiones, el primer agente que lo pisa se frena a mitad de tarea (o peor, no lo nota). `spec-delta-apply` lo declara "outside this design", pero un sistema puramente agéntico puede cerrarlo sin comandos:
- **Adaptación agéntica:** una skill `workflow/plan-integrity` con la checklist canónica (hoy duplicada de facto en la Fase 6 de temper-tasks), cargada por FRIDAY al retomar un workflow con `Plan/` existente y por todo agente de implementación antes de consumir una tarea. El usuario no corre nada; el sistema se audita solo en los puntos de entrada.

### G2 — Los checkboxes de escenarios no tienen escritor (principio 7)
Todo escenario se escribe como `- [ ]`, pero **ningún agente ni skill define quién lo marca**: no hay ninguna instrucción de tildarlos ni ningún `[x]` en todo `assets/`. Es un artefacto huérfano: sugiere un tracking que no ocurre. Dos salidas coherentes:
- que el tester (o FRIDAY al aprobar) los marque como registro de verificación, o
- quitar el checkbox del formato y dejar el guion, si el estado de verificación ya vive en el status de la tarea de testing.

### G3 — El modo direct-action es un escape sin retorno a la spec (principios 1 y 6)
Está bien que exista (pragmatismo aprobado explícitamente por el usuario), pero después de una acción directa **el código ya no coincide con la spec y nada lo señala** — exactamente el estado que las Fases 4/5 existen para impedir. Adaptación agéntica mínima: al cerrar una direct-action que tocó comportamiento especificado, FRIDAY registra una nota de deuda de spec (p. ej. en `§ Pending changes` o en el estado) para que el analyst la reconcilie después.

### G4 — Sin re-verificación código↔spec posterior a la entrada (principio 1)
`temper-discovery` reconstruye la verdad al entrar a un brownfield, pero nunca se vuelve a comparar el código contra los criterios una vez que el pipeline corre (el riesgo crece con G3 y con ediciones manuales). Una skill de auditoría bajo demanda ("verificá que el código de esta Feature satisface sus criterios") cubriría el ciclo completo sin agregar ceremonia al flujo normal.

### G5 — Los requisitos no funcionales quedan arriba del embudo
El PRD los captura ("as described by the user"), pero el criterio es funcional por definición y las stories no los bajan. El síntoma ya existe en el sistema: los bugs no funcionales necesitan un `## Expected behaviour` inline con `Implements: none`, es decir, reglas fuera de la spec. Si TemperAI apunta a uso organizacional, performance/seguridad/escalabilidad van a necesitar un hogar de primera clase (aunque sea una sección de constraints por Feature que las tareas puedan referenciar).

---

## 5. Opinión general

TemperAI **respeta los principios de SDD y en varios ejes los supera** — trazabilidad por criterio, cambio spec-first con propagación a tareas, y gates humanos son de nivel superior a las herramientas de referencia. Los gaps reales no están en el flujo feliz sino en los **bordes**: qué pasa cuando alguien escribe fuera del pipeline (G1, G4), cuando el escape pragmático se usa (G3), y los dos artefactos con ciclo incompleto (G2, G5). Todos son cerrables de forma puramente agéntica, sin introducir un solo comando.
