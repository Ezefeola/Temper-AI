# TemperAI vs. OpenSpec (Fission-AI) — Análisis comparativo

> Fecha: 2026-08-02
> Referencia: [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) — estado verificado a agosto 2026 (workflow `/opsx:*` con artefactos guiados, `explore`, perfiles de intensidad).
> Premisa de diseño de TemperAI: **todo puramente agéntico, con skills — sin comandos que el usuario pueda olvidar de correr.** Esta comparación evalúa qué prácticas de OpenSpec valen la pena, adaptadas a esa premisa, no copiadas.

---

## 1. Filosofías

| | OpenSpec | TemperAI |
|---|---|---|
| Naturaleza | CLI + slash commands + instrucciones para 30+ asistentes | Agentes con contratos (`.agent.md`) + skills bajo demanda |
| Filosofía declarada | "Fluid not rigid, iterative not waterfall, easy not complex" | Rigor primero: gates, fases, aprobación explícita, un agente por sesión |
| Quién ejecuta el proceso | El usuario dispara cada etapa (`/opsx:propose`, `/opsx:apply`, `/opsx:archive`, `openspec validate`) | El orquestador (FRIDAY) enruta y encadena; el usuario solo aprueba |
| Modo de falla central | El humano se olvida de un paso (el clásico: aprobar y no archivar) | El agente viola su contrato (mitigado con prohibiciones absolutas y checkpoints) |
| Adopción brownfield | Ligera: las specs nacen vacías y crecen cambio a cambio | Pesada pero completa: `temper-discovery` hace ingeniería inversa con evidencia `file:line` antes del PRD |

---

## 2. Mapeo concepto a concepto

| Concepto | OpenSpec | TemperAI | Lectura |
|---|---|---|---|
| Verdad actual | `openspec/specs/` | Criterios en `Plan/Features/**/STORY.md` | Equivalente. TemperAI agrega jerarquía Feature → Story → Criterion |
| Unidad de requisito | Requirement con "SHALL" + `#### Scenario:` WHEN/THEN | `### Criterion:` con statement + escenarios Given/When/Then etiquetados **Happy/Edge/Error** | Equivalente. Los labels de TemperAI mapean mejor a casos de test |
| Propuesta de cambio | `changes/<slug>/` con `proposal.md`, `specs/` (deltas), `design.md`, `tasks.md` | `DELTA.md` junto a cada artefacto afectado + registro en `Plan/INDEX.md § Pending changes` | Equivalente en el delta (ambos usan ADDED/MODIFIED/REMOVED). OpenSpec agrupa todo el cambio en una carpeta; TemperAI lo coloca junto al artefacto y lo ata por slug |
| Contexto de la propuesta | `proposal.md` (rationale y alcance) | El delta lleva `Was:`/`Why:` por criterio; el rationale sobrevive en `HISTORY.md` | TemperAI conserva el "por qué" **después** de aplicar; OpenSpec lo archiva completo |
| Aplicar el cambio | `/opsx:apply` — el asistente implementa y tilda `tasks.md` | Fase 5 del analyst aplica la spec **en el mismo turno de la aprobación**; la implementación va después, tarea por tarea, delegada por FRIDAY | Diferencia estructural: OpenSpec mezcla "actualizar spec" con "implementar"; TemperAI los separa |
| Archivar / consolidar | `/opsx:archive` o `openspec archive` — **paso manual** que mueve el cambio a `archive/` y actualiza `specs/` | No existe como paso: `spec-delta-apply` mergea los deltas, marca tareas `stale`/`obsolete`, escribe `HISTORY.md` y borra `Changes/` — todo dentro del turno de aprobación | **El punto que valida la premisa de TemperAI.** El archive olvidado deja specs desactualizadas silenciosamente; TemperAI eliminó ese estado por diseño |
| Validación | `openspec validate --strict` — chequeo estructural on-demand | Self-verify de cada escritor (temper-tasks Fase 6, pre-flight de spec-delta-apply). **Sin equivalente global on-read** | **El gap más claro a favor de OpenSpec** — ver §4.1 |
| Visibilidad | `openspec list / show / diff` | Skill `friday-work-status` (read-only, a pedido) + el propio `DELTA.md` como diff legible | Cubierto agénticamente |
| Exploración previa | `/opsx:explore` — pensar el problema "sin stakes", antes de proponer | No existe un modo sin artefactos; lo más cercano es el architect Mode B (problem-solving), que ya produce reportes y decisiones | Gap menor — ver §4.2 |
| Intensidad del proceso | `openspec config profile` — el usuario elige cuánta ceremonia | Ceremonia fija: PRD → Features → Stories → Tasks siempre completo (FRIDAY clasifica complejidad, pero solo para rutear, no para acortar el pipeline) | Gap con matices — ver §4.3 |
| Convenciones del proyecto | `project.md` + `AGENTS.md` | `backend-config.md` (decisiones del architect) + las skills mismas como convenciones ejecutables | TemperAI resuelve esto mejor: la convención es una skill que el agente carga, no un texto que ojalá lea |
| Cambios ya implementados que se vuelven inválidos | Nada — un cambio archivado no toca tareas previas | `stale`/`obsolete` con bloque de alcance de rework (`Stale since:` con qué remover y qué no tocar) | **Ventaja fuerte de TemperAI** |
| Datos existentes que violan la nueva regla | Nada | `§ Pending reconciliation` → tarea trazada al mismo criterio | **Ventaja fuerte de TemperAI** |
| Conflicto entre cambios pendientes | Posible: dos changes pueden tocar la misma spec | Prohibido: un solo cambio pendiente por artefacto, con explicación de por qué se previene en vez de detectarse | **Ventaja de TemperAI** |
| Elicitación de requisitos | No es su dominio — asume que el humano trae el contexto | Analyst con gap reports, contradicciones bloqueantes, elicitation log persistente | **Ventaja de TemperAI** (OpenSpec ni compite acá) |

---

## 3. Lo que TemperAI ya hace mejor que OpenSpec

1. **Cerró el modo de falla del archive manual.** La regla de `spec-delta-apply` ("¿qué ve el usuario si el paso nunca corre? Lo mismo que si hubiera corrido — entonces no puede ser salteable") es exactamente la crítica correcta al diseño de OpenSpec, resuelta por diseño y no por disciplina.
2. **El cambio de spec alcanza al trabajo ya hecho.** OpenSpec actualiza `specs/` y sigue; TemperAI invalida las tareas afectadas con instrucciones de rework acotadas. En uso organizacional sostenido (meses de cambios) esta es la diferencia entre spec viva y spec decorativa.
3. **Roles separados con contratos.** OpenSpec es un solo asistente con etapas; TemperAI separa analista/arquitecto/tasker/implementadores/tester con prohibiciones cruzadas y ownership de documentos. Para un equipo, eso da auditabilidad de quién puede tocar qué.
4. **Brownfield con evidencia.** `temper-discovery` produce verdad citada `file:line` y preguntas abiertas para el analyst; OpenSpec simplemente empieza a especificar desde el próximo cambio.

---

## 4. Lo que OpenSpec tiene y a TemperAI le falta (con adaptación agéntica)

### 4.1 Validación estructural — `openspec validate` ⭐ prioridad
Es la práctica más valiosa a adoptar. OpenSpec la implementa como comando (el usuario debe acordarse — irónico), TemperAI puede hacerla **automática en los puntos de entrada**:

- Una skill `workflow/plan-integrity` con la checklist canónica: `Location` resuelve, `Dependencies` sin ciclos ni referencias rotas, `Implements:` resuelve a criterios existentes, cobertura total de criterios, slugs únicos, sin `§ Pending reconciliation` huérfano, status sincronizado entre task file e `INDEX.md`.
- La cargan: FRIDAY al retomar un workflow con `Plan/` existente (chequeo liviano), y todo agente de implementación sobre **su** tarea antes de empezar (chequeo local).
- Hoy esa checklist ya existe — pero embebida en la Fase 6 de `temper-tasks` y solo corre al generar. Extraerla a una skill compartida le da un lector en cada sesión, sin comandos.

### 4.2 Exploración sin stakes — `/opsx:explore`
OpenSpec reconoce que a veces hay que pensar antes de proponer, sin producir artefactos. En TemperAI toda entrada al architect ya genera reportes/propuestas con gates. Adaptación: un modo "exploración" (skill del architect o clasificación de FRIDAY) declarado explícitamente como *no produce artefactos ni decisiones — conversación técnica que termina en un resumen descartable o en la recomendación de abrir un cambio formal*. Barato de agregar y evita que el usuario charle "por afuera" del sistema para no disparar ceremonia.

### 4.3 Intensidad configurable — `config profile`
OpenSpec deja elegir cuánta ceremonia; TemperAI corre el pipeline completo siempre. Para un producto chico o un cambio trivial, PRD → Features → Stories → Tasks es mucho. La adaptación **no** es un comando ni un perfil: FRIDAY ya clasifica complejidad (Simple/Medium/Complex) — hoy solo la usa para rutear. Podría proponer en el plan una versión abreviada del pipeline para alcances chicos (p. ej. una sola Feature implícita), **siempre como propuesta que el usuario aprueba en el gate**, nunca como decisión silenciosa. Es una decisión de producto con trade-off real contra los invariantes actuales ("Never skip Phase 2"), así que merece discusión antes de implementarse.

### 4.4 Registro global de cambios aplicados — `archive/` fechado
OpenSpec conserva cada cambio completo, fechado, en un solo lugar. TemperAI conserva el rationale **por artefacto** (`HISTORY.md` junto a cada story) y borra los `Changes/`. Para preguntas del tipo "¿qué cambió en el producto este trimestre?" hay que recorrer todos los `HISTORY.md`. Opción liviana y agéntica: que `spec-delta-apply` agregue una línea (fecha, slug, artefactos tocados) a un `Plan/CHANGELOG.md` al aplicar. Costo casi nulo; le da a `temper-docs` una fuente directa para el changelog de producto.

---

## 5. Conclusión

La comparación **valida la decisión de diseño central de TemperAI**: los dos comandos más críticos de OpenSpec (`archive` y `validate`) son precisamente los que un humano se olvida de correr, y TemperAI ya eliminó el primero por diseño. El segundo — validación estructural — es el gap real a cerrar, y se cierra mejor que en OpenSpec: como skill que los agentes cargan automáticamente en los puntos de entrada, no como comando.

Del resto, TemperAI está por delante en todo lo que importa para uso organizacional sostenido (propagación de cambios, reconciliación de datos, elicitación, roles). Lo que vale la pena mirar de OpenSpec es su **liviandad**: el modo explore y la ceremonia escalable son las dos ideas que harían a TemperAI más usable en el día a día sin sacrificar el rigor en lo que sí lo necesita.

Orden sugerido de adopción:
1. `workflow/plan-integrity` (§4.1) — cierra el gap más serio, cero fricción nueva.
2. Changelog global al aplicar cambios (§4.4) — una línea de esfuerzo, mejora auditoría.
3. Modo exploración (§4.2) — mejora de experiencia, bajo riesgo.
4. Ceremonia escalable (§4.3) — discutir primero; toca invariantes del workflow.
