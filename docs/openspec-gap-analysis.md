# TemperAI vs OpenSpec — Análisis comparativo y backlog de mejoras

> **Estado:** **el backlog original está cerrado.** Las nueve deudas DEU-01…DEU-09 y las mejoras MEJ-01…MEJ-06 y MEJ-08…MEJ-10 están implementadas (ver §0); **MEJ-07 está descartado** — MEJ-10 lo reemplazó. **Con MEJ-09 no queda nada de OpenSpec sin adaptar.** Lo que sigue sale de la lista de candidatos de §0, no de este documento.
> **Fecha del análisis:** 2026-07-31 · **Última actualización:** 2026-08-02 (Olas 0 a 12 ejecutadas)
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
| **MEJ-03** | Criterio como objeto de primera clase + delta de especificación con gate atómico + `HISTORY.md` + trazabilidad `Implements:` + estados `stale`/`obsolete` | ✅ Hecho |
| **MEJ-04** | El procedimiento de aplicación ya venía en `spec-delta-apply`. Se le sumó exclusividad de target entre cambios pendientes y el bloque `Stale since:` / `Obsolete since:` en la task | ✅ Hecho |
| **MEJ-02** | Punto 1 cerrado por innecesario. Punto 2 — trabajo de reconciliación: la pregunta por lo que ya existe, en el gate; la task declara el criterio que ya existe; `§ Pending reconciliation` como hogar durable. Punto 3 — `Bugs/` y `Refactors/` de primera clase: la elección work item / direct action es del usuario, el triage por criterio es de `temper-tasks` | ✅ Hecho |
| **MEJ-10** | La charla de elicitación pasa a vivir en un log durable que el analyst escribe y sobrevive al PRD. FRIDAY deja de guardar respuestas en su state: lee las preguntas del archivo, pregunta en tandas de 5 y transcribe ahí mismo. Reemplaza a MEJ-07, descartado | ✅ Hecho |
| **DEU-06** | `assets/commands/` eliminado — los tres comandos apuntaban a artefactos inexistentes y el instalador nunca los desplegó (no hay `CommandsPath`) | ✅ Hecho |
| **DEU-05** | La orden inejecutable *"start a NEW conversation"* borrada de 6 agentes (no 5) y el título reformulado a disciplina de lectura. La recomendación del ítem —moverla al orquestador— descartada: los especialistas son `mode: subagent` y ya arrancan con contexto propio | ✅ Hecho |
| **DEU-02** | `token-budget` eliminada entera, no corregida. El ítem describía dos filas duplicadas; la skill no la cargaba ningún agente, sus reglas se dirigían a un agente con prohibición absoluta de cumplirlas, y `.temper/budget.md` no lo escribe nadie. De paso, los dos catálogos de skills al día | ✅ Hecho |
| **DEU-08** | `temper-review` borrado entero — 10 archivos. La pregunta *"¿sigue en el flujo?"* estaba mal planteada: **hace rato que no estaba**. Su build gate ya era redundante con MEJ-06, no podía escribir su propio entregable (único agente sin `edit: allow`) y su matriz de trazabilidad ya la cubren `temper-tasks` + `temper-backend`. De paso, `temper-frontend` pasó a verificar criterios al cerrar, como el backend | ✅ Hecho |
| **DEU-07** | `snapshot`, `incremental` y `budget` borrados enteros — 15 archivos, primera vez que el backlog toca `src/`. No estaban desactualizados: eran **no-ops garantizados**, tres lectores de archivos que ningún agente escribe. `snapshot` no estaba en ninguna lista previa | ✅ Hecho |
| **DEU-03** | La pregunta del ítem (*¿`temper-docs` sin skills es intencional?*) tenía respuesta y no era el problema. Debajo había **dos agentes produciendo el mismo documento de endpoints**, porque la frontera architect ↔ docs estaba escrita **tres veces** y la copia que leía el docs agent omitía tres documentos. Nueva skill `document-ownership` con la tabla única; un solo `Docs/API.md` producido por el architect desde el backend construido; `temper-frontend` pasa a leerlo — era un huérfano con lector nombrado e inexistente. Las plantillas salieron a skill y el agente bajó de 657 a 215 líneas | ✅ Hecho |
| **DEU-04 + MEJ-05** | Abiertos juntos: el path C de MEJ-05 y DEU-04 eran el mismo trabajo. Los dos diagnósticos eran secundarios — la validación **ya existía con 20 reglas**, y tenía dos violaciones vivas que nunca detectó: el único state file real del repo (`status: "idle"`, inválido desde junio) y el camino de discovery entero, cuyos siete valores de ciclo el schema no admitía. Se borró `session_metrics` (14 campos, un lector, tres derivados) junto con `session-mode-recommendation`, y el schema dejó de enumerar el vocabulario que es de cada skill `*-communication` | ✅ Hecho |
| **MEJ-08** | No se hizo ejecutable el paralelismo: se borró el planificador. FRIDAY nunca leyó `BUILD.md`, así que los grupos no tenían ejecutor; sin paralelismo —decisión del usuario— el archivo quedaba duplicando `Plan/INDEX.md`. Se borraron `temper-plan` y `BUILD.md` enteros | ✅ Hecho |
| **MEJ-09** | Replanteado antes de tocarlo, como estaba anotado. La premisa era cierta (`temper-ai status` no mira `Plan/` ni `.temper/`), la solución no: proponía comandos de CLI, que es como lo resuelve OpenSpec **porque no tiene orquestador**. FRIDAY ya tenía la autoridad de responder el estado y ninguna instrucción de cómo — el patrón de DEU-09 otra vez. Nueva skill `friday-work-status`, a pedido, read-only, que cuenta desde `Plan/INDEX.md` y **no** desde los arrays del state. Cierra la cobertura de OpenSpec | ✅ Hecho |
| **DEU-09** | `temper-devops` cierra tasks sin verificar nada. El agujero real no era el build gate ausente sino que emitía `Completion criterion met: [yes/no]` y pasaba a `pending-review` **con cualquiera de los dos**. La receta que traía el ítem (el comando de build de su stack, decisión 5 de MEJ-06) no transfería: devops no produce nada compilable. Recibió un gate propio —`docker compose config` y parse del YAML del workflow—, criterio bloqueante, y `the constitution` reemplazado por `backend-config.md`. Primer ítem fuera del backlog original | ✅ Hecho |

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

### MEJ-03 — implementado

> Diseño cerrado en §6 MEJ-03 (§03.2 a §03.7); superficie en §03.8. **16 archivos, contra 14 estimados.**

#### Estado de la implementación

| Archivo | Estado |
|---|---|
| 🆕 `workflow/criterion-format/SKILL.md` | ✅ creada — 159 líneas |
| 🆕 `workflow/analyst/spec-delta/SKILL.md` | ✅ creada — 245 líneas |
| 🆕 `workflow/analyst/spec-delta-apply/SKILL.md` | ✅ creada — 266 líneas |
| `spec-generator/SKILL.md` | ✅ formato delegado a `criterion-format` + guía de agrupación de reglas |
| `temper-tasks.agent.md` | ✅ `Implements:` + cobertura obligatoria; sin `Business Rules`/`Acceptance Criteria`/`Related Plan Elements` |
| `workflow/task-lifecycle/SKILL.md` | ✅ `stale`/`obsolete` + lectura defensiva de criterios + prohibición de `HISTORY.md` |
| `temper-analyst.agent.md` | ✅ routing de fases 4 y 5 + regla de detección |
| `setup-tasks/SKILL.md` | ✅ `Implements: none` (excepción, ver §03.8) |
| `feature-decomposition/SKILL.md` | ✅ `**History:**` en `FEATURE.md`, con la prohibición de escribirla en un Feature nuevo |
| `workflow/analyst/report-formats/SKILL.md` | ✅ Delta Analysis alineado (`ADDED`/`MODIFIED`/`REMOVED` + `Was:`/`Why:`) + frontera contra Fase 4 + startup de fases 4/5 |
| `workflow/friday/analyst-communication/SKILL.md` | ✅ detección del pedido de cambio, contratos de fase 4 y 5, gate atómico, recuperación del cambio aprobado sin aplicar |
| `workflow/friday/state-schema/SKILL.md` | ✅ fases 4/5 en el schema y la validación + `stale`/`obsolete` en `pending_tasks[]` + prerequisito de implementación |
| `workflow/friday/implementation-delegation/SKILL.md` | ✅ delegar una task `stale` como task normal; una `obsolete` nunca se delega |
| `temper-tester.agent.md` | ✅ carga `criterion-format`; cobertura medida contra los escenarios `Happy`/`Edge`/`Error` |
| `temper-friday.agent.md` | ✅ **no estaba en la superficie estimada** — sin el routing de entrada, FRIDAY nunca carga la skill de cambio |
| `temper-review.agent.md` | ✅ **tampoco estaba** — su matriz de trazabilidad tenía una tabla de `Edge cases` aparte, que en el formato nuevo no existe |
| `temper-backend.agent.md` · `temper-tasks.agent.md` (línea 80) · `backend/dotnet/testing/SKILL.md` · `temper-analyst.agent.md` (regla de fase 3) | ✅ referencias vestigiales a "acceptance criteria, edge cases y error cases" como cosas separadas — reemplazadas por criterios y escenarios |

#### Decisiones tomadas al implementar las tres de FRIDAY

1. **Una task `stale` se delega con el prompt de siempre**, sin decir qué cambió ni qué decía antes.
   Contarle el cambio le da dos versiones que reconciliar, y reconciliar es donde inventa una tercera.
   Explícitamente **no** se usa el Recovery Contract: "continuá, no regeneres lo hecho" es justo lo
   contrario de lo que corresponde — lo hecho es la parte que ya no sirve.
2. **Una task `stale` u `obsolete` vuelve a `pending_tasks[]`.** Dejarla en `completed_tasks[]` con
   estado nuevo es la falla exacta que el estado vino a evitar: nadie la vuelve a mirar.
3. **Una dependencia `obsolete` cuenta como satisfecha.** El comportamiento que protegía ya no se
   pide; bloquear a sus dependientes congelaría la feature esperando una decisión del usuario.
4. **`waiting_for: "change-application"` es la acción de resume de máxima prioridad**, por encima de
   cualquier paso pendiente y de toda delegación. Es la única recuperación de una sesión que se
   cortó entre la aprobación y la aplicación — el estado que §03.4bis describe como el peor posible.
5. **Ninguna implementación arranca con un cambio aprobado sin aplicar.** La task que está por
   delegarse puede ser una de las que el cambio vuelve `stale`.
6. **El Delta Analysis Report de PRD (fase 1.2) no es un delta.** Comparten vocabulario y son objetos
   distintos; quedó una tabla que los separa, porque confundirlos lleva a regenerar una story para
   modificar una regla — exactamente lo que MEJ-03 existe para impedir.

#### Decisiones tomadas durante la implementación (no estaban en el diseño)

1. **`Implements:` es sólo para tasks de user story.** `setup`/`bug`/`refactor` llevan `none` y conservan reglas inline. Sin esto, toda task de SETUP fallaba el readiness.
2. **`Related Plan Elements` se eliminó del template de task** — `Work Item ID:` + `Implements:` lo cubren con precisión.
3. **Una task `obsolete` nunca se implementa ni se toca el código.** El agente reporta y para; la eliminación es decisión del usuario.
4. **`spec-generator` no se achicó** (406 vs 403 líneas). La ganancia de delegar el formato no es tamaño, es una sola definición para cinco consumidores. Ver la nota en §03.7.
5. **Las skills no llevan sección `## Identity`** — eso es del `.agent.md`. Se usa `## Scope`.
   ✅ **Saldado:** `spec-generator`, `feature-decomposition` y `setup-tasks` ya están en `## Scope`.
   `ddd/documents` no tenía el problema — su `## Identity Strategy` es un concepto de dominio (cómo
   se identifican las entidades), no la identidad de la skill.

#### Lo que quedó decidido en el diseño, en una línea cada cosa

| Decisión | Resultado |
|---|---|
| Identidad del criterio | El criterio pasa a ser un bloque nombrado (`### Criterion: <slug>`) con enunciado + escenarios etiquetados `Happy`/`Edge`/`Error` |
| Las 4 secciones de `STORY.md` | Se colapsan en una jerarquía de dos niveles — el solapamiento desaparece sin perder el enunciado de la regla |
| Unicidad del ID de criterio | **Local a la story**, no global — excepción explícita y deliberada a MEJ-01 |
| Dónde vive el delta | `Changes/DELTA.md` al nivel del artefacto cuyos hijos cambian. Sin árbol paralelo, sin carpeta central permanente |
| Cuándo se aplica | Al aprobarse, **antes** de implementar — posible porque `STORY.md` nunca fue as-built (§03.2) |
| Quién aplica el delta | **`temper-analyst`, siempre, en el mismo turno de la aprobación.** Un comando externo está descartado, no relegado — §03.4bis y el refinamiento de §8.4 |
| Vida del delta | Muere al aplicarse. Ningún agente de implementación lo lee jamás |
| Qué sobrevive | El `Why:` en un `HISTORY.md` aparte, referenciado con prohibición in-band de leerlo |
| Trazabilidad | La task declara `Implements: <criterion-slug>` y deja de copiar los AC |
| Consecuencia sobre el código | Estados nuevos `stale` (re-implementar) y `obsolete` (decisión del usuario) |
| Dónde vive todo esto | **3 skills nuevas**, cargadas bajo demanda — §03.7. En los `.agent.md` sólo entra el routing. Un agente que no recibe pedidos de cambio no paga un token por saber qué es un delta |

> Ninguna de estas decisiones se movió al implementar. Lo único que se agregó son las cinco de la lista anterior.

### MEJ-04 — implementado, y encontró dos agujeros que el diseño no tenía

El cuerpo del ítem ya estaba: `spec-delta-apply` (Fases A-H, autoverificación con 8 checks, manejo
de fallo) lo cubría entero como efecto colateral de MEJ-03. De sus dos decisiones abiertas, la de
*qué autoverifica el agente* estaba cerrada — la Fase G hace las tres que el ítem pedía como mínimo,
y cinco más. La otra sí estaba abierta, y al abrirla apareció un segundo problema más grave.

**1. Dos cambios en vuelo sobre el mismo criterio se pisaban en silencio.**

La Fase B atrapa tres de los cuatro casos de deriva (slug que desapareció, slug que ya existe,
`REMOVED` ya aplicado). El cuarto —**dos cambios que `MODIFIED` el mismo criterio**— pasa: el slug
existe, todos los checks dan OK, y el bloque se reemplaza entero descartando el cambio anterior.
Es consecuencia directa de que `MODIFIED` lleve el criterio completo, que es justamente lo que hace
el merge determinista.

**Decisión: se previene, no se detecta.** Un artefacto puede ser target de **un solo cambio pendiente
a la vez** (`spec-delta` Fase B). Se descartó guardar el bloque viejo como baseline para un merge a
tres vías: sería maquinaria para un caso —edición a mano fuera del pipeline— que el propio ítem ya
declaró fuera de v1. El costo es nulo: el gate es atómico, así que un cambio pendiente vive minutos.

**2. Una task `stale` no sabía qué sacar del código, y una `obsolete` perdía todo rastro.**

Este no estaba en el análisis. El flujo dejaba la task `stale` y la re-delegaba con el prompt de
siempre; el agente leía los criterios vigentes y reimplementaba. Pero **el código no lleva
procedencia de criterio**: nada le dice al agente que el chequeo global que ve en pantalla existe por
el criterio que está reemplazando. Escribe la validación nueva y deja la vieja al lado — un sistema
que rechaza duplicados global *y* por categoría no cumple ninguno de los dos criterios.

Peor en `obsolete`: `REMOVED` lleva sólo header y `Why:`, `HISTORY.md` guarda sólo el `Why:`, y la
Fase C borra el bloque del `STORY.md`. El enunciado del criterio **se destruía por completo**. La
task quedaba sin `Implements:`, y cuando el usuario dijera "sí, sacá ese código", nadie podía saber
qué código. Apoyarse en git contradice el razonamiento que justificó `HISTORY.md` en primer lugar
(*nada garantiza un commit entre proponer y aplicar*).

**Decisión: al marcar la task, `spec-delta-apply` escribe en el archivo qué cambió.**

```markdown
**Status:** stale
**Stale since:** 2026-08-14 · product-discounts
> `product-name-must-be-unique` antes requería: único en todo el sistema.
> Los criterios vigentes son la verdad. Esto está sólo para que encuentres y elimines
> lo que dejó de aplicar.
```

- El enunciado viejo se copia del `STORY.md` **antes** de que la Fase C lo pise — es el único momento
  en que existe. El formato del delta no cambia.
- **Es una instrucción de borrado, no una especificación**, y la advertencia viaja in-band: un agente
  que lee dos versiones de una regla intenta satisfacer las dos.
- `HISTORY.md` sigue siendo sólo rationale y sigue prohibido en el camino de implementación.
- El bloque de `stale` se borra al llegar a `pending-review`. El de `obsolete` **nunca** — es el único
  registro que le queda al usuario para decidir.
- Una task `stale`/`obsolete` **sin** el bloque es un cambio aplicado a medias: el agente para y reporta.

**Corrige la decisión 1 de la ola anterior en la parte angosta donde estaba mal.** Seguía valiendo
que a una task `stale` no se le da la versión vieja *como spec alternativa a reconciliar*; faltaba
que se le diera *como qué buscar y borrar*. Son cosas distintas y estaban tratadas igual.

**Superficie:** `spec-delta`, `spec-delta-apply`, `task-lifecycle`, `friday/implementation-delegation`,
`temper-tasks.agent.md`.

### MEJ-02 — se partió en tres; el 2 está hecho

Al abrirlo, el ítem se separó en tres cosas de valor muy distinto:

| | Qué era | Estado |
|---|---|---|
| **1** | La propuesta previa (`proposal.md` con el *por qué* a nivel de cambio) | ❌ **Cerrado por innecesario** — ver abajo |
| **2** | El change como work item con tasks propias | ✅ **Hecho** — resultó ser el trabajo de transición |
| **3** | `Bugs/` y `Refactors/` de primera clase | ✅ **Hecho** — ver la sección propia abajo |

**1 — Por qué no va la propuesta previa.** El *por qué* ya existe repartido: una oración en
`INDEX.md § Pending changes`, un `Why:` por criterio, y un gate que muestra qué cambia y qué cuesta.
El *cómo técnico* —el `design.md` de OpenSpec— ya tiene dueño: `temper-architect`. Un archivo nuevo
sólo agregaría un lugar para el porqué global, que hoy es una oración. Eso es ceremonia, que es
exactamente lo que los principios del proyecto rechazan.

**2 — El agujero real: los criterios describen el estado final, nunca la transición.**

No estaba nombrado en el análisis original. Un cambio de criterio produce hoy tasks `stale`, tasks
nuevas por `ADDED` y tasks `obsolete`. Todas derivan de criterios. Pero un proyecto andando contiene
cosas creadas bajo la regla vieja, y **ningún criterio las describe** — por construcción, porque
describen cómo debe quedar el sistema, no cómo se llega.

El caso mínimo: la regla pasa de "nombre único por categoría" a "único en todo el sistema". El delta
se aplica, la task se marca `stale`, el agente reimplementa y saca el chequeo viejo, el tester cubre
todos los escenarios, el review da PASS. **Y en la base siguen los dos productos llamados "Widget".**
El sistema quedó en un estado que su propia especificación declara imposible, con todo el pipeline
en verde — porque todos los agentes verifican *"¿el código implementa los criterios?"* y nadie
verifica *"¿lo que ya existe los cumple?"*.

Vale igual para `ADDED` (se agrega "todo producto debe tener categoría" y los mil que ya están no
tienen ninguna). **No vale para `REMOVED`**: ahí no queda criterio que satisfacer y el caso ya tiene
mecanismo — la task `obsolete` con su enunciado, que va al usuario como decisión.

**Decisión 1 — la pregunta es funcional y va en el gate.** *"¿Qué hacemos con los dos Widget?"* no es
una pregunta técnica: renombrar, fusionar, bloquear o aceptarlos como excepción histórica son
decisiones de negocio. Va en Fase 4 (`spec-delta` Fase F), no en Fase 5, por dos razones: el analyst
ya tiene el mecanismo de parar y preguntar, y **el gate tiene que mostrar el costo real**. Aprobar
sin ver que además hay que resolver 40 duplicados a mano es aprobar otra cosa.

**Decisión 2 — no se crea un criterio; la task declara el que ya existe.**

Fue una corrección del usuario sobre la propuesta inicial, y llevada al final da algo mejor que lo
que se había planteado. El requisito **no cambió**: `product-name-must-be-unique` sigue diciendo lo
mismo. Lo que tiene es **dos superficies** — lo que entra de ahora en más (la validación) y lo que ya
está (la reconciliación). Son el mismo requisito, así que:

```markdown
# reconcile-duplicate-product-names
**Implements:** product-name-must-be-unique
```

Eso resuelve el problema que motivó la corrección: si mañana ese criterio vuelve a cambiar, **esta
task se marca `stale` como cualquier otra**, porque declara el mismo slug. Una task con
`Implements: none` habría quedado fuera del sistema de cambios para siempre.

Un criterio nuevo, en cambio, habría costado caro: es una afirmación permanente, se queda en el
`STORY.md` para siempre, `temper-tester` le escribe un test y `temper-review` la cuenta en cobertura
eternamente — todo para describir un trabajo que se hizo una vez. La especificación se llenaría de
arqueología.

**Decisión 3 — vive en `INDEX.md`, no en el reporte.** El `DELTA.md` muere al aplicarse, así que la
reconciliación se copia a `Plan/INDEX.md § Pending reconciliation` **antes** de borrar los
`Changes/`, y `temper-tasks` la consume y la limpia. No alcanza con el reporte de completitud: si la
sesión termina antes, el reporte no está y `INDEX.md` sí. Mismo argumento que llevó `§ Pending
changes` ahí.

> **Por qué esto necesita hogar durable y los criterios `ADDED` no:** un criterio sin task es
> re-derivable —`temper-tasks` lee la story y lo ve—. "Ya hay dos productos con el mismo nombre" no
> está en ninguna especificación y no se re-deriva de nada. Si se pierde, se perdió.

**Consecuencia sobre una regla vieja:** `temper-tasks` exigía que cada criterio estuviera en
**exactamente una** task, y contaba dos como error. Pasó a **al menos una**: dos tasks sobre el mismo
criterio son correctas cuando cubren superficies distintas. Lo que sigue prohibido es un criterio sin
task, y dos tasks construyendo la *misma* superficie.

**Decisión 4 — una task lleva varios criterios, y el bloque dice cuáles se movieron.**

Corrección del usuario sobre dos errores, uno mío y uno del diseño original.

*El mío:* al reescribir la regla de cobertura agregué una frase que no estaba —*"one task per
criterion is the norm"*— que contradecía los propios ejemplos del archivo
(`Implements: product-name-is-required, product-name-must-be-unique, product-price-must-be-positive`)
y habría producido una task por criterio. Diez criterios sobre registrar un producto son **una task
de entidad y una de caso de uso**, no diez tasks que tocan los mismos archivos y no se pueden
secuenciar. Revertido, y ahora dice explícitamente por qué está mal en las dos direcciones: ni una
task por criterio, ni un criterio partido en dos tasks.

*El del diseño:* si una task lleva varios criterios, `stale` a secas significa *"algo acá se movió,
averiguá qué"* — y el agente rehace la task entera o adivina. El bloque pasó a **itemizar por
criterio con la acción**:

```markdown
**Stale since:** 2026-08-14 · product-discounts
> **Modified** `product-name-must-be-unique` — antes requería: único en todo el sistema.
>   Reimplementá esta parte contra el criterio como está ahora en la story.
> **Removed** `single-discount-per-order` — implementaba: una orden llevaba como máximo un descuento.
>   Este comportamiento ya no se pide. Sacalo.
> Todo otro criterio de `Implements:` está sin cambios — no toques lo que los implementa.
```

Esa última línea es lo que convierte el bloque en un **alcance**: esto se rehace, el resto es trabajo
terminado y revisado que se deja quieto.

**Y destapó una contradicción que estaba escrita:** la tabla decía *`REMOVED` + `done` → `obsolete`*,
y dos líneas después *"una task cuyo `Implements:` queda vacío es `obsolete`"*. Para una task con tres
criterios donde se elimina uno, las dos reglas dan resultados opuestos. Quedó resuelto:
**se resuelve la task una sola vez, mirando todos sus criterios juntos** — `obsolete` sólo si **todos**
fueron eliminados; si alguno sobrevive es `stale`. Marcar `obsolete` una task que todavía se necesita
para otros dos criterios habría parqueado trabajo requerido detrás de una decisión del usuario que no
hacía falta.

**Superficie:** `spec-delta`, `spec-delta-apply`, `temper-tasks.agent.md`, `task-lifecycle`,
`friday/analyst-communication`.

### MEJ-02 punto 3 — `Bugs/` y `Refactors/` de primera clase: implementado

> Diseñado y ejecutado el 2026-07-31. Ninguna decisión se movió al implementar; la superficie sí
> creció en dos archivos (ver "Lo que apareció al implementar", al final de la sección).

#### Este documento subestimaba lo que ya existe y lo que faltaba

Decía *"plomería sobre algo que ya existe, no diseño"*. La plomería está casi entera:

| Pieza | Estado |
|---|---|
| `friday-state.json` | `current_work_item_type: bug \| refactor` ✅ |
| `temper-tasks` | layout de carpetas + `Work Item Type` / `Work Item ID` aceptan bug y refactor ✅ |
| `temper-backend` | resuelve `bug` → `Plan/Bugs/<id>/BUG.md` (líneas 199-200) ✅ |
| `spec-generator` | secciones placeholder en `INDEX.md` ("No bugs planned yet") ✅ |
| Slugs de MEJ-01 | ya aplican a bugs y refactors ✅ |

Pero faltaba diseño, no sólo plomería, por tres cosas:

1. **No hay formato.** No existe plantilla de `BUG.md` ni de `REFACTOR.md` en ninguna skill.
   `temper-backend` abre esos archivos y nadie definió qué contienen. Es peor que la ausencia del
   productor: aunque hoy un agente los creara, cada uno inventaría un formato distinto.
2. **Ya hay un camino competidor en producción.** `friday/analyst-communication:167` rutea *todo* bug
   a `direct-bugfix` — sin artefacto, sin task, sin lifecycle (`task-lifecycle:24` lo saltea
   explícitamente). Volver `Bugs/` de primera clase sin frontera escrita deja dos caminos para lo
   mismo, y el agente elige el que tenga más cerca.
3. **Bug y refactor no son simétricos, y el contrato los trataba igual.** `temper-tasks:371` los manda
   juntos a `Implements: none` con reglas inline. Pero el propio routing define un bug como *"el
   código no hace lo que la especificación ya dice"*: si eso es cierto, **el bug tiene criterio**, el
   que ya existe. Con `Implements: none` la task del bugfix queda fuera del sistema de cambios para
   siempre — si mañana ese criterio se mueve, nunca se marca `stale`. Es la misma falla que corrigió
   la Decisión 2 del punto 2.

> **Un bug funcional es la tercera superficie del mismo criterio:** validación (lo que entra),
> reconciliación (lo que ya está), corrección (lo que quedó mal implementado).

#### Las decisiones

| # | Decisión | Fundamento |
|---|---|---|
| **1** | **Quién decide si hay artefacto: el usuario, siempre.** FRIDAY propone las dos formas —work item rastreado o direct action— y pregunta. No hay default en ninguna dirección | No hace falta regla nueva: FRIDAY ya propone plan y consulta (`temper-friday:162`), y `temper-backend:164` sólo entra en direct-action si el prompt lo dice explícitamente. Lo único que se agrega es que la propuesta **nombre las dos opciones** en vez de elegir una en silencio |
| **2** | **Quién atribuye el bug a un criterio: `temper-tasks`**, no el analyst | Un bug **no es un cambio de especificación**: la spec está bien, el código está mal. Ningún criterio se mueve, no hay delta ni gate. `temper-tasks` es el único agente cuyo contrato abarca todo el árbol `Plan/` (mismo argumento que le dio el renombrado en MEJ-01), y es el productor natural del artefacto y sus tasks |
| **3** | **El triage corre después de que el usuario eligió work item** | No se gasta un turno de triage cuando el trabajo iba a ser directo |
| **4** | **Un bug no funcional puede ser work item con `Implements: none`** — excepción nombrada y angosta | El problema del huérfano (una task con `none` queda fuera del sistema de cambios) existe cuando **hay** un criterio que debería haber declarado. Si genuinamente ninguno gobierna el comportamiento, `none` es la verdad. Fuera de esta excepción, `Implements: none` en un bug queda prohibido |
| **5** | **Un refactor es sólo calidad y performance de código; nada funcional.** Lleva `Implements: none` | Decisión del usuario. Colapsa con el caso 4: el refactor y el bug no funcional son **la misma forma** — los dos `none`, los dos verificados igual (el objetivo técnico se cumple y la suite existente sigue en verde). Los distingue sólo la dirección: el bug es *"esto está mal, arreglalo"*, el refactor *"esto anda, mejoralo"* |
| **6** | **Quién propone un refactor: el usuario.** `temper-review` como emisor automático queda **fuera de alcance** | Sumar un productor que nadie pidió |
| **7** | **La task original que quedó `done` con código que no cumplía no recibe estado nuevo** | `stale` significa "el criterio se movió", y acá no se movió. El mecanismo es el bug work item mismo; un tercer estado sería vocabulario para algo que ya tiene dueño |

#### El flujo

```text
usuario reporta un bug / pide un refactor
   ↓
FRIDAY propone las dos formas y pregunta        ← ya es su comportamiento
   ↓
direct action  →  contrato de bugfix que ya existe: sin artefacto, sin task
work item      →  delega a temper-tasks  →  triage
```

El triage decide **sólo la forma del artefacto**:

| Triage | Resultado |
|---|---|
| Funcional, atribuible a un criterio | `BUG.md` con `Implements: <criterio>` |
| No funcional (calidad, performance, crash) | `BUG.md` / `REFACTOR.md` con `Implements: none` |
| Funcional pero **ningún** criterio lo cubre | **No es un bug.** Es comportamiento nunca especificado: `temper-tasks` reporta y para, va a Fase 3 o 4 del analyst |

La tercera fila es lo que hace que la frontera por criterio pague. Hoy ese caso entra como bugfix, se
implementa comportamiento que nadie especificó, y queda código sin criterio que lo respalde —
invisible para siempre en cobertura y en el sistema de cambios.

#### Descartado en el camino, para no volver a derivarlo

- **"Work item por default, con escape explícito del usuario."** Innecesario: si el usuario decide
  siempre, no hace falta ningún default ni válvula de escape. Achica el diseño.
- **Frontera por costo** (un agente y una sesión → directo; varias categorías o dependencias → work
  item). Es una estimación, y estimar es donde el agente decide mal.
- **`Implements:` del refactor como "alcance de regresión"** (la lista de criterios que deben seguir
  valiendo). Muerto por la decisión 5: si el refactor no es funcional, no tiene relación con los
  criterios ni como objetivo ni como lista a preservar.
- **Una frontera propia para el refactor.** No existe: es la misma maquinaria del bug no funcional.

#### Superficie — 8 archivos, contra 6 estimados

| Archivo | Estado |
|---|---|
| 🆕 `workflow/bug-refactor-items/SKILL.md` | ✅ creada — formato de `BUG.md` y `REFACTOR.md`, triage, frontera, `INDEX.md`, cierre |
| `temper-tasks.agent.md` | ✅ prohibición levantada · **Fase 5c** nueva (triage + creación) · `Implements:` por tipo · check 7 de autoverificación · skill condicional · 2 reglas absolutas |
| `friday/implementation-delegation` | ✅ sección nueva: la elección la hace el usuario, con el texto de la pregunta. El contrato de bugfix directo quedó **intacto**, como decía el diseño |
| `friday/analyst-communication` | ✅ la fila del bug ya no rutea a bugfix; se le sumó la fila del refactor |
| `spec-generator` | ✅ el placeholder de `INDEX.md` se achicó a una línea y la nota dice que no es del analyst |
| `task-lifecycle` | ✅ `Implements: none` por tipo + el salto vía `Story:` en readiness |
| `temper-backend.agent.md` | ✅ **no estaba estimado** — ver abajo |
| `temper-tester.agent.md` | ✅ **no estaba estimado** — ver abajo |

#### Lo que apareció al implementar

**1. Dos agentes afirmaban que todo bug lleva `Implements: none`.** `temper-backend:215` y
`temper-tester:215` decían *"For a task with `Implements: none` (setup, bug, refactor)"*. La frase no
es falsa —está condicionada al `none`— pero la enumeración enseña lo contrario de lo que ahora vale:
un agente que lee "bug → none" saltea la resolución de un criterio que **sí** está declarado, y el
tester mide cobertura contra el archivo de task en vez de contra los escenarios del criterio. Es la
misma clase de referencia vestigial que apareció en MEJ-03, y se corrigió igual.

**2. El criterio tiene que estar en las tasks, no sólo en el `BUG.md`.** No estaba dicho en el diseño
y lo habría vaciado: `spec-delta-apply` marca `stale`/`obsolete` **tasks**, no work items. Un criterio
anotado sólo en el `BUG.md` nunca llega al lifecycle, que es exactamente lo que la decisión 3 existe
para lograr. Las tasks del bug repiten el `Implements:` del work item.

**3. El criterio de un bug se resuelve un salto más afuera.** La task de un bug tiene
`Work Item ID: <bug-slug>`, pero el criterio vive en un `STORY.md`. De ahí el campo `**Story:**` del
`BUG.md`: el agente ya lee el `BUG.md` como parent work item source, así que el salto no cuesta una
lectura extra. Un `BUG.md` con criterio y sin `Story:` está malformado y el agente para.

**4. El status del work item lo mantiene el orquestador.** El agente de implementación toca sólo la
fila de su propia task — regla que `task-lifecycle` ya tenía. Sin decidirlo, quedaba ambiguo quién
mueve el `BUG.md` a `in-progress`.

**5. `feature-decomposition` ya escribía el placeholder correcto** y no hubo que tocarlo.

### MEJ-06 — implementado, y el diagnóstico del ítem era falso en las dos mitades

> Ejecutado el 2026-08-01. El planteo original de §6 MEJ-06 quedó **descartado**, incluida su
> recomendación. Lo que sigue es lo que se hizo y por qué.

#### El ítem decía *"`bash: deny` en FRIDAY; nadie compila ni ejecuta tests dentro del flujo"*

Las dos mitades estaban mal, y el estado real es peor que el descripto:

| Hallazgo | Evidencia |
|---|---|
| **Casi todos pueden ejecutar.** `bash: allow` en backend, frontend, tester, devops, tasks, plan, docs y discovery. Los únicos sin permiso son FRIDAY (`deny` explícito) y `temper-review`, que **no tiene la clave `bash`** | los `.agent.md` |
| **Uno solo lo usaba.** El tester corre `dotnet test` sobre lo que escribe. Era el único punto con señal objetiva | `temper-tester.agent.md:362` |
| **El que escribe el código nunca compilaba.** La "Phase 5 — Self-validate" de backend es una checklist **por lectura** contra las reglas de las skills. Emitía `🔍 Validation complete — code ready` sin invocar nada, teniendo `bash: allow` | `temper-backend.agent.md:449` |
| **Las dos compuertas que existían estaban asignadas a agentes que no pueden ejecutarlas** | ver abajo |

**Compuerta 1:** `temper-review` Fases 2 y 3 decían *"**Ask the user to run** `dotnet build`"*. El
agente no tiene bash: la compuerta era pedirle al humano que corriera y pegara la salida.

**Compuerta 2:** `temper-plan` escribía `**Verification:** dotnet build` en cada `BUILD.md`, dirigido
al orquestador — **que tiene `bash: deny`**. Cada una de esas líneas estaba dirigida a nadie.

> La forma real de GAP-C no era *"nadie puede ejecutar"*. Era: **la capacidad vive en agentes sin
> obligación, y la obligación vive en agentes sin capacidad.**

#### Por qué se descartó el path B, que era la recomendación del ítem

El path B era un `temper-ai verify` en el CLI, para preservar la invariante "FRIDAY no ejecuta". Dos
problemas: esa invariante no era la que estaba rota, y **el path B es exactamente la forma que MEJ-01
ya había descartado por principio** — un comando que alguien tiene que acordarse de correr, igual que
el `temper-ai validate`. §8.4 lo dice como criterio general: eliminar por diseño > obligación en el
contrato del agente > comando externo, último recurso.

La solución es el escalón 2, y no costó un permiso nuevo: backend y frontend ya tenían `bash: allow`.

#### Las decisiones

| # | Decisión | Fundamento |
|---|---|---|
| **1** | **Verifica el agente que hace el trabajo.** Una task no llega a `pending-review` con el build roto | Decisión del usuario. El precedente ya andaba: es lo que hace el tester, y era el único lugar con señal real. El agente ya está ahí, con el contexto cargado y el error fresco — descubrirlo en review es descubrirlo cuatro sesiones tarde |
| **2** | **Se buildea la solución entera, no el proyecto de la task** | Suena más caro y sale más barato: si cada task compila todo, una rotura de integración entre grupos la atrapa la task siguiente. La señal cruzada sale gratis y nadie tiene que verificar "entre grupos" |
| **3** | **Distinguir "lo rompí yo" de "ya estaba roto"** — si ningún error apunta a un archivo que el agente creó o modificó, reporta y para | No estaba en el análisis. Sin esto, el primer agente que agarre una task en un proyecto con el build en rojo intenta arreglar código que nadie le pidió tocar: edita fuera de toda task, fuera de review, y tapa el defecto real detrás de un cambio que nadie pidió |
| **4** | **Tres salidas, ninguna es seguir**: arreglarlo, reportar preexistente, o reportar que no puede. La task queda `in-progress` | Una task `in-progress` con un reporte honesto es recuperable. Una en `pending-review` que no compila no: el orquestador se la ofrece al usuario como trabajo terminado |
| **5** | **La regla vive en `workflow/task-lifecycle`**, una sola vez | La cargan los cuatro agentes de implementación. En los `.agent.md` entra sólo el comando concreto de su stack |
| **6** | **Se van las líneas de verificación de `temper-plan`** | Estaban dirigidas a un agente con `bash: deny`. Dejarlas además de la obligación nueva sería documentar que alguien más también debería hacerlo |

**Alcance: compilación, no tests.** Los tests siguen siendo del tester, que ya los corre. Un backend
que además corriera la suite se estaría llevando puesto un contrato ajeno.

#### Superficie — 5 archivos

| Archivo | Estado |
|---|---|
| `workflow/task-lifecycle` | ✅ sección **"The build gate"** con las tres salidas + paso 1 del completion procedure + 3 reglas absolutas |
| `temper-backend.agent.md` | ✅ Fase 5 pasa a **5.1 build / 5.2 validar por lectura** + 2 reglas absolutas |
| `temper-frontend.agent.md` | ✅ sección **Build Verification** con el comando por stack (Blazor → `dotnet build`, Angular → el script del proyecto) + el reporte deja de admitir "not performed" |
| `temper-plan.agent.md` | ✅ 7 referencias de verificación dirigidas al orquestador, reescritas o eliminadas; la regla absoluta ahora **prohíbe** escribirlas |
| `temper-tester.agent.md` | ⬜ **sin cambios** — ya corría los tests y ya reportaba y paraba ante código de implementación que no compila |

#### Lo que quedó deliberadamente afuera

**`temper-review`.** Sus Fases 2 y 3 siguen pidiéndole el build al usuario. Se dejó así **a pedido
del usuario**, porque su permanencia en el flujo está en duda y no tiene sentido diseñarle mecanismo
a un agente que quizá se va. Si se queda, hay que resolverlo: hoy su veredicto descansa sobre un
build que no corrió.

**Un verificador del sistema entero.** Se evaluó (`temper-verify`, path C) y se descartó por ahora:
la decisión 2 hace que el build de cada task cubra la integración, una task tarde.

#### Vestigial corregido de paso

El bloque de validación de backend afirmaba `✅ All business rules from task and spec implemented` y
`✅ All acceptance criteria from spec satisfied` — vocabulario anterior a MEJ-03, donde reglas y
criterios eran cosas separadas. Pasó a criterios y escenarios, más `✅ Solution builds`.

### MEJ-07 — descartado entero; de la charla salió otro ítem, mejor

> Charlado el 2026-08-01. **Diseño cerrado, sin implementar.** El planteo de §6 MEJ-07 queda
> **descartado**, incluida su recomendación. Lo que lo reemplaza es **MEJ-10**, abajo.

#### El diagnóstico del ítem falló en las tres afirmaciones

| Afirmación del ítem | Estado real |
|---|---|
| *"El primer paso obligatorio es `temper-analyst` en elicitación formal"* | Falso desde `dac1b34`: existe `temper-discovery` y el request type `Brownfield entry` (`temper-friday:97`). Pero **agrava** el problema en vez de aliviarlo — discovery tiene gate de scope propio, artefactos obligatorios, evidencia `file:line` por regla y self-audit de cobertura. Hay dos puertas de entrada y las dos son ceremoniales |
| *"No hay forma de pensar en voz alta"* | A medias. FRIDAY tiene el request type `Question` y la routing table ya trae `explore` y `general` para trabajo sin estado. Lo que falta es leer el proyecto y razonar sin comprometerse: `temper-friday:105` (`Reading-plus-doing is never Simple`) manda eso a Medium/Complex, o sea a plan + aprobación |
| *"Alineado con el agente `explore` que la routing table ya menciona (`:130`)"* | Está en la 132, y sobre todo **ese `explore` no es un agente de TemperAI**: es el built-in de Claude Code, un search agent read-only. Igual que `general`, es una salida del sistema, no una pieza suya. La alineación era nominal |

#### Por qué no va ningún modo `explore`

Decisión del usuario, y el sistema ya la respalda: **el analyst es el lugar donde se charla de
producto.** Detecta gaps, los resuelve con el usuario, y sólo después produce el PRD. Para explorar
el codebase están los agentes que codean, que son los expertos en el código. Un modo nuevo sería una
cuarta puerta de entrada para algo que ya tiene dos dueños.

### MEJ-10 — la charla de elicitación no tiene artefacto propio

> **Reemplaza a MEJ-07.** Diseñado e implementado el 2026-08-01. Ninguna decisión se movió al
> implementar; la superficie creció en un archivo y aparecieron cinco choques con contratos vigentes.

#### El problema

La conversación de elicitación —qué se preguntó, qué contestó el usuario, qué se decidió y qué se
descartó— no tiene hogar durable. Lo que sobrevive es el PRD, que es el destilado, no la charla.

**Lo que sí persiste hoy, y sorprende:** `friday-state.json` guarda `gap_queue[]`,
`current_gap_index` y `collected_gap_answers{}` — este último con *"user answer captured exactly as
provided"*—, y el schema lo **exige** para la Fase 1 (`friday/state-schema:305`). Si la sesión muere
a mitad de ronda, las preguntas y las respuestas textuales se recuperan. Ese caso ya está resuelto.

**Los cinco agujeros que quedan:**

1. **Muere con la fase.** Ninguna regla preserva `collected_gap_answers` al cerrarse el ciclo, y la
   política general (*"persist only the minimum structured resume state needed to resume safely"*)
   empuja a descartarlo: un ciclo terminado no necesita resume.
2. **Es un cursor de orquestación, no conocimiento de producto.** El contrato prohíbe explícitamente
   persistir transcripts, prompts y reportes completos. Está diseñado para *no* ser un registro.
3. **El analyst no lo escribe ni lo lee.** Recibe las respuestas por prompt de FRIDAY. Su propio
   razonamiento —por qué ese gap era BLOCKING, con qué criterio se resolvió una contradicción, qué se
   descartó— no queda en ninguna parte.
4. **Vive en el archivo más frágil del sistema** — el mismo que DEU-04 marca como el punto de fallo
   más probable.
5. **No cubre la segunda mitad del pedido.** Para *mantener los archivos actualizados* el state no
   sirve: es efímero por diseño, es estado de una sesión, no memoria del proyecto.

> **El precedente ya existe y está a medias.** `temper-discovery` escribe `open-questions.md`
> mientras trabaja, y `temper-discovery:155` dice que ese archivo *"becomes the analyst's gap
> report"*. O sea: el sistema ya tiene un camino donde las preguntas del analyst nacen en un archivo.
> MEJ-10 no inventa un mecanismo, generaliza uno que hoy cubre sólo la entrada brownfield.

#### Las decisiones

| # | Decisión | Fundamento |
|---|---|---|
| **1** | **El archivo sobrevive al PRD y se actualiza.** No es un scratchpad de recuperación | Decisión del usuario. Cubre las dos mitades del pedido: arrancar de cero y mantener actualizado. Un archivo que muere en la Fase 1.7 sólo resuelve "se cortó la sesión", que es justo la parte que ya funciona |
| **2** | **El contenido funcional lo escribe `temper-analyst`**, en el archivo, no en un reporte a pantalla | Es su contenido. El precedente de `open-questions.md` ya lo sienta |
| **3** | **FRIDAY deja de guardar las respuestas del usuario en su state** | Decisión del usuario. Hoy existen tres obligaciones escritas contra el mismo riesgo —*"pass answers back exactly as provided"*, *"do not summarize, normalize, or relabel answer text"*, *"never summarize away user answers"*—: son mitigaciones de que un LLM esté en el medio. Si la respuesta va del usuario al archivo, el riesgo **deja de existir**. Es §8.4 aplicado: eliminar por diseño > obligación en el contrato |
| **4** | **FRIDAY lee las preguntas del archivo y transcribe las respuestas crudas ahí mismo** | Cierra la ventana en la que las respuestas viven sólo en contexto — que es exactamente lo que el ítem viene a evitar. **No es capacidad nueva:** es el mismo acto que hoy hace en `collected_gap_answers`, con otro destino. El analyst después lee y elabora |
| **5** | **Tandas de hasta 5 preguntas.** Ni de a una, ni todas juntas | Decisión del usuario. Cambia el contrato vigente: `friday/analyst-communication:101` dice hoy *"Ask exactly one actionable gap question at a time"*. Con 100 gaps, de a una son 100 escrituras; todas juntas es impracticable para el usuario |
| **6** | **La unidad de escritura es la tanda, no la llamada a la herramienta** | La herramienta de preguntas de Claude Code admite 4 por llamada; otros CLIs difieren. Sin esto el tope de 5 quedaría atado al CLI. Si la herramienta admite menos, se hacen las llamadas necesarias para completar la tanda **antes** de escribir |
| **7** | **Un archivo por fase, no uno global ni uno por ronda** | Uno por ronda se acumula y nadie sabe cuál es el vigente; uno global mezcla preguntas de PRD con preguntas de una story puntual, que tienen vida y alcance distintos |
| **8** | **Fase 1 → uno por proyecto, en `Docs/Functional-Analysis/`. Fase 3 → uno por story**, junto al `STORY.md` | Decisión del usuario. Una ambigüedad de spec siempre es sobre una story concreta, y así funciona todo el resto del sistema (criterios, tasks, deltas). Al re-especificar esa story su archivo ya está ahí |
| **9** | **Alcanza a las Fases 1 y 3** | Fase 3 tiene la misma maquinaria (`AMB-XXX`, `ambiguity_queue`, `collected_ambiguity_answers`). Tocar sólo la 1 deja dos mecanismos para lo mismo y limpia el state a medias |

**Nombres, por la convención de cada árbol** (`Docs/` en minúsculas con guiones, `Plan/` en
mayúsculas): `Docs/Functional-Analysis/elicitation.md` y `AMBIGUITIES.md` junto al `STORY.md`. Son
nombres distintos porque son objetos distintos — el sistema ya separa gaps (`GAP-XXX`) de
ambigüedades (`AMB-XXX`).

#### El flujo

```text
analyst detecta gaps
   ↓
los escribe en el archivo (categorías A-E) y le dice a FRIDAY cuál escribió
   ↓
FRIDAY lee el archivo  →  pregunta una tanda de hasta 5
   ↓
el usuario contesta la tanda  →  FRIDAY transcribe las 5 crudas en el archivo
   ↓
¿quedan preguntas sin contestar?  →  sí: siguiente tanda
   ↓ no
FRIDAY avisa al analyst  →  el analyst lee las respuestas del archivo y elabora
```

Ninguna respuesta del usuario vive nunca sólo en el contexto de FRIDAY, ni pasa por su state.

#### Efecto colateral sobre DEU-04

Salen del state seis campos, dos de ellos de tamaño no acotado: `gap_queue`,
`collected_gap_answers`, `current_gap_index` y los tres equivalentes de ambigüedad. **DEU-04 se
achica sin que nadie lo trabaje como ítem.**

#### Descartado en el camino, para no volver a derivarlo

- **Un gate en 1.6 → 1.7** ("¿escribo el PRD?"). Se evaluó porque la Fase 1 escribe el PRD sin
  preguntar —la 1.6 valida *internamente* y cae en la 1.7—, y porque la Fase 2 sí propone antes de
  escribir (`temper-analyst:160`). El usuario lo redirigió: el problema no es *si* se escribe, es que
  la charla que lo produjo no queda en ningún lado. Nota: **las fases 1 y 3 escriben y después piden
  aprobación; la 2 es la única que propone antes.** Queda registrado, no es un ítem.
- **Un turno de analyst por respuesta** (en vez de que FRIDAY transcriba). Contrato más limpio, pero
  un turno de subagente por pregunta.
- **Aceptar la ventana** y mandar el batch al final, como hoy. Deja vivo el caso que motivó el ítem.
- **Alinear `temper-discovery` al mecanismo nuevo.** Ya tiene su `open-questions.md` y nadie lo pidió.

#### Superficie — 9 archivos, contra 8 estimados

| Archivo | Estado |
|---|---|
| 🆕 `workflow/analyst/elicitation-log/SKILL.md` | ✅ creada — formato de los dos archivos, los 4 estados de ítem, el ciclo de tandas y la tabla de resume. Va a skill por la razón de MEJ-03: **dos consumidores en dos agentes distintos** |
| `temper-analyst.agent.md` | ✅ Fases 1.3/1.4 reescritas contra el log + 4 reglas absolutas nuevas + la regla de carga en Fases 1 y 3 |
| `workflow/analyst/report-formats` | ✅ Gap Report, Resolution Status, Ambiguity Stop y Ambiguity Resolution + los dos startup reports |
| `workflow/analyst/functional-analysis` | ✅ la frontera entre escribir todo junto y preguntar en tandas |
| `spec-generator/SKILL.md` | ✅ Fase 1 paso 6 + 3 reglas absolutas |
| `workflow/friday/analyst-communication` | ✅ contratos de Fase 1 y 3, prompt contract, resume map, batch rules, cycle state, parse fallback |
| `workflow/friday/state-schema` | ✅ bajan los 6 campos, entra `elicitation_log`, se reescriben las validaciones de Fase 1 y 3 |
| `temper-friday.agent.md` | ✅ segunda excepción a la prohibición absoluta de escribir + la skill en su política de carga |
| `workflow/friday/prompt-excellence` | ✅ **no estaba estimado** — ver abajo |

#### Lo que apareció al implementar

**1. `temper-analyst` tenía prohibido crear el archivo.** Su regla absoluta decía *"NEVER generate
files other than `Docs/Functional-Analysis/PRD.md`"*. El log entero era ilegal para el agente que
debía escribirlo. No estaba en el diseño porque el diseño razonaba sobre FRIDAY escribiendo en `Docs/`
—que sí estaba previsto— y nadie miró la prohibición simétrica del otro lado.

**2. La regla que prohíbe nombrar archivos en los prompts chocaba de frente.** El contrato decía *"do
not include file paths, file names, skill names, or read/load/check instructions"*. Pero el handoff
nuevo **es** un path: sin él, el analyst no encuentra las respuestas. Quedó como excepción nombrada y
angosta, con el motivo escrito al lado — el resto de la prohibición sigue en pie.

**3. `friday/prompt-excellence` enseñaba lo contrario.** Su señal de *context starvation* decía
*"FRIDAY omitted the raw user answer needed for an active analyst or architect loop"*. Con el
mecanismo nuevo eso es falso para el analyst en Fases 1 y 3 —la respuesta no viaja en el prompt— y
sigue siendo cierto para el architect, para la Fase 2 y para la Fase 4. Misma clase de referencia
vestigial que apareció en MEJ-03 y MEJ-06, y se corrigió igual: enumerando dónde sí vale.

**4. El prompt contract trataba las cinco fases como una.** Su sección *Subsequent Turns* decía
*"pass answers back exactly as the user provided them"* para todas. Al separarlas quedó explícito
algo que el diseño no había nombrado: **las Fases 2 y 4 no tienen log y su respuesta sí viaja en el
prompt** — son loops de aprobación de propuesta, no colas de preguntas. Sólo 1 y 3 cambian.

**5. Los startup reports no estaban estimados, y sin ellos el ítem se vacía.** Son donde el agente
declara qué leyó al arrancar. Sin la línea del log, un analyst en sesión nueva no tiene ninguna
obligación de mirarlo antes de empezar — que es exactamente el caso que MEJ-10 existe para resolver.
Se agregó a los dos: el de Fase 1 cuenta ítems `answered` y `open`, el de Fase 3 lista las stories
con respuestas pendientes de procesar.

**6. `functional-analysis` decía *"ask them all at once"*.** No era falso, pero fusionaba dos cosas
que ahora tienen dueños distintos: el analyst **escribe** todas las preguntas de una vez, y el
orquestador las **surface** en tandas de 5. La frontera quedó escrita para que ningún agente lea la
regla del otro como propia.

### DEU-05 — implementado; la mitad del diagnóstico era falsa y la solución propuesta sobraba

> Ejecutado el 2026-08-01. La recomendación del ítem —*"reformular como precondición del
> orquestador"*— quedó **descartada por innecesaria**.

#### Qué decía y qué es cierto

| Afirmación del ítem | Estado real |
|---|---|
| *"Varios agentes (`tasks`, `plan`, `review`, `tester`, `devops`)"* | **Son seis, no cinco.** Falta `temper-docs`, que trae el bloque idéntico |
| *"Un subagente no puede iniciar una conversación nueva; la instrucción es inejecutable"* | ✅ Cierto |
| *"…y depende de que el orquestador lo haga"* | **Falso.** Los 11 especialistas son `mode: subagent`: cada invocación arranca con su propio contexto, por construcción. No depende de nadie |

> La instrucción no era *inejecutable y delegable*. Era **inejecutable e innecesaria**: ordenaba algo
> que la plataforma ya garantiza. Por eso el path que el ítem recomendaba —moverla a FRIDAY— no iba:
> habría escrito una obligación nueva para producir un efecto que ya existe.

#### Lo que el ítem no vio: el problema era una línea de seis, no la sección

El bloque tenía seis líneas y sólo la primera era el defecto. Las otras cuatro —leer sólo lo listado,
no preguntar por decisiones ya documentadas, no cargar el codebase entero, leer el archivo de la fase
previa— son **ejecutables, útiles y no están escritas en ningún otro lado**. Borrar la sección entera
(la lectura natural de "eliminar la instrucción inejecutable") habría perdido la única disciplina de
lectura que tienen esos agentes.

#### Las decisiones

| # | Decisión | Fundamento |
|---|---|---|
| **1** | **Se borra la línea y se reformula el título.** `## Fresh context — start with a clean slate` → `## Context discipline — read only what you need`, con una línea de entrada que afirma el hecho en vez de ordenarlo: *"You start with your own context. Keep it narrow."* | El título ordenaba lo mismo que la línea borrada. Dejarlo habría conservado el defecto en la parte que más se lee |
| **2** | **Los cinco agentes sin el bloque quedan como están** — `backend`, `frontend`, `architect`, `discovery`, `analyst` | Decisión del usuario. DEU-05 es sobre una instrucción inejecutable; uniformar los once es otro ítem. Agregar reglas a contratos que nadie pidió es de donde salen las regresiones |

#### Dos cosas que se verificaron y NO se tocaron

- **`friday-session-mode-recommendation` no es la contraparte de esto.** Decide `clean session` vs
  `continue here` para la sesión *del usuario con FRIDAY*. Es otro eje por completo; tratarlo como
  parte de DEU-05 habría movido una política que no tiene nada que ver.
- **La variante de `temper-analyst` es correcta.** *"Phase 2 runs in a NEW session with clean
  context, after the PRD is approved"* no ordena al agente abrir nada: describe que las fases son
  invocaciones separadas, que sí es una precondición real del orquestador y ya está en su contrato.

#### Superficie — 6 archivos

`temper-tasks` · `temper-plan` · `temper-review` · `temper-tester` · `temper-devops` · `temper-docs`.
El bloque era idéntico carácter por carácter en los seis, así que el cambio fue el mismo en todos.

### DEU-02 — la skill se borró entera; el ítem describía la astilla

> Ejecutado el 2026-08-02, junto con la puesta al día de los catálogos de skills. El ítem pedía
> corregir dos filas duplicadas y un total que no cuadra. Las dos cosas eran ciertas y ninguna era
> el problema.

#### Siete hallazgos, y el del ítem era el menos grave

| # | Hallazgo |
|---|---|
| 1 | **No la cargaba ningún agente.** Grep en todo `assets/`: cero referencias fuera del propio archivo. No estaba en la Skill Loading Policy de FRIDAY ni en ningún otro `.agent.md`, ni en ninguno de los dos catálogos |
| 2 | **Sus reglas se dirigían a un agente que tiene prohibido cumplirlas.** *"the orchestrator estimates… update the actual usage in `.temper/budget.md`"* — FRIDAY tiene prohibición absoluta de escribir archivos, con dos excepciones nombradas (status de task, elicitation log). `budget.md` no es ninguna |
| 3 | **Nadie escribe `.temper/budget.md`.** La skill decía *"Generated by temper-architect (Phase 2)"*: la fase 2 es Feature decomposition del analyst, y el architect no tiene esa obligación en ningún lado. El `.temper/` de este mismo repo no tiene el archivo |
| 4 | **`BudgetCommand.cs:35` mandaba a correr `temper-ai init`, que no existe.** Mismo caso que el `temper-ai validate` de MEJ-06 y los comandos de DEU-06 |
| 5 | **Tres totales distintos:** la skill declaraba 88.000, su propio ejemplo implicaba 83.000 (75.000 restantes + 8.000 usados) y el CLI hardcodea `maxTotal = 83000` |
| 6 | **El ejemplo no cerraba consigo mismo:** 2.500 + 4.500 + 1.500 = 8.500, no 8.000; el restante daría 79.500; *"average per phase 4,000"* sobre tres fases da 2.833 |
| 7 | *(el del ítem)* `temper-analyst` dos veces con 5.000 y 15.000, `temper-architect` dos veces con 3.000, la fila 29 malformada (4 columnas en una tabla de 3), y "Total (full pipeline)" sin frontend, tester, devops, discovery ni friday |

> **Es la forma de MEJ-06, un escalón peor.** Ahí la capacidad vivía en agentes sin obligación y la
> obligación en agentes sin capacidad. Acá la obligación vive en **una skill que nadie carga**, está
> dirigida a un agente que **tiene prohibido** obedecerla, sobre un archivo que **nadie produce**,
> leído por un comando que apunta a **otro comando inexistente**.

**Decisión: se borra la skill.** Corregir las filas duplicadas dejaba los otros seis hallazgos en pie
y no cambiaba nada, porque nadie lee el archivo. Precedente directo de DEU-06 —`assets/commands/` se
descartó entero al ver que el instalador nunca los desplegaba—; acá es peor, porque sí se despliega.

Borrar la carpeta alcanzó, verificado con el mismo checklist de DEU-01 y DEU-06: el `.csproj` embebe
`assets/**/*` por glob sin enumerar nada, `src/` no la referencia (los únicos hits son DLLs
compilados viejos, el mismo no-problema que anotó DEU-01) y ningún catálogo la nombraba.

**§2.2 no se tocó.** Su línea de `raíz | 3 | setup-tasks, spec-generator, token-budget` queda como
está, igual que la de `workflow/jarvis/* | 5` que sobrevivió a DEU-01: §2 es la foto del 2026-07-31 y
§0 registra los cambios.

#### Lo que quedó abierto a propósito

> **SALDADO por DEU-07 — 2026-08-01.** El comando se borró. La superficie era mayor que los tres
> archivos estimados acá, y `budget` no estaba solo: `snapshot` e `incremental` tenían el mismo
> defecto y se fueron con él.

**El comando `temper-ai budget` sigue en pie.** `BudgetCommand.cs`, su registro en `Program.cs:116` y
su entrada en `MenuCommand.cs` no se tocaron: lee un archivo que nadie escribe, que es exactamente lo
que ya pasaba antes de borrar la skill. Se evaluó cerrarlo entero y se postergó — todo el backlog
hasta acá tocó sólo `assets/`, y meter `src/` en un quick win era cambiar de naturaleza el ítem.
Si se retoma, la superficie es esa: tres archivos, más el mensaje que nombra un `temper-ai init`
inexistente.

### Los dos catálogos de skills, al día

> Ejecutado el 2026-08-02, en la misma ola que DEU-02.

Faltaban las cinco skills acumuladas desde MEJ-02 — y **eran dos catálogos, no uno**: `docs/skills.md`
(el del repo) y `assets/docs/skills-catalog.md` (el que se le instala al usuario). El punto de retome
anterior sólo nombraba el primero.

Consumidores verificados contra los `.agent.md`, no asumidos:

| Skill | La cargan |
|---|---|
| `criterion-format` | `analyst` (fases 3/4/5), `tasks` (siempre), `backend`, `tester`, `review` — **cinco agentes** |
| `spec-delta` | `analyst` fase 4 |
| `spec-delta-apply` | `analyst` fase 5 |
| `elicitation-log` | `analyst` (fases 1/3) **+ `friday`** |
| `bug-refactor-items` | `tasks` |

`criterion-format` no tiene agente dueño, así que en `docs/skills.md` entró en una sección nueva
(**§5b Cross-cutting workflow skills**) en vez de repetirse bajo cinco consumidores.

**No eran cinco: eran siete.** Al terminar se diffearon las 61 skills reales contra los dos
catálogos, en vez de confiar en la lista del punto de retome. Aparecieron dos más, las dos activas:

- **`dbcontext-usage`** — `temper-backend` la carga en todo el camino `Data Access = Direct DbContext`
  (cinco referencias en su contrato). Faltaba en `docs/skills.md`; el catálogo la tenía por path.
- **`ddd-documents`** — la cargan `architect/design-workflow` y `architect/document-templates` para
  generar `DDD-Vocabulary.md`, `domain-model.md` y `system-architecture.md`. Faltaba en **los dos**.

**Tres cosas más que estaban mal y se corrigieron de paso:**

1. `docs/skills.md` §11 afirmaba *"`temper-tasks` loads no skills by default"*. Falso desde MEJ-03:
   carga `criterion-format` siempre.
2. La fila de `temper-analyst` en §12 nunca había listado `feature-decomposition`, que es de `dac1b34`.
3. En `assets/docs/skills-catalog.md`, `setup-tasks` y `task-lifecycle` vivían bajo **"Testing and
   DevOps"**. Se movieron a una sección **"Tasking and workflow"** nueva, junto a las dos que entraban
   ahí igual.
4. **`docs/skills.md` inventaba dos nombres de skill.** Decía `backend-dotnet-csharp` por
   `dotnet-csharp` y `backend-dotnet-orms-ef-core-queries` por `dotnet-ef-core-query-best-practices`.
   Se unificó al `name:` del frontmatter, que es el nombre real. Se verificó con un diff inverso —
   todos los `` `tokens` `` del doc contra los 61 nombres reales— y esos dos eran los únicos; el resto
   son nombres de agente o estados de task. **`assets/docs/skills-catalog.md` no se tocó en esto:**
   su sección de backend direcciona por *source path* a propósito, con la columna titulada
   `Skill (source path)` y prosa que explica el layout de carpetas. Son paths correctos, no nombres
   inventados.

#### Encontrado y NO tocado — tres cosas, cada una con su motivo

| Hallazgo | Por qué se dejó |
|---|---|
| **`devops/ci-cd` es una segunda skill huérfana.** Ningún agente ni skill la nombra; `temper-devops` carga sólo `devops/docker` y `devops/github-actions`. No está en ningún catálogo | **Decisión del usuario: se deja como está y no se toca.** Aunque el diagnóstico sea el mismo de DEU-02, no se borra ni entra al backlog. No volver a proponerlo |
| ~~`temper-frontend` no carga `criterion-format`~~ | **Resuelto en el momento, a pedido del usuario.** Ver abajo |

#### `temper-frontend` pasa a cargar `criterion-format`

> A pedido del usuario, en la misma ola. Salió del hallazgo de arriba.

Era el único de los cuatro agentes de implementación sin la skill: backend, tester y review ya la
cargaban. La duda al abrirlo era si el arreglo alcanzaba, porque **`temper-frontend` no tiene ningún
paso de contexto funcional propio** — a diferencia de `temper-backend`, que resuelve el parent work
item source en un bloque de veinte líneas, va de la delegación directo a implementar.

Resultó que alcanzaba, y por una razón que conviene dejar escrita: **`workflow/task-lifecycle` ya
trae toda la resolución**, y frontend ya la cargaba. Su paso 3 de readiness lee cada criterio del
`STORY.md` del `Work Item ID:`, hace el salto vía `**Story:**` cuando la task cuelga de un bug, para
y reporta si un slug no resuelve, y prohíbe inferir un criterio a partir de su slug. Frontend **ya
resolvía** criterios; lo único que le faltaba era la definición de qué es uno.

Por eso el cambio es **una sola regla en la Skill Loading Policy**, redactada como la del tester y
puesta antes del corte Blazor/Angular porque no depende del stack. No se le agregó un paso de
lectura de work item, que habría duplicado lo que `task-lifecycle` ya hace.

Superficie: `temper-frontend.agent.md` + las dos filas de `docs/skills.md` (§5b y §12).

### MEJ-08 — no había que hacer ejecutable el paralelismo; había que borrar el planificador

> Ejecutado el 2026-08-02. El planteo de §6 MEJ-08 queda **descartado entero**, incluidos sus cuatro
> paths y su recomendación preliminar (D). El diagnóstico erraba el mecanismo, y al verificarlo
> apareció algo bastante peor.

#### Qué decía el ítem y qué pasa de verdad

| Afirmación | Estado real |
|---|---|
| *"`temper-plan` calcula grupos de ejecución paralela"* | ✅ Cierto, y a lo grande: Fase 3 entera, tabla de "Rules for parallelism", sección "Parallel execution rules", `**Agents to spawn:**` y presupuesto por grupo |
| *"la regla «un especialista por sesión» los vuelve inejecutables"* | **Falso.** No es esa regla la que los bloquea |
| *"El paralelismo existe como documentación, no como comportamiento"* | ✅ Cierto, por una razón peor que la que da el ítem |
| Cita `temper-friday.agent.md:244` | Es la **252** |

**El hallazgo: FRIDAY nunca leyó `BUILD.md`.** Cero referencias a `BUILD` en su `.agent.md` y en las
**siete** skills `friday/*`. Su delegación sale de `Plan/INDEX.md` —el ID, el `Location`— y las
dependencias las verifica `task-lifecycle` en readiness.

Los grupos no estaban bloqueados por una invariante. **No tenían ejecutor.** Y `temper-plan:217`
le daba instrucciones de ejecución (*"the orchestrator… opens that Feature's `BUILD.md`, executes its
groups"*) a un agente que jamás abría el archivo — **el mismo defecto que MEJ-06 encontró en este
mismo agente**, que borró las 7 líneas de *verificación* dirigidas a nadie y dejó en pie las de
*ejecución*.

#### La decisión del usuario: no hay paralelismo

Con eso, los grupos pierden su única justificación, y al medir qué quedaba apareció que
**`BUILD.md` duplicaba `INDEX.md` casi por completo**:

| Contenido de `BUILD.md` | ¿Ya estaba en `INDEX.md`? |
|---|---|
| Orden de build de Features + `Depends on` | ✅ tabla `## Features` |
| Tasks por Feature, con agente y ubicación | ✅ `## Task Index` (`Agent`, `Location`) |
| Dependencias entre tasks | ✅ columna `Dependencies` |
| Estado | ✅ columna `Status` |
| `**Agents to spawn:**` por grupo | ✅ columna `Agent`, por task |
| Grupos de ejecución paralela | ❌ — descartados |
| Estimación de tokens por task/grupo/Feature | ❌ — único contenido propio, y sin consumidor vivo |

> **El círculo completo:** FRIDAY tenía a `temper-plan` en su routing table y podía invocarlo. O sea,
> spawneaba un agente para producir un archivo que nunca abría, cuyo contenido duplicaba un archivo
> que sí leía.

**Decisión: se borran `BUILD.md` y `temper-plan` enteros.** `Plan/INDEX.md` es el plan de ejecución.
Es la misma clase de decisión que DEU-01 (JARVIS) y DEU-06 (`assets/commands/`): no se deprecia, se
borra.

#### Vestigial que colgaba del concepto

- **`temper-tasks:333` ponía `**Group:** [will be assigned by temper-plan]` en cada task file.**
  Grep en todo `assets/`: **cero consumidores**. Nadie leyó nunca ese campo.
- `temper-tasks:312` — *"The orchestrator will then execute tasks by group, spawning specialized
  sub-agents. Tasks with no dependencies can be executed in parallel."*
- `temper-tasks:177` — *"tests… can be written in parallel if the interface is stable"*. Reescrito en
  términos de dependencia, que es lo que la regla realmente decide.
- Tres `/temper-plan` escritos como slash command (`temper-tasks:316`, `:474`, `setup-tasks:169`) —
  y los slash commands se habían borrado en DEU-06.

#### Superficie — 11 archivos, contra los 6 que se estimaron al decidir

| Archivo | Estado |
|---|---|
| `assets/agents/temper-plan.agent.md` | ✅ borrado |
| `temper-friday.agent.md` | ✅ fila de la routing table |
| `temper-tasks.agent.md` | ✅ árbol de `Plan/`, `## Execution order`, `## Next phase`, campo `**Group:**`, reporte final, regla 5 de secuenciación |
| `setup-tasks/SKILL.md` | ✅ paso 1 de "Next Steps" |
| `temper-docs.agent.md` | ✅ context files + paso 7 (era redundante con el 3 salvo por `BUILD.md`) |
| `temper-review.agent.md` | ✅ context files + Fase 1 paso 4, que conserva la verificación y pierde la lectura |
| `docs/agents.md` | ✅ fila del mapa, sección §5 completa, renumeradas §6–§11 → §5–§10, dos listas de progresión |
| `docs/skills.md` | ✅ tres lugares (§5, §11, §12) |
| `docs/friday-workflow.md` | ✅ "Phase D — Tasking and planning" → "Tasking" |
| `README.md` | ✅ dos lugares |

#### Lo que quedó deliberadamente afuera: `src/Incremental`

> **SALDADO por DEU-07 — 2026-08-01.** Se borró entero, junto con `snapshot` y `budget`.

`IncrementalUpdateService.cs` y `IncrementalCommand.cs` tienen un grafo de dependencias de fases
hardcodeado que incluye `temper-plan`, más tests unitarios que afirman sobre él. **No se tocó**, y no
por alcance: **ninguna de sus siete filas es correcta hoy.** Sus `TrackedFiles` son de un mundo
anterior a `dac1b34` — `prd.md`, `specs/INDEX.md`, `tasks/INDEX.md`, `build-plan.md` — y sus fases
`temper-analyst-prd` / `temper-analyst-spec` no existen (el analyst tiene cinco fases y la 2 es
decomposición de Features). No hay `temper-discovery` ni ningún agente de implementación.

Borrarle la fila de `temper-plan` habría simulado que se arregla algo. Es un huérfano de la misma
familia que `token-budget` (DEU-02) y que el `temper-ai init` inexistente: **un comando vivo
(`temper-ai incremental`) operando sobre un modelo muerto.** Queda como ítem propio.

### DEU-07 — `snapshot`, `incremental` y `budget` borrados: eran no-ops, no comandos desactualizados

> **IMPLEMENTADO — 2026-08-01.** Primera vez que el backlog toca `src/`. Sale de mirar juntos los
> tres pendientes que habían quedado anotados al cerrar MEJ-08 y DEU-02.

#### Eran tres comandos, no dos, y el diagnóstico se quedaba corto

El punto de retome anotaba dos (`src/Incremental` y `temper-ai budget`) y los describía como
*"superficie de CLI viva apoyada sobre un modelo del workflow que ya no es el vigente"*. Al abrirlos
apareció un tercero con el mismo defecto —**`snapshot`**, que no estaba en ninguna lista— y algo más
fuerte que "desactualizados": **los tres son no-ops garantizados**, no comandos que devuelven
resultados equivocados.

| | Por qué no puede funcionar |
|---|---|
| **`snapshot`** | `SnapshotService._trackedFiles` rastrea `constitution.md`, `spec.md`, `design.md`, `tasks.md`, `budget.md`. **Los cinco son de un modelo que no existe** — el `.temper/` real tiene `friday-state.json`, `neural-export.md` y `neural.db`. `CreateSnapshot` no encuentra nunca un archivo, borra el directorio que acaba de crear y sale por `Failure("No tracked files found to snapshot.")`. **Nunca creó un snapshot** |
| **`incremental`** | Cuelga del anterior: `AnalyzeChanges` sale con `NoChanges()` si no existe `.temper/.snapshots/`, y como `snapshot` no produce ninguno, **siempre responde "no hay cambios"**. Aparte, su mapa de siete fases es el que ya describía MEJ-08: incluye `temper-plan` (borrado) y rastrea `prd.md`, `specs/INDEX.md`, `backend-config.md`, `build-plan.md` |
| **`budget`** | Lee `.temper/budget.md`, sin escritor desde que DEU-02 borró `token-budget`. Dos hallazgos nuevos: le dice al usuario *"Ejecutá `temper-ai init`"*, **comando que no existe en `Program.cs`**; y tiene `maxTotal = 83000` hardcodeado, cuando la skill borrada declaraba 88.000 — el número inconsistente que DEU-02 señaló estaba **además duplicado en C#, y con un tercer valor** |

**El patrón es el de siempre, invertido.** El defecto recurrente del backlog es el artefacto que
nadie lee. Acá son **lectores sin escritor**: tres comandos que consumen archivos que ningún agente
produce. Misma familia que `token-budget` (DEU-02) y que `assets/commands/` (DEU-06).

#### Por qué borrar y no reapuntar al modelo vigente

Reescribirlos sobre los artefactos actuales sería **construir tres cosas nuevas, no reparar tres
viejas**, y ninguna tiene hoy quien la pida:

- El modelo de fases que `incremental` calcula lo borró MEJ-08 junto con el planificador. No hay a
  qué volver.
- `git` ya da snapshot y rollback de verdad, sobre todo el repo y no sobre cinco archivos elegidos a
  mano.
- El presupuesto de tokens ya se evaluó entero en DEU-02 y se resolvió borrando, no corrigiendo.

#### La superficie era mayor que la anotada

DEU-02 estimaba *"tres archivos"* para cerrar `budget`. Fueron **15**:

| Acción | Archivos |
|---|---|
| Borrar comandos | `BudgetCommand.cs`, `IncrementalCommand.cs`, `SnapshotCommand.cs` |
| Borrar servicios | `Core/Incremental/` (3) y `Core/Snapshots/` (3) — carpetas completas |
| Borrar tests | `IncrementalUpdateServiceTests.cs`, `SnapshotServiceTests.cs` |
| Limpiar registro | `Program.cs` — 3 `AddCommand` **y** 3 entradas del menú interactivo (`RunMenu`) |
| Limpiar registro | `MenuCommand.cs` — 3 entradas **y** 3 `AddCommand` del sub-app, que es un segundo registro paralelo |
| Documentación | `README.md` — 3 filas de la tabla "CLI commands" |

**El registro de comandos está duplicado.** `Program.cs` y `MenuCommand.cs` mantienen cada uno su
propia lista, y `Program.cs` la mantiene **dos veces** (el `config.AddCommand` y el array de
`RunMenu`). Son tres lugares que hay que editar a mano para agregar o sacar un comando, sin nada que
los mantenga sincronizados. **No se tocó** —es un refactor que este ítem no pidió— pero es la razón
de que la superficie triplicara la estimación, y es deuda propia.

#### Verificación

- `dotnet build`: **correcto**, 0 errores. Los 7 warnings son preexistentes (`NU1903` de
  `SQLitePCLRaw` y un `CS8600` en `NeuralCoreService.cs:87`), ninguno de los archivos tocados.
- `dotnet test`: **95/95 pasan** (13 Core + 40 NeuralCore.Domain + 42 Installer), 0 fallos.
- Cero referencias a `temper-ai snapshot|incremental|budget` en `assets/` y `docs/` — **ningún agente
  los invocaba nunca**, ni antes ni después.
- Grep final del vocabulario: los únicos hits que quedan son usos legítimos del inglés —`budgets` de
  negocio en `temper-architect.agent.md:26`, `incremental scope` en `temper-discovery.agent.md` y
  `friday/discovery-communication`, `build incrementally` en la skill de LINQ. Ninguno es una
  referencia a los comandos.

#### Lo que NO se tocó, y por qué

- **`NeuralCoreDbContextModelSnapshot.cs`** — es una migración de EF Core. Falso positivo del grep
  por la palabra `Snapshot`.
- **§2.4 y §4 (fila 12) de este documento** afirman que el CLI tiene `snapshot`, `incremental` y
  `budget`, y la fila 12 los cuenta como **ventaja de TemperAI sobre OpenSpec** en gestión de costos.
  Ya no es cierto. Se dejan igual **por la convención establecida en DEU-02**: §1–§4 es el
  diagnóstico original y se conserva como registro de lo que se vio en su momento, no como
  descripción del estado actual. El estado actual vive en §0.

### DEU-08 — `temper-review` borrado: la pregunta postergada cuatro veces estaba mal planteada

> **IMPLEMENTADO — 2026-08-01.** La duda registrada era *"¿`temper-review` sigue en el flujo?"*.
> Al abrirla, la respuesta resultó ser que **hace rato que no está en el flujo**, y lo que quedaba
> era un agente on-demand que se presentaba como fase obligatoria del pipeline.

#### Ya era on-demand, y su compuerta ya era redundante

| Hallazgo | Evidencia |
|---|---|
| **FRIDAY lo ruteaba sólo a pedido**, como cualquier especialista. No participaba de ninguna transición de estado | `temper-friday.agent.md:132` |
| **El `pending-review` que cierra una task es la aprobación del *usuario*, no la suya.** FRIDAY hace `pending-review` → `done` en su step G | `temper-friday.agent.md:281`, `task-lifecycle:51` |
| **Pero el agente se declaraba fase obligatoria:** *"the sixth agent in the TemperAI SDD workflow"*, se anunciaba como `Phase 6` y cerraba con `→ PROCEED to /temper-docs` | todo el `.agent.md` |
| **Su compuerta de build no era sólo inejecutable: era redundante.** MEJ-06 movió el build gate al agente que escribe el código — *"A task never reaches `pending-review` with the build broken"* | `task-lifecycle:227` |

Eso último es lo que desbloqueó la decisión. MEJ-06 la había dejado explícitamente afuera *"porque
su permanencia en el flujo está en duda"*; lo que no se vio entonces es que **la misma decisión de
MEJ-06 ya había vaciado las Fases 2 y 3**. No había que arreglarlas: la garantía ya existía río
arriba.

#### No podía escribir su propio entregable

**Era el único de los 11 agentes sin `edit: allow`** — su bloque `permission:` tenía sólo `read`.
Y su Phase 7 declaraba `• Files generated: Docs/Application/review-report.md`: un archivo que no
podía crear, y que ninguna de sus fases le decía que escribiera.

`temper-docs.agent.md:75` **sí lo declaraba como lector** —*"If available, read the review report
from `temper-review`"*—, guardado tras un `If available` que nunca se cumplía, y sin nombrar la
misma ruta que el productor. La forma exacta del huérfano acá es **consumidor real, productor sin
permiso**.

#### Y se contradecía a sí mismo

- **Vestigial de MEJ-03 que se escapó.** La Phase 6 decía *"For each **edge case** listed in the
  parent work item source file"*. MEJ-03 eliminó los edge cases como objeto separado. §0 registra que
  este archivo se actualizó — y se actualizó la matriz de trazabilidad (correcta, con una fila por
  escenario), **pero no la Phase 6**. Las dos mitades del mismo archivo usaban modelos distintos.
- **Dos secciones numeradas `Phase 7`** (generar reporte, y reportar al orquestador).
- **`/temper-docs` y `/temper-review`**, comandos slash que DEU-06 probó que nunca existieron.
- **Phase 1.4 exigía que *todas* las tasks estuvieran `done`** — un agente de fin-de-proyecto, contra
  un modelo que cierra por task.
- **La tabla de 19 convenciones de la Phase 5 era sólo .NET backend**, sin nada de frontend pese a
  existir `temper-frontend`.

#### Lo que se creía que se perdía, y ya estaba cubierto

El riesgo real del borrado era la **matriz de trazabilidad criterio↔código** — lo único que sólo él
hacía. **Corrección del usuario, y era correcta: ya lo hace el agente que escribe el código.** La
cadena está completa sin él:

| Garantía | Quién | Dónde |
|---|---|---|
| Todo criterio está en **al menos una** task | `temper-tasks` | autoverificación #8 (`:442`) + regla absoluta (`:554`) |
| Todo criterio de la task está implementado **como dice su enunciado**, con todos sus escenarios | `temper-backend` | `:498-499`, bloque `[Universal — always]` de la Phase 5 |
| Los escenarios tienen test | `temper-tester` | ya medía cobertura contra `Happy`/`Edge`/`Error` |

**Es el hallazgo de MEJ-06 otra vez:** la obligación ya vivía río arriba, en agentes que sí pueden
cumplirla y que están ahí con el contexto cargado. No queda gap que anotar.

#### Superficie — 10 archivos, contra los 8 estimados

| Archivo | Qué |
|---|---|
| 🗑️ `assets/agents/temper-review.agent.md` | borrado entero |
| `temper-docs.agent.md` | `/temper-review` en la description, y el paso 7 que leía el review report |
| `temper-friday.agent.md` | fila de la tabla de routing |
| `docs/agents.md` | fila de la tabla, §9 entera, **y las dos listas de progresión** (greenfield y brownfield) — renumerado a 1–9 |
| `docs/friday-workflow.md` | 3 lugares, incluido *"Phase F — Review and documentation"* → *"Phase F — Documentation"* |
| `README.md` | 3 lugares |
| `docs/skills.md` | fila de consumidores de `criterion-format`, §10 "Review skills" entera, fila del resumen — renumerado |
| `InstallerServiceTests.cs` | **no estaba en la estimación** — leía el archivo real `temper-review.md`; el test se rompía |
| `ClaudeAssetConverterTests.cs` | **tampoco** — usaba `name: temper-review` como fixture |
| `temper-docs.agent.md` (3 etiquetas más) | ver abajo |

**Los dos tests son la sorpresa.** `InstallerServiceTests:304` hacía `File.ReadAllText(...
"temper-review.md")` para verificar que la **forma backtick pelada** (`` `backend/dotnet/api` ``) se
aplana bajo Claude. Al borrar el agente el test fallaba. Se verificó antes de tocarlo: **ningún otro
agente usa esa forma** —`temper-backend` usa la de path completo—, así que la aserción se quedaba sin
sujeto. Se borró, **no se perdió cobertura**: la conversión está probada con fixtures sintéticos en
`ClaudeAssetConverterTests:183-189` y `ClaudeSkillConverterTests:132`, que es donde corresponde.

#### Hecho más allá del pedido, y por qué

Al sacar `/temper-review` de la description de `temper-docs` se fue con ella el `Phase 7.` de la
misma línea, y eso dejaba el archivo inconsistente consigo mismo: el cuerpo seguía firmando
`> Generated by TemperAI — temper-docs (Phase 7)` y `✅ Phase 7 (Docs) complete`. Se limpiaron esas
tres etiquetas. **Son la numeración del pipeline global muerto, no fases internas del agente** — sus
`### Phase 6` / `### Phase 7` propias se dejaron intactas, igual que las de `temper-backend`,
`temper-tasks`, `temper-tester` y las skills del architect.

#### El agujero del frontend — encontrado acá, cerrado a pedido del usuario

**`temper-frontend` no verificaba criterios al cerrar.** Cargaba `criterion-format` para *leer* los
criterios (`:57-59`), pero su `## Completion Report` no tenía nada equivalente a los dos `✅` de
`temper-backend:498-499`. La cadena de garantías de arriba tenía ese agujero del lado del front: la
task se cerraba con el build verde y nadie confirmaba que la interfaz hiciera lo que el criterio
pedía.

Se anotó como ítem propio y **el usuario pidió cerrarlo en el acto**. Se agregó una sección
`## Criterion Verification` entre `## Build Verification` y `## Completion Report` —mismo orden que
el backend, build primero y validación por lectura después— con exactamente las dos afirmaciones del
backend y ninguna más: el **enunciado** implementado como se lee, y todos los escenarios
`Happy`/`Edge`/`Error` manejados. Más una línea en el completion report, y el caso
`Implements: none` excluido explícitamente (setup, bug y refactor conservan reglas inline —
decisión 1 de MEJ-03).

**Superficie: 1 archivo.** Se verificó que `docs/agents.md` **no** documenta ni el build gate ni la
verificación de criterios del backend —es catálogo de rol y skills, no de procedimiento—, así que
documentar la del frontend habría roto la simetría en lugar de mantenerla. `docs/skills.md:75` y su
resumen ya listaban a `temper-frontend` como consumidor de `criterion-format`: seguían correctos.

> **La regla vive en el `.agent.md`, no en `task-lifecycle`.** Es deliberado y sigue al backend: el
> build gate sí es de la skill (decisión 5 de MEJ-06, lo comparten los cuatro agentes de
> implementación), pero la verificación de criterios la escribe cada agente en su contrato porque el
> tester y devops no la tienen igual.

#### Verificación

- `dotnet build`: correcto, 0 errores.
- `dotnet test`: **95/95 pasan** — incluidos los dos tests tocados.
- Barrido final: **cero** ocurrencias de `temper-review` y `review-report` en todo el repo. Las
  `Phase 6` / `Phase 7` que quedan son fases internas de otros agentes, todas legítimas.

### DEU-04 + MEJ-05 — el state: la validación existía, tenía 20 reglas, y nunca corrió

> **IMPLEMENTADO — 2026-08-02.** Se abrieron juntos porque el path C de MEJ-05 (*simplificar hasta
> que la validación sea trivial*) y DEU-04 son el mismo trabajo. **Los dos diagnósticos eran
> secundarios**, y lo que apareció al verificar es peor que lo que describían.

#### Lo que decían los ítems, y lo que pasa de verdad

| Afirmación | Estado real |
|---|---|
| DEU-04: *"~40 campos"* | **Son 76 campos hoja.** `waiting_for` sola tiene 15 valores de enum; `last_report_type`, 17 |
| DEU-04: *"es el punto de fallo más probable y depende de que un LLM lo mantenga bien formado"* | Cierto, pero no es una predicción: **ya falló, y hace dos meses** |
| MEJ-05: *"Es JSON generado por LLM sin validador"* | **Falso.** El validador está escrito: `Required-Field Validation`, 20 reglas, en el mismo archivo que el schema |

#### Los dos hallazgos que cambian el ítem

**1. El único `friday-state.json` real del repo era inválido contra su propio schema.**

`.temper/friday-state.json` decía `"status": "idle"`. Los siete valores válidos son
`fresh | in-progress | awaiting-approval | awaiting-task-approval | awaiting-agent-cycle | complete | blocked`,
y la tercera regla de validación dice *"`status` must be one of the defined status values"*.
Se revisaron **los cinco commits** que tocaron el schema: `idle` no fue válido nunca, en ninguna
versión. El archivo estaba roto desde el 24 de junio y ningún arranque de FRIDAY lo detectó.

**2. El camino de discovery entero era inválido por construcción.**

`friday/discovery-communication:120-126` **obliga** a persistir siete valores que el schema no admitía:

| Campo | Lo que discovery escribe | Lo que el schema admitía |
|---|---|---|
| `active_cycle.agent` | `temper-discovery` | sólo `temper-analyst \| temper-architect` |
| `phase` | `discovery` | las 5 fases del analyst |
| `cycle_type` | `scope-approval` | 5 valores, ninguno |
| `waiting_for` | `scope-approval`, `discovery-run` | 15 valores, ninguno |
| `last_report_type` | `scope-proposal`, `discovery-completion` | 17 valores, ninguno |
| `question_origin` | `discovery` | `analyst \| architect \| null` |
| `interaction_type` | los de discovery | 6 valores, ninguno |

Y `Active-Cycle Validation` exigía *"`agent` with `temper-analyst` or `temper-architect`"`*. O sea:
**una validación que corriera de verdad habría bloqueado la entrada brownfield entera**, que es una
de las dos puertas de entrada del sistema y entró en `dac1b34`.

> **Es la forma de MEJ-06 otra vez, en el otro eje.** Ahí la capacidad vivía en agentes sin
> obligación y la obligación en agentes sin capacidad. Acá **la obligación existe, es correcta, y
> está dirigida a un LLM al que se le pide recordar 76 campos y dos enums de 15 y 17 valores**
> mientras hace otra cosa. No hace falta que se corrompa el archivo: alcanza con que el schema
> envejezca en una mitad, que es exactamente lo que pasó.

#### Las decisiones

| # | Decisión | Fundamento |
|---|---|---|
| **1** | **`session_metrics` se borra entero, y `friday/session-mode-recommendation` con él** | Decisión del usuario. Eran 14 de los 76 campos, con **un solo lector**, y tres de ellos derivados: `distinct_specialist_count` es el largo del array de al lado, `risk_score` la suma de otros nueve, `next_action_type` la proyección del checkpoint en curso. Todo eso para producir **una recomendación no vinculante de dos valores**, con un modelo aditivo de 10 términos, 6 grupos de umbral y 7 excepciones duras. En el archivo real estaban los 14 en cero |
| **2** | **La recomendación de modo de sesión sobrevive; la maquinaria no** | La interacción es útil y el usuario la usa. Lo que se va es la pretensión de calcularla: FRIDAY la juzga de la conversación que tiene delante, en una línea del contrato, sin persistir nada |
| **3** | **El schema deja de enumerar el vocabulario de los ciclos** | Es la causa del hallazgo 2. Los enums estaban escritos **dos veces** —acá y en cada skill `*-communication`—, así que discovery pudo agregar los suyos en una sola mitad. El schema pasa a ser dueño de la **forma** (qué claves existen, de qué tipo, cuándo son obligatorias) y la skill de cada agente, dueña de sus **valores**. Una definición por valor no puede desincronizarse de sí misma |
| **4** | **Un valor que el schema no lista no es un error** | Es la regla que hace que la decisión 3 se sostenga. Sin ella, el mismo LLM que antes validaba contra el enum viejo ahora rechaza todo lo que no reconoce, que es peor |
| **5** | **La validación no se recortó tanto como se esperaba** | Sólo dos de las 20 reglas eran de `session_metrics`. El resto —JSON válido, campos requeridos, tipos, rangos, `step` único y secuencial, coherencia entre campos— **ya era verificable sin recordar ningún enum**. El problema nunca fue el número de reglas: era que ocho de ellas dependían de una lista que envejecía |

#### Lo que aparece escrito y no estaba en ningún lado: qué no va nunca en el state

La sección `## Session Metrics` se reemplazó por `## What Never Goes In State`, con la regla general
que el caso particular deja:

- Nada que sólo pueda producirse **mirando la conversación** — cuántos especialistas corrieron, cuántas
  rondas llevó un loop, qué tan largo fue un output, qué tan riesgoso parece seguir.
- Nada que **otro campo ya determine** — un contador de una lista guardada al lado, o un score
  calculado de otros campos guardados, es una segunda copia que puede discrepar de la primera.

Sin esto, el ítem arregla `session_metrics` y no impide el siguiente.

#### Superficie — 10 archivos

| Archivo | Qué |
|---|---|
| 🗑️ `workflow/friday/session-mode-recommendation/SKILL.md` | borrado entero — 163 líneas |
| `workflow/friday/analyst-communication` | **no estaba estimado** — recibe el mapeo fase → `cycle_type` que el schema dejó de tener. Ver abajo |
| `workflow/friday/state-schema` | `session_metrics` fuera del JSON y de la validación · `## Vocabulary Ownership` nueva, con el *por qué* de discovery escrito al lado · `## What Never Goes In State` reemplaza a `## Session Metrics` · enums de ciclo delegados en el bloque JSON, en `Active-Cycle Validation` y en los bloques de analyst/architect · `discovery-communication` sumada a las dos listas de contratos |
| `temper-friday.agent.md` | 8 lugares: State Policy, Skill Loading Policy, campo del checkpoint, Steps C/F/H, la línea de carga suelta y la regla del resumen final. Step F pasa de *cargar la skill* a juzgarlo en el momento; entra una regla nueva: *never persist counters about the conversation itself* |
| `.temper/friday-state.json` | `status: "idle"` → `fresh` y `session_metrics` fuera. **Es el archivo del hallazgo 1** |
| `assets/docs/skills-catalog.md` · `docs/skills.md` | fila de la skill borrada |
| `docs/agents.md` | fila de la skill borrada **+ `friday-discovery-communication`, que faltaba en la lista** |
| `docs/friday-workflow.md` | §6 (métricas), §7 (la base de la recomendación) y el paso vestigial de `temper-plan` |
| `README.md` | *"session-mode guidance"* |

**El state pasa de 76 campos hoja a 62**, y el schema de 400 líneas a 371.

#### Lo que apareció al implementar

**1. Delegar no siempre es sacar una copia: dos veces era sacar la única.** Al mover el vocabulario a
la skill dueña hubo que verificar que la skill efectivamente lo tuviera, y en dos lugares no lo tenía:

- **El mapeo fase → `cycle_type` de las Fases 1 y 3.** `analyst-communication` listaba el enum de
  `cycle_type` completo, pero para las Fases 1 y 3 sólo decía *"Persist only `phase`, `cycle_type`,
  `waiting_for`, and the log file path"* — sin nombrar **cuál** de los cuatro valores va. Las Fases
  2, 4 y 5 sí lo dicen. El mapeo vivía únicamente en el schema, así que borrarlo lo destruía y dejaba
  a FRIDAY infiriéndolo del nombre — que es lo que la última línea de esa misma sección prohíbe.
  Se movió como tabla de cinco filas a `analyst-communication`, su dueño.
- **`Analyst-Specific State Notes` era una tercera copia.** No dos: el schema tenía el vocabulario en
  el bloque JSON, en `Active-Cycle Validation` **y** acá abajo. La tercera contradecía de frente a la
  sección `Vocabulary Ownership` recién escrita, en el mismo archivo.

> La lección para la próxima delegación: **grepear al dueño antes de borrar la copia.** Una sección
> que parece redundante puede ser la única que baja del enum al caso concreto.

#### Vestigial corregido de paso

Dos referencias a `temper-plan`, borrado en MEJ-08, que la ola de entonces no encontró:

- `state-schema`, `Prerequisite Checks`: *"Plan generation may start only after task generation is
  complete and approved."* — un prerequisito para un agente que no existe.
- `docs/friday-workflow.md`, journey de proyecto nuevo: *"7. Approve build planning."* — renumerado a 9 pasos.

#### Verificación

- `dotnet build`: correcto, 0 errores. Los 6 warnings son los `NU1903` preexistentes de `SQLitePCLRaw`.
- `dotnet test`: **95/95 pasan** (13 Core + 40 NeuralCore.Domain + 42 Installer).
- Barrido del vocabulario en `.md`, `.cs` y `.json`: los únicos hits que sobreviven de `session mode`
  son los **cinco de la interacción**, que sobrevive por la decisión 2 — incluida la desambiguación
  del `continue` pelado en `temper-friday:214` y `:232`, que sigue haciendo falta porque FRIDAY sigue
  preguntando. Cero hits de los 14 campos.

#### Encontrado y NO tocado

| Hallazgo | Por qué se dejó |
|---|---|
| **`request_summary` no tiene ningún lector.** Es campo requerido por la validación y ningún agente ni skill lo lee fuera del schema | Es el único campo que le dice a un humano que abre el archivo qué estaba pasando. Borrarlo es la decisión 1 aplicada a algo que no es un contador. **Queda anotado, no propuesto** |
| **`question_origin` es derivado de `active_cycle.agent`** — la decisión 2 de arriba lo haría candidato a borrarse | Se le arregló el enum (pasó a *"mirrors `agent`"`*, que era el defecto de discovery) pero no se borró: lo leen las tres skills `*-communication` y borrarlo es un cambio de contrato que este ítem no pidió |

### DEU-03 — la pregunta del ítem tenía respuesta; el defecto estaba en la frontera, no en las skills

> **IMPLEMENTADO — 2026-08-02.** El ítem preguntaba si `temper-docs` sin skills era intencional o un
> olvido. La respuesta resultó ser *"ninguna de las dos"*: el agente sin skills era un síntoma, y
> abajo había **dos agentes escribiendo el mismo documento** porque la regla que debía impedirlo
> estaba escrita tres veces y había envejecido en la copia equivocada.

#### Lo que decía y lo que se encontró

El ítem quedó reducido a `temper-docs` (MEJ-08 borró `temper-plan`) y decía que sus contratos inline
*"rompen la separación agente/skill que el resto del sistema respeta"*. Cierto pero irrelevante: el
contraejemplo es `architect/document-templates`, 409 líneas de plantillas con **un solo consumidor**,
que es skill igual. O sea que la forma no estaba mal por sí misma.

**El hallazgo real: la frontera architect ↔ docs estaba en tres lugares y ya había divergido.**

| Dónde | Cuántos documentos del architect nombraba |
|---|---|
| `temper-docs.agent.md:30-34` — *"Non-overlap rule — CRITICAL"* | **3** |
| `temper-docs.agent.md:651` — regla absoluta | **3** (tercera copia) |
| `architect/document-templates` — *"Document Responsibility Separation"* | **6** |

Los tres que faltaban en la copia que `temper-docs` lee eran `backend-config.md`, `frontend-config.md`
y **`api-contracts.md`**. Consecuencia directa: **el sistema producía dos documentos de endpoints**
—`Docs/API.md` desde `temper-docs` y `Docs/Application/System/api-contracts.md` desde el architect—
de fuentes distintas y sin ninguna regla que los relacionara.

**Y el consumidor de uno de los dos no existía.** `document-templates` afirmaba que `api-contracts.md`
es *"Used by the frontend agent to ensure endpoint compatibility"*. Grep en todo `assets/`: **cero
referencias** en `temper-frontend` y en sus skills. Es el huérfano de DEU-02 y DEU-07 otra vez —
productor sin lector— pero disfrazado, porque el lector estaba **nombrado** en la documentación.

#### Las decisiones

| # | Decisión | Fundamento |
|---|---|---|
| **1** | **La frontera pasa a una skill compartida nueva, `workflow/document-ownership`** | Decisión del usuario. Dos consumidores en dos agentes distintos — el criterio que el proyecto ya usó para `criterion-format` y `elicitation-log`. Una tabla, un dueño por documento, y la regla *link-never-duplicate* escrita una sola vez |
| **2** | **Queda un solo documento de endpoints: `Docs/API.md`, producido por `temper-architect`** | Decisión del usuario (*"debe quedarse uno y el front debe consumir el mismo"*). Gana el del architect en **fuente** y el del docs agent en **nombre**: se extrae del backend construido —as-built, no la spec— y se escribe en la ruta que el README ya linkeaba. `temper-docs` tiene prohibido leer código, así que no podía ser el productor |
| **3** | **`temper-frontend` pasa a leer el contrato de endpoints de verdad** | Cierra el consumidor que nunca existió. Y la regla que lo hace útil es la prohibición: **nunca inferir una ruta, un campo o un status code de la user story**. Si el endpoint no está ni en `Docs/API.md` ni en el backend construido, no está construido — reporta y para |
| **4** | **La pregunta de si se genera el documento la hace el orquestador; la respuesta es del usuario** | Corrección del usuario sobre dos propuestas mías, una en cada extremo. Ni dejarlo a que el usuario se acuerde de pedirlo (§8.4: *nada que dependa de que un humano se acuerde*), ni volverlo obligatorio: **a veces no se quiere el documento** y alcanza con que el front lea el contrato del backend directo. Es el precedente exacto de la decisión 1 de MEJ-02 punto 3 — FRIDAY propone las dos formas y pregunta, sin default en ninguna dirección |
| **5** | **Las plantillas de `temper-docs` sí van a skill** | Decisión del usuario, y corrige el criterio que yo venía aplicando: *"se hace una skill cuando algo puede ser bien separado para el agente, no sólo cuando algo es compartido"*. Dos consumidores es **una** razón suficiente, no la única. Acá paga la carga por documento: generar el changelog deja de arrastrar la estructura del README |

> **El momento importa y por eso la pregunta va donde va.** El frontend necesita el contrato
> *durante* la implementación; la documentación se escribe al final. Por eso el productor es el
> architect —que corre temprano y lee código— y por eso la pregunta la dispara el orquestador al
> completarse el backend, no la corrida de docs.

#### Superficie — 11 archivos

| Archivo | Qué |
|---|---|
| 🆕 `workflow/document-ownership/SKILL.md` | creada — 91 líneas. Tabla de dueños, regla de linkear, y el contrato de `Docs/API.md` con sus dos caminos |
| 🆕 `workflow/docs/document-templates/SKILL.md` | creada — 322 líneas. Plantillas de `README`, `ARCHITECTURE`, `SYSTEM` y `CHANGELOG`, para cargar de a una |
| `temper-docs.agent.md` | **657 → 215 líneas.** Plantillas fuera, Fase 6 (generar API.md) eliminada, frontera delegada, fases renumeradas, política de skills nueva |
| `architect/document-templates` | tabla de frontera → puntero · `api-contracts.md` → `Docs/API.md` en 4 lugares · trigger reescrito |
| `architect/proposal-formats` | la nota de cierre que ofrecía `api-contracts.md` |
| `friday/implementation-delegation` | sección nueva con la pregunta de las dos formas + 1 línea en el Pre-Delegation Checklist |
| `temper-frontend.agent.md` | sección `## Endpoint Contracts` nueva, con las dos fuentes y la prohibición de inventar |
| `temper-tasks.agent.md` | *"the fourth agent"* → *"the tasking subagent"* |
| `docs/skills.md` | `document-ownership` en §5b · **§10 deja de ser "Agents with no active skill loading"** y pasa a "Documentation skills" · 2 filas del resumen |
| `assets/docs/skills-catalog.md` | `document-ownership` en Tasking and workflow + sección `## Documentation` nueva |
| `docs/agents.md` | §9 — `Docs/API.md` fuera de sus outputs, boundaries y skills al día |

**Ya no hay ningún agente sin skills.** Era el último, y la fila de `docs/skills.md` que los contaba
se quedó sin sujeto.

#### Vestigial corregido de paso

- **`temper-docs:19`: *"You are the seventh and final agent in the TemperAI SDD workflow"*.** Con
  `temper-plan` (MEJ-08) y `temper-review` (DEU-08) borrados, la numeración era falsa.
  `temper-tasks:21` decía *"the fourth agent"*. Los dos pasaron a nombre de rol, que es la
  convención que `temper-devops` y `temper-tester` ya usaban — **había dos convenciones conviviendo**.
- **Dos secciones numeradas `Phase 5b`** (generar SYSTEM.md y reportarlo), el mismo defecto que DEU-08
  encontró en `temper-review`. La secuencia real era 1, 2, 3, 4, 5, 5b, 5b, 6, 7, 8, 9, 10.
- **3 referencias a `the constitution`**, artefacto del modelo muerto que DEU-07 documentó. La peor
  era un **gate**: *"If the constitution includes a REST API"* decidía si se generaba `API.md`.
- **`Docs/CHANGELOG.md` citaba *"items from the review report"***, de `temper-review`.

#### Verificación

- `dotnet build`: correcto, 0 errores. `dotnet test`: **95/95 pasan**.
- Cero referencias a `api-contracts` fuera de la nota histórica de `document-ownership`.
- Cero referencias a `constitution`, `review report` y numeración de pipeline **en `temper-docs`**.
- Las dos skills nuevas están en los dos catálogos. Total: **62 skills**.

#### Encontrado y NO tocado

| Hallazgo | Por qué se dejó |
|---|---|
| **`temper-devops` referencia `the constitution` 3 veces**, una de ellas en su error handling | Pertenece al ítem de devops, que el usuario no eligió en esta ola. Ver el próximo ítem |
| `assets/config/README.md:32` y `analyst/functional-analysis:133` nombran la constitution | El de `functional-analysis` es una lista de *qué no leer*, así que un nombre muerto ahí es inocuo |

### DEU-09 — `temper-devops` no verifica nada al cerrar

> **IMPLEMENTADO — 2026-08-02.** Primer ítem fuera del backlog original: sale de los candidatos
> anotados al cerrar DEU-03.

#### El diagnóstico anotado era cierto pero se quedaba corto

Lo anotado era *"es el único de los cuatro agentes de implementación sin build gate ni verificación
de criterios"*. Verificado y cierto: entre la Fase 3 (generar los archivos) y el reporte no hay
ninguna sección de verificación.

**El agujero real es más grave que la ausencia del gate.** La Fase 4 emite
`Completion criterion met: [yes/no]` (`temper-devops.agent.md:308`) y el paso siguiente manda la task
a `pending-review` **sin mirar cuál de los dos fue**. Un `no` explícito llega a review como trabajo
terminado, y el orquestador se lo ofrece al usuario como listo. Los otros tres agentes tienen una
sección de verificación con procedimiento; devops tiene una línea de reporte sin nada detrás de ella.

#### La receta que traía el ítem no transfiere, y aplicarla habría creado un huérfano

El ítem venía con su solución escrita: la decisión 5 de MEJ-06 mandaba poner en cada `.agent.md`
*"sólo el comando concreto de su stack"*, y devops nunca lo recibió. **Esa receta asume un
compilador.** Devops produce `Dockerfile`, `docker-compose.yml`, workflows de Actions y
`.dockerignore`: `dotnet build` no lee ninguno de esos archivos. Darle el gate tal cual lo pedía el
ítem habría instalado un comando que pasa siempre y no prueba nada sobre lo que el agente escribió —
el mismo patrón de artefacto sin lector que venimos borrando desde DEU-02.

La letra del gate en `task-lifecycle:234` tampoco aplica: *"Build **the whole solution**, not just the
project your task touched"*. Devops no toca ningún proyecto.

#### Las decisiones

1. **El gate de devops valida los archivos que devops escribió, no la solución.** Es barato y
   sintáctico, no una construcción real:

   | Archivo | Comando |
   |---|---|
   | `docker-compose.yml` | `docker compose config` |
   | `.github/workflows/*.yml` | parse del YAML |
   | `Dockerfile` | — sólo el Completion Criterion |
   | `.dockerignore` | — sólo el Completion Criterion |

2. **El Dockerfile queda fuera del gate automático, a propósito.** Se evaluó `docker build --check`
   (validación estática, sin ejecutar pasos ni bajar imágenes) y se descartó: agrega dependencia de
   daemon a cambio de lint sobre el artefacto que el Completion Criterion ya cubre leyéndolo. `docker
   build` entero nunca estuvo en consideración — minutos, red y daemon, y falla por razones ajenas a
   la task.
3. **`Completion criterion met: no` no llega a `pending-review`.** Ésta es la mitad que cierra el
   agujero de verdad. Un criterio no cumplido deja la task `in-progress` con reporte honesto, igual
   que un build roto en backend.
4. **Si la herramienta no está, devops lo declara y sigue.** Sin `docker` CLI el reporte dice
   textualmente qué comando no corrió y qué quedó sin validar, y la task llega a `pending-review` con
   esa línea a la vista: el gate se degrada a información para el revisor humano, nunca a un no-op
   silencioso. Se descartó el "reporta y para" del backend porque bloquearía para siempre a un
   usuario sin Docker instalado — que es exactamente quien puede necesitar que un agente le escriba
   el Dockerfile.
5. **`the constitution` se reemplaza por `backend-config.md`** en las 3 referencias, una de ellas en
   el error handling. El huérfano ya lo tenía anotado DEU-03; su contexto real es el archivo que la
   propia Fase 1 de devops ya lee.

#### Lo que quedó deliberadamente afuera

**`Implements:` y `criterion-format`.** Devops no los nombra ni una vez (0 ocurrencias) y es el único
de los cuatro que no carga `criterion-format`, aunque el template de `temper-tasks.agent.md:327`
permita una task de categoría DevOps con criterios poblados. Decisión del usuario: **no entra**. Un
Dockerfile no implementa un criterio funcional de una user story, así que la asimetría describe un
caso que en la práctica no se da. Queda anotado, no cerrado.

#### Superficie — 3 archivos, contra el 1 estimado al decidir

| Archivo | Qué cambia |
|---|---|
| `assets/agents/temper-devops.agent.md` | El grueso: artifact gate, verificación del Completion Criterion, reporte, skills declaradas, `constitution` ×3 |
| `assets/skills/workflow/task-lifecycle/SKILL.md` | El gate está escrito asumiendo un compilador. Sin tocarlo, devops sigue leyendo *"dotnet build for .NET"* y arrastrando la obligación sin la instrucción — que es el defecto que este ítem cierra |
| `docs/skills.md:163` | Dice que devops tiene `none in current contract` en skills condicionales. Ya era falso antes de esta ola: carga `task-lifecycle` desde las Fases 2 y 4 |

`docs/agents.md` y `assets/docs/skills-catalog.md` se verificaron y **no se tocan**: ninguno de los dos
asocia workflow skills a agentes para nadie, así que la omisión de devops ahí es consistente, no un
defecto.

#### Verificación

- `grep -rn "constitution" assets/agents/` → **0 resultados**. Las dos referencias que quedan vivas
  son las inocuas que ya había anotado DEU-03 (`assets/config/README.md:32` y
  `analyst/functional-analysis:133`).
- `grep -rn "Completion criterion met"` fuera del md → sólo `temper-tester.agent.md:386`. **Nadie
  aguas abajo parsea ese formato**: FRIDAY no lee el reporte estructuralmente, así que cambiar las
  líneas del reporte de devops no rompe ningún consumidor.
- Fases renumeradas y sin huecos: 1, 2, 3, 4 (nueva, verificación), 5 (reporte).

#### Encontrado y NO tocado — el mismo agujero, más chico, en `temper-tester`

Salió de grepear el consumidor del formato viejo. **`temper-tester` deja pasar un criterio no
cumplido igual que devops**, aunque en su caso el daño es menor porque su Fase 5 sí bloquea con los
tests en rojo. Tres cosas, en el mismo archivo:

- Su Fase 6 emite `Completion criterion met: [yes/no]` y pasa a `pending-review` sin mirar cuál fue —
  idéntico a lo que este ítem acaba de cerrar en devops.
- La misma línea de reporte permite `Test results: failed` y llegar igual a review.
- Su Fase 5 paso 2 manda *reportar* un bug del código pero **no dice que la task quede
  `in-progress`**, así que el paso 3 puede leerse como que se sigue de largo.

No entra acá: este ítem era sobre devops y el usuario acotó el alcance a un archivo. Es el candidato
más barato que queda.

### MEJ-09 — replanteado: la visibilidad es una capacidad de FRIDAY, no un comando

> **IMPLEMENTADO — 2026-08-02.** Último ítem del backlog original. **Con esto no queda nada de
> OpenSpec sin adaptar** — ver la tabla de cobertura abajo.

#### El ítem se sostenía en la premisa y fallaba en la solución

*"`temper-ai status` muestra estado de instalación, no estado del trabajo"* — **cierto**.
`StatusCommand.cs` imprime versión del CLI, install root, source mode, channel, versión de assets y
la tabla de targets con sus paths. No abre `Plan/` ni `.temper/` en ninguna línea.

Pero la recomendación era el path A: `temper-ai work list` / `work show`. **Eso es la solución de
OpenSpec, que no tiene orquestador.** TemperAI sí lo tiene, y §8.4 ordena los recursos al revés:
eliminar por diseño > obligación en el contrato del agente > comando externo. La visibilidad no se
elimina por diseño —alguien tiene que responder la pregunta— así que cae en el segundo escalón, no en
el tercero.

El comando **no** quedaba descartado por el refinamiento de §8.4 (el test es *"qué se ve si el paso no
se corre"*, y no correr una lectura no deja ningún estado falso). Quedó descartado por redundante:
duplicaría en `src/` un cálculo que el orquestador ya puede hacer, sobre un CLI cuyo registro de
comandos ya está cuadruplicado.

#### Los dos hallazgos que el ítem no tenía

**FRIDAY ya tiene la autoridad y no tiene la instrucción.** `temper-friday.agent.md:92` clasifica
*"the user asks for explanation, **status**, guidance"* como Question que FRIDAY contesta directo, y
la routing table le prohíbe al analyst el caso *"only asks for orchestration status"* (`:126`). El
contrato ya dice **quién** responde. Pero las seis skills de FRIDAY son de delegación, state y
prompts: ninguna dice qué leer, qué contar ni en qué formato. **Es el mismo patrón de DEU-09** —
obligación sin instrucción, dos olas seguidas.

**El único resumen que existe está congelado.** `Plan/INDEX.md § Summary` cuenta tareas **por agente,
no por estado** (`temper-tasks.agent.md:298-306`), lo escribe `temper-tasks` una vez en Fase 4 y nadie
lo mantiene después: FRIDAY sólo toca la celda Status de una fila. No responde "¿cómo vamos?" hoy y
no lo iba a responder nunca.

#### Las decisiones

1. **Nueva skill `workflow/friday/work-status`** (`friday-work-status`), cargada a pedido. Sin
   comando de CLI, sin tocar `src/`.
2. **`Plan/INDEX.md` es la fuente de verdad del progreso; el state no.** Ésta es la decisión que
   sostiene todo lo demás — ver abajo.
3. **Sólo a pedido.** No abre sesión ni avisa por su cuenta. Si nadie pregunta no se pierde nada: no
   queda ningún estado falso, así que §8.4 no obliga a más, y un resumen no pedido en cada arranque
   es ruido.
4. **Un solo archivo alcanza.** `§ Pending changes` y `§ Pending reconciliation` viven en el propio
   `Plan/INDEX.md` (`spec-delta/SKILL.md:281-285`, `temper-tasks.agent.md:82`), no dispersos en los
   `STORY.md`. El equivalente a `openspec diff` sale gratis en el mismo reporte.
5. **Se reporta sólo lo que existe.** Sin secciones vacías ni "0 cambios pendientes".

#### La decisión 2, que es la que importa

El state **ya contiene** `total_tasks`, `completed_tasks[]` y `pending_tasks[]`
(`state-schema/SKILL.md:46-52`) — una copia parcial del INDEX, con `task_id`, categoría, agente,
estado y ubicación de cada task. Contar desde ahí era lo más barato y es **lo que no hay que hacer**:

- `Plan/INDEX.md` es lo que cada agente actualiza en cada transición de estado; la columna Status es
  canónica por `workflow/task-lifecycle`.
- Los arrays del state son un caché de la sesión. Nada garantiza que estén al día — el usuario
  aprueba una task y FRIDAY mueve la celda del INDEX, no necesariamente el array.

Así que la skill **cuenta desde `INDEX.md`** y usa el state sólo para lo que el INDEX no sabe: el
ciclo activo, el bloqueo y la próxima acción. Es la misma razón por la que se descartó el path "los
dos" en la charla — dos lectores del mismo dato divergen — aplicada acá adentro.

#### Cobertura de OpenSpec, cerrada

| OpenSpec | En TemperAI | Cómo |
|---|---|---|
| `openspec list` / `show` | **MEJ-09** | Esta skill |
| `openspec diff` | **MEJ-03** | Resuelto por diseño: el delta pendiente ya es un archivo legible en `INDEX.md § Pending changes` |
| `openspec validate --strict` | **MEJ-01** | Descartado a propósito: eliminar la clase de error por diseño en vez de detectarla |
| `openspec archive` | **MEJ-03 / MEJ-04** | `HISTORY.md` y el gate atómico de aplicación |
| `openspec view` (dashboard) | — | Path C del ítem, descartado por esfuerzo/beneficio |
| `/opsx:explore` | **MEJ-07** | Descartado entero; lo reemplazó MEJ-10 |

#### Superficie — 4 archivos

| Archivo | Qué cambia |
|---|---|
| `assets/skills/workflow/friday/work-status/SKILL.md` | Nueva |
| `assets/agents/temper-friday.agent.md` | Una línea en `## Skill Loading Policy` |
| `assets/docs/skills-catalog.md` | Fila nueva en el bloque `friday-*` |
| `docs/skills.md` | Fila nueva en la tabla de skills de FRIDAY. La `:156` dice *"all `friday-*` skills"* y no cambia |

`docs/friday-workflow.md` se verificó y **no se toca**: nombra `friday-discovery-communication` una
vez, en contexto de la fase de discovery, y no lista las skills de FRIDAY.

#### Encontrado y NO tocado

**`total_tasks`, `completed_tasks[]` y `pending_tasks[]` duplican `Plan/INDEX.md` en el state.** La
decisión 2 los deja fuera del camino de lectura, lo que los acerca a `request_summary`: campos que
FRIDAY está obligado a escribir y que nadie usa para decidir nada. No se tocan acá porque DEU-04 ya
recortó el state una vez y sacar tres arrays es su propio ítem, con su propia verificación de quién
los escribe.

### Próximo ítem

**Nada decidido.**

**El backlog original está cerrado entero.** Las nueve deudas y todas las mejoras menos MEJ-07
—descartado— están implementadas, y con MEJ-09 **no queda nada de OpenSpec sin adaptar** (ver su
tabla de cobertura). **De acá en adelante los ítems salen de esta lista, no del backlog.**

Los candidatos, en orden de lo verificado:

- **`temper-tester` deja pasar un criterio no cumplido**, el mismo agujero que DEU-09 cerró en
  devops, más chico porque su Fase 5 sí bloquea con los tests en rojo. Su Fase 6 emite
  `Completion criterion met: [yes/no]` y pasa a `pending-review` sin mirar cuál fue; la misma línea
  admite `Test results: failed`; y su Fase 5 paso 2 manda reportar un bug del código sin decir que la
  task queda `in-progress`. **Verificado en la ola de DEU-09, es el más barato que queda.**
- **El registro de comandos del CLI está cuadruplicado, no triplicado, y ya tiene un bug visible.**
  Verificado en la ola de MEJ-09: `Program.cs:97-146` registra 9 comandos, `Program.cs:171-179` es el
  menú por defecto con 7, `MenuCommand.cs:19-24` es un segundo menú con 5, y `MenuCommand.cs:88-102`
  re-registra esos 5 en un `CommandApp` aparte. **`temper-ai` y `temper-ai menu` muestran menús
  distintos hoy** — el segundo no ofrece `doctor` ni `uninstall`. Es el único candidato que toca
  `src/`; tiene pinta de que `MenuCommand.cs` (137 líneas) se borra entero y `menu` pasa a llamar al
  `RunMenu` que ya existe.
- **`request_summary` sin lector** — verificado en la ola de MEJ-09: aparece sólo en
  `state-schema/SKILL.md`, definido (`:19`) y declarado obligatorio (`:111`). Ningún skill lo lee.
- **Los tres arrays de tasks del state** (`total_tasks`, `completed_tasks[]`, `pending_tasks[]`)
  duplican `Plan/INDEX.md`. MEJ-09 los dejó explícitamente fuera del camino de lectura, lo que los
  deja en la misma situación que `request_summary`.
- **`question_origin`: el diagnóstico anotado por DEU-04 es falso.** No es un huérfano —
  `architect-communication:136` decide con él si retoma el loop del architect. El ítem real es que
  duplica `active_cycle.agent` y el schema valida a mano que coincidan (`state-schema:255`), con tres
  skills `*-communication` escribiéndolo.
- **`temper-devops` no nombra `Implements:` ni carga `criterion-format`**, el único de los cuatro.
  Decisión del usuario en DEU-09: **no entra**, un Dockerfile no implementa un criterio funcional.
  Anotado, no abierto.
- **`devops/ci-cd` es una skill huérfana.** Decisión del usuario: **se deja como está, no volver a
  proponer borrarla.**

### DEU-06 — `assets/commands/` eliminado

> **IMPLEMENTADO — 2026-08-01.** Detectado de paso al cerrar MEJ-07.

Los tres comandos (`temper-init`, `temper-status`, `temper-next`) estaban escritos sobre
`.temper/orchestrator-state.md` y un agente `temper-orchestrator` — **ninguno de los dos existe**—,
con una numeración de fases que no es la actual.

Pero el hallazgo real es más fuerte que "están desactualizados": **`AgentTargets.cs` define sólo
`SkillsPath` y `AgentsPath`. No existe `CommandsPath`.** El instalador nunca los desplegó a ningún
lado; viajaban embebidos en el binario y no llegaban al usuario. Decisión del usuario: se descartan
por completo.

Borrar la carpeta alcanzó: el `.csproj` embebe `assets/**/*` por glob sin enumerar nada (mismo caso
que DEU-01), `src/` no los referencia y el `README.md` no los nombra — su sección "CLI commands"
documenta los comandos del CLI (`temper-ai install`, `doctor`, `update`), que son otra cosa y no se
tocan.

### Ítems que hay que replantear antes de tocarlos

**Ya no queda ninguno.** Los tres que estaban acá se cerraron:

- **MEJ-05** se cerró por el path C, sin CLI de por medio.
- **MEJ-09** se replanteó y se implementó: la premisa era cierta, la solución (comandos de CLI) era la
  de OpenSpec y no la de TemperAI. Ver su sección arriba.
- **MEJ-02** no tiene nada abierto. Esta entrada decía que quedaban *"la propuesta previa y el change
  como work item con tasks propias"*, y **ya era falsa**: la propuesta previa se cerró por
  innecesaria y el change con tasks propias resultó ser el trabajo de reconciliación, hecho en su ola
  (§0 y §6, MEJ-02, ya lo decían — esta entrada quedó sin actualizar).

---

## Índice

0. [**Punto de retome**](#0-punto-de-retome) ← empezar acá
1. [Contexto y objetivo](#1-contexto-y-objetivo)
2. [Inventario de TemperAI](#2-inventario-de-temperai)
3. [Qué es OpenSpec](#3-qué-es-openspec)
4. [Comparativa por dimensión](#4-comparativa-por-dimensión)
5. [Diagnóstico: los 3 gaps estructurales](#5-diagnóstico-los-3-gaps-estructurales)
6. [Backlog de mejoras (MEJ-01…MEJ-09)](#6-backlog-de-mejoras)
7. [Deuda interna detectada (DEU-01…DEU-08)](#7-deuda-interna-detectada)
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

> **Cerrado por MEJ-06 (2026-08-01), y el enunciado de arriba era incorrecto.** El tester sí corría
> `dotnet test`, y casi todos los agentes tenían `bash: allow` sin usarlo. El problema real era que la
> capacidad vivía en agentes sin obligación y la obligación en agentes sin capacidad. Hoy el agente
> que escribe el código buildea la solución antes de reportar. Ver §0 MEJ-06.
> **Queda abierto sólo `temper-review`**, que sigue auditando por lectura y pidiéndole el build al
> usuario — pendiente de decidir si sigue en el flujo.

**Mejoras asociadas:** MEJ-06 *(implementado)*.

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

> ⚠️ **Este ítem encogió y después se partió en tres. Los paths A/B/C de arriba están obsoletos —
> quedan como registro del razonamiento original, no como opciones.** MEJ-03 resolvió *dónde vive el
> delta* y descartó la carpeta central de A y C. De lo que quedaba: la **propuesta previa** se cerró
> por innecesaria, **el change con tasks propias** resultó ser el trabajo de reconciliación (hecho), y
> **`Bugs/`/`Refactors/` de primera clase** está **hecho**. Ver §0.

**Esfuerzo:** L → **M** tras MEJ-03 · **Impacto:** Alto · **Riesgo:** Medio
**Depende de:** MEJ-01 (los changes deben nacer ya con slugs descriptivos, no con `CHG-001`) y ahora **MEJ-03**, que invirtió el orden original.

**Decisiones abiertas — las tres cerradas:**
- ~~¿Un change puede tocar varias user stories?~~ → **Sí**, y se aprueban como una unidad en un solo gate (§03.4).
- ~~¿Qué agente genera el `proposal.md`?~~ → **Ninguno**: no hay `proposal.md`. Ver §0.
- ~~¿Los changes requieren PRD?~~ → **No**, parten de las stories existentes. La detección de Fase 4 es "el artefacto ya existe en `Plan/`".

**Criterio de aceptación:** se puede pedir *"agregar campo X al producto"* sobre un proyecto ya construido y el pipeline produce un change autocontenido sin regenerar el PRD entero.

---

### MEJ-03 — Delta de especificación (`ADDED` / `MODIFIED` / `REMOVED`)

> **ESTADO: IMPLEMENTADO — 2026-07-31.** Las decisiones de §03.2 a §03.7 están cerradas y ninguna se
> movió al ejecutarlas. Ver §0 para las decisiones que sí se agregaron durante la implementación.

**Problema.** GAP-A. Hoy modificar una story implica reescribirla completa, perdiendo el registro de qué cambió y por qué. Y no hay ningún mecanismo que relacione un cambio de spec con las tasks que ya la implementaron: una task queda en `done` con código que ya no cumple, y nada lo señala.

**Referencia OpenSpec.** Delta specs con secciones `## ADDED Requirements`, `## MODIFIED Requirements`, `## REMOVED Requirements`, mergeadas en `openspec/specs/` al archivar.

---

#### 03.1 — Qué cambió respecto del planteo original

El ítem se escribió antes del refactor feature-centric (`dac1b34`) y antes de MEJ-01. Tres de sus supuestos ya no valen:

1. **Dos de las tres "decisiones abiertas" estaban resueltas de hecho.** Los AC ya se emiten en Given/When/Then (`spec-generator/SKILL.md:166`), así que la pregunta sobre el formato `WHEN/THEN` no existía. Y la validación del delta contra la story destino quedó cubierta por la lectura defensiva de MEJ-01.
2. **El bloqueante real no estaba identificado.** El path B recomendaba `AC-MODIFIED` / `AC-REMOVED`, pero **los AC son bullets anónimos**: no tienen identidad, así que no hay a qué apuntar. `ADDED` funcionaba; los otros dos no. Darle identidad al criterio es la precondición de todo el ítem.
3. **MEJ-02 encogió y dejó de ser precondición.** El refactor ya dio hogar al cambio (`Plan/Features/<f>/User-Stories/`) y `bug`/`refactor` ya son work item types reales (`state-schema/SKILL.md:41`). MEJ-03 absorbe la parte de MEJ-02 que necesita —dónde vive el delta— y se implementa primero. Ver §8.3.

**Decisión menor tomada por default:** no se adopta RFC 2119. El lenguaje de los criterios sigue siendo funcional y explícitamente antitécnico, coherente con las reglas de tolerancia cero de `spec-generator`. Un "must" en un enunciado es castellano/inglés normal, no una palabra clave normativa.

---

#### 03.2 — Por qué TemperAI puede aplicar el delta antes de implementar

Es la divergencia central respecto de OpenSpec y conviene dejarla escrita, porque simplifica todo el resto.

En OpenSpec, `specs/` afirma ser **as-built**. Por eso no puede absorber el delta antes de que el código exista: quedaría describiendo comportamiento inexistente. Su change folder tiene que sobrevivir a la implementación, y de ahí el `archive` al final del ciclo.

En TemperAI el `STORY.md` **nunca afirmó ser as-built**. Nace con `Status: pending` y las tasks se derivan de él: es un artefacto de plan desde el día uno, y lo construido se sabe por el status de las tasks. Aplicar el delta apenas se aprueba es entonces coherente con la semántica que el artefacto ya tenía.

**Consecuencia:** el delta es un artefacto de *propuesta*, no de *seguimiento*. Vive sólo entre "se propuso" y "se aprobó", y después se borra. No hace falta el modelo de dos fases ni la carpeta de archivo de OpenSpec.

---

#### 03.3 — El criterio como objeto de primera clase (paths A1 + B4)

**Problema que resuelve.** El `STORY.md` de hoy tiene cuatro secciones paralelas y semánticamente solapadas — `Acceptance Criteria`, `Business Rules`, `Edge Cases`, `Error Cases`. El mismo hecho aparece hasta tres veces (el ejemplo del propio skill repite el límite de 100 caracteres como Business Rule y como dos Edge Cases). Con cuatro secciones, un delta o emite tres cambios coordinados o deja tres secciones desincronizadas.

**Solución.** Una sola sección con **dos niveles**: el criterio (enunciado declarativo, con ID) y los escenarios que lo verifican (etiquetados por tipo).

```markdown
## Acceptance Criteria

### Criterion: register-product-with-valid-data

A product with a valid name and price can be registered, and the system confirms the registration.

- [ ] **Happy** — Given a valid name and price, when the user registers the product, then the system confirms the registration
- [ ] **Edge** — Given a name of exactly 100 characters, when the user registers the product, then it is accepted

### Criterion: product-name-must-be-unique

A product name must be unique in the system.

- [ ] **Error** — Given a product named "Widget" exists, when the user registers another "Widget", then the operation is rejected with a clear message
```

Mapeo desde el formato actual:

| Sección de hoy | Dónde queda |
|---|---|
| `Business Rules` | El **enunciado** del criterio (la línea bajo el header) |
| `Acceptance Criteria` | Escenario `**Happy**` |
| `Edge Cases` | Escenario `**Edge**` |
| `Error Cases` | Escenario `**Error**` |

**Por qué esta forma y no las alternativas:**

- **Contra aplanar todo a bullets con slug (A2+B1):** el enunciado de la regla ("el nombre no puede exceder 100 caracteres") desaparecería como afirmación y quedaría sólo *inferible* desde dos ejemplos de frontera. `temper-backend`, que escribe esa validación, pasaría de leer la regla a deducirla. Es un retroceso concreto, no cosmético.
- **Contra dejar las cuatro secciones con IDs cada una (B3):** no elimina el solapamiento, lo formaliza y obliga a mantenerlo a mano.
- **A favor, y decisivo para que el agente pueda aplicar el delta con seguridad:** un criterio nombrado con cuerpo convierte el `MODIFIED` en un **reemplazo de bloque por clave** — una operación mecánica, con un resultado único y verificable. Con bullets anónimos el agente tendría que decidir qué línea corresponde a cuál, que es exactamente donde un LLM improvisa. El formato no está para habilitar un CLI (ver §03.4bis): está para que al agente no le quede margen de interpretación.

**Reglas de identificador (extensión de MEJ-01):**

1. El ID del criterio es un **slug kebab-case descriptivo**, sin números, igual que features, stories y tasks.
2. **Excepción explícita a MEJ-01: la unicidad es local a la story, no global.** El criterio es un ítem inline, no un work item con carpeta propia; exigir unicidad global forzaría nombres artificialmente largos sin ganancia. Esta excepción es deliberada y no debe leerse como inconsistencia.
3. Una colisión dentro de la misma story sigue significando que el nombre es poco preciso, no que haga falta un sufijo.

---

#### 03.4 — El delta: ubicación, alcance y ciclo de vida

**Regla de ubicación — auto-similar.** No hay árbol paralelo ni carpeta central permanente. El delta vive en un `Changes/` **al nivel del artefacto cuyos hijos cambian**:

| Qué cambia | Dónde va el delta |
|---|---|
| Criterios de una story | `Plan/Features/<f>/User-Stories/<s>/Changes/DELTA.md` |
| Stories de una feature (se agrega, se quita, se mueve) | `Plan/Features/<f>/Changes/DELTA.md` |
| Features del proyecto | `Plan/Changes/DELTA.md` |

```text
Plan/
  INDEX.md
  Features/
    inventory-management/
      FEATURE.md
      Changes/                    ← sólo si se agregan/quitan stories de esta feature
        DELTA.md
      User-Stories/
        register-new-product/
          STORY.md
          HISTORY.md              ← sólo si ya se aplicó algún cambio
          Changes/                ← sólo si hay un cambio de criterios en vuelo
            DELTA.md
          Backend/ Frontend/ Testing/ DevOps/
```

Ninguna de estas carpetas existe en un proyecto sin cambios en vuelo. **Se descartó** una carpeta `Plan/Changes/<change-id>/` central que espejara `Features/`: duplica estructura y aleja el delta de lo que modifica. La ventaja del modelo local es que abrir la story alcanza para saber si tiene algo pendiente.

**Atomicidad — se escribe por lugar, se aprueba por cambio.** Un cambio que toca tres stories produce tres `DELTA.md`. Para que no se pueda aprobar dos de tres, cada delta declara a qué cambio pertenece, y `Plan/INDEX.md` gana una sección temporal:

```markdown
## Pending changes

### product-discounts
Adds optional per-product discounts and removes order-level discounts.

| Delta | Target |
|---|---|
| Plan/Features/inventory-management/User-Stories/register-new-product/Changes/DELTA.md | criteria |
| Plan/Features/order-checkout/User-Stories/apply-discount/Changes/DELTA.md | criteria |
| Plan/Features/order-checkout/Changes/DELTA.md | stories |
```

FRIDAY presenta **todos los deltas del cambio en un solo gate**. Se aplican todos o ninguno. La sección se borra al aplicar.

> El registro va en `INDEX.md` y no en `friday-state.json` a propósito: `INDEX.md` ya es el registro global contra el que todo se autoverifica desde MEJ-01, es legible por un humano, y sobrevive a que se pierda el archivo de estado.

**Formato del `DELTA.md`:**

```markdown
# Delta: product-discounts

**Change:** product-discounts
**Target:** inventory-management / register-new-product
**Status:** proposed

---

## ADDED Criteria

### Criterion: product-carries-optional-discount

A product may carry an optional percentage discount.

- [ ] **Happy** — Given a product with no discount, when the user sets a discount of 10%, then the product shows the discounted price
- [ ] **Edge** — Given a discount of exactly 0%, when the user saves, then it is accepted and no discount is shown

## MODIFIED Criteria

### Criterion: product-name-must-be-unique

A product name must be unique **within its category**.

- [ ] **Error** — Given "Widget" exists in category "Tools", when the user registers "Widget" in "Parts", then the registration is accepted

> **Was:** unique across the entire system.
> **Why:** two departments legitimately sell items with the same name.

## REMOVED Criteria

### Criterion: single-discount-per-order

> **Why:** superseded by product-level discounts.

---

## Affected tasks

_Derived from the criteria above via `Implements:`. Never authored by hand._

| Task | Criterion | Status |
|---|---|---|
| create-product-entity | product-name-must-be-unique | done → **stale** |
| apply-order-discount | single-discount-per-order | done → **obsolete** |
```

Tres propiedades del formato:

1. **`MODIFIED` lleva el criterio nuevo completo**, no un parche. Se matchea por slug y se reemplaza el bloque entero → merge determinista.
2. **`> Was:` / `> Why:`** es lo que hoy el Delta Analysis Report muestra en pantalla y descarta. Acá queda escrito y sobrevive al borrado (§03.5).
3. **La tabla de tasks es derivada, no escrita a mano** — requisito de §8.4.

**Ciclo de vida:**

```text
1. El usuario pide un cambio
2. temper-analyst ubica el/los target y escribe Changes/DELTA.md en cada nivel
3. Registra el cambio en Plan/INDEX.md § Pending changes
4. ── GATE ── FRIDAY presenta todos los deltas del cambio juntos
5. Aprobado → se aplican: STORY.md / FEATURE.md actualizados, HISTORY.md anotado,
              tasks marcadas stale/obsolete, tasks nuevas generadas
6. Se borran los Changes/ y la sección § Pending changes
7. Implementación: los agentes leen STORY.md + task. El delta ya no existe.
```

**El delta nunca llega a implementación.** Lo escribe `temper-analyst`, lo presenta FRIDAY, y muere en el paso 6. Ningún agente de implementación lo lee jamás; trabajan siempre contra el `STORY.md` ya actualizado y su task.

---

#### 03.4bis — Regla dura: el delta lo aplica un agente, nunca un comando

> **El paso 5 del ciclo lo ejecuta `temper-analyst` como parte del mismo turno en que el usuario aprueba. No existe —ni va a existir— un `temper-ai apply` que el usuario tenga que correr después.**

No es una preferencia de implementación, es una condición de corrección del ítem entero.

Un comando externo agrega un paso que **el usuario se puede olvidar de correr**. Y el estado que deja ese olvido es el peor posible: el usuario ya aprobó el cambio, cree que está aplicado, y el sistema quedó con la spec vieja en `STORY.md`, las tasks todavía en `done`, y un `Changes/` huérfano que nadie va a volver a mirar. Los agentes de implementación seguirían trabajando contra la spec vieja sin que nada lo señale — que es **exactamente el GAP-A que MEJ-03 vino a cerrar**. Un mecanismo salteable convierte el ítem en su propio problema.

Aplica también a las variantes: nada de "el CLI mergea y el LLM verifica", nada de "opcionalmente se puede correr a mano". La aprobación y la aplicación son **un solo acto atómico** en el turno del agente. Si la aplicación falla, el agente reporta y deja el `Changes/` intacto — nunca un estado a medias.

Esto es §8.4 llevado a su forma más fuerte: acá el comando externo no es el último recurso, está **descartado**.

---

#### 03.5 — Historial: archivo aparte, referenciado, no leído

El `DELTA.md` se borra al aplicarse — un diff ya aplicado es ruido. Pero el `> Why:` responde *"¿por qué el sistema es así?"* seis meses después, y no se puede confiar en que quede en git (nada garantiza un commit entre proponer y aplicar).

**El historial vive en un archivo separado, al nivel del artefacto que cambió** — misma regla auto-similar que `Changes/`:

| Artefacto | Su historial |
|---|---|
| `.../User-Stories/<s>/STORY.md` | `.../User-Stories/<s>/HISTORY.md` |
| `.../Features/<f>/FEATURE.md` | `.../Features/<f>/HISTORY.md` |
| `Plan/INDEX.md` | `Plan/HISTORY.md` |

**Separado y no dentro del `STORY.md`** por costo de contexto: el *por qué* se consulta una vez cada seis meses, pero embebido se paga en cada task. Ningún `HISTORY.md` existe hasta que se aplica el primer cambio.

La referencia en el artefacto:

```markdown
**History:** ./HISTORY.md — _rationale only. Not an implementation input; do not read unless asked._
```

**La prohibición viaja en la propia línea de referencia, no sólo en el contrato.** Un LLM que lee un archivo con una referencia a otro lo abre por defecto; sin la advertencia in-band, `temper-backend` leería el historial en cada task y el ahorro desaparecería. La redundancia con `task-lifecycle` es deliberada: la instrucción tiene que estar donde el agente la encuentra, no sólo en una skill que quizás no cargó.

Formato, más nuevo arriba:

```markdown
# History — register-new-product

## 2026-08-14 · product-discounts

**Modified** `product-name-must-be-unique`
> Was: unique across the entire system.
> Why: two departments legitimately sell items with the same name.

**Removed** `single-discount-per-order`
> Why: superseded by product-level discounts.
```

Sólo el *por qué*. Las tasks afectadas no se registran: es ruido operativo, no fundamento.

---

#### 03.6 — Trazabilidad criterio ↔ task, y los estados `stale` / `obsolete`

Sin esto, MEJ-03 sería sólo un formato de documento: el problema de fondo —tasks en `done` implementando una spec vieja— seguiría igual.

**La task declara qué criterios implementa y deja de copiarlos.** Hoy la task reescribe los AC en su propia sección (`temper-tasks.agent.md:293`), sin vínculo con la story:

```markdown
# create-product-entity: Create Product entity

**Story:** register-new-product
**Implements:** product-name-must-be-unique, register-product-with-valid-data
**Status:** pending
```

Una sola fuente de verdad. La deriva entre task y story **deja de ser posible por construcción**, que es §8.4 aplicado al caso. Es viable porque los agentes de implementación ya leen story y task.

**Resolución al aplicar el delta:**

| En el delta | Estado de la task | Resultado |
|---|---|---|
| Criterio **ADDED** | — | `temper-tasks` genera las tasks nuevas |
| Criterio **MODIFIED** | `done` / `pending-review` / `in-progress` | → `stale` (hay código que ya no cumple) |
| Criterio **MODIFIED** | `pending` | se reescribe la task, sin estado nuevo — no hay código todavía |
| Criterio **REMOVED** | `done` / `pending-review` | → `obsolete` (hay código que implementa algo que ya no se pide) |
| Criterio **REMOVED** | `pending` | se elimina la task |

```text
pending → in-progress → pending-review → done
                                          ↓ (cambió un criterio que implementa)
                                        stale → in-progress
                                          ↓ (se eliminó un criterio que implementa)
                                        obsolete → decisión del usuario
```

`stale` y `obsolete` son estados distintos a propósito: `stale` significa *"re-implementá para que coincida"*; `obsolete` significa *"hay que decidir si se borra el código"*. Lo segundo **no se resuelve solo** — FRIDAY lo lleva al usuario. Borrar código automáticamente porque un criterio desapareció es exactamente lo que este diseño evita.

**Cambio al contrato de lectura defensiva.** `task-lifecycle/SKILL.md` pasa de *"el archivo de task es la única fuente de scope"* a *"la task más los criterios que declara"*, y la lista de condiciones de parada gana una: **si un slug de `Implements:` no existe en el `STORY.md`, parar y reportar** — nunca deducirlo. Eso además detecta gratis un delta mal aplicado.

---

#### 03.7 — Arquitectura de skills

**Principio.** Nada de esto va en un `.agent.md`. El agente sólo tiene que saber **cuándo** cargar la skill; el **cómo** vive encapsulado. Es el patrón que el repo ya usa: el `.agent.md` es la máquina de estados y la routing table, y cada skill contiene el workflow completo de su fase (`temper-analyst.agent.md:360` — *"The feature-decomposition skill defines the entire Phase 2 workflow"*).

Un agente que nunca recibe un pedido de cambio no debe pagar un solo token por saber qué es un delta.

##### Las tres skills nuevas

| Skill | Tamaño real | Qué encapsula | Quién la carga |
|---|---|---|---|
| `workflow/criterion-format` | 159 líneas | **Sólo el formato.** Qué es un `### Criterion:`, su enunciado, los escenarios `Happy`/`Edge`/`Error`, las reglas de ID (slug, unicidad local), y cómo *leer* un criterio | `temper-analyst`, `temper-tasks`, `temper-tester` — 5 puntos de consumo |
| `workflow/analyst/spec-delta` | 245 líneas | **Proponer.** Localizar los targets, elegir el nivel (story / feature / proyecto), escribir el `DELTA.md`, registrar en `INDEX.md § Pending changes`, formato del reporte de aprobación, atomicidad entre varios deltas | `temper-analyst` |
| `workflow/analyst/spec-delta-apply` | 266 líneas | **Aplicar.** El merge por clave, escribir `HISTORY.md`, resolver tasks a `stale`/`obsolete`, borrar `Changes/` y la sección de `INDEX.md`, la autoverificación, y qué hacer si algo falla | `temper-analyst` |

##### Por qué `criterion-format` va separada y no dentro de `spec-generator`

El formato del criterio tiene **cinco consumidores**: `spec-generator` (escribe stories nuevas), `spec-delta` (escribe bloques `MODIFIED` en el mismo formato), `spec-delta-apply` (matchea por slug), `temper-tasks` (lee criterios para emitir `Implements:`) y `temper-tester` (lee las etiquetas `Happy`/`Edge`/`Error`).

Duplicarlo en cinco lugares es exactamente la clase de deriva que este ítem existe para eliminar. Y si viviera dentro de `spec-generator`, `temper-tasks` tendría que cargar 400 líneas de workflow de generación de stories para averiguar cómo se llama un campo.

Ubicación: `workflow/criterion-format/`, al lado de `workflow/task-lifecycle/` — que es el precedente de skill transversal a varios agentes, fuera de las familias por agente (`analyst/`, `friday/`, `architect/`, `discovery/`).

##### Por qué `spec-delta` y `spec-delta-apply` van separadas

**Porque las separa un gate de usuario.** Proponer y aplicar ocurren en turnos distintos: el turno 1 escribe los deltas y para; el turno 2 llega después de que el usuario aprobó. Cargar el procedimiento de merge mientras se redacta la propuesta es peso muerto, y al revés también.

Además, §03.4bis convierte la aplicación en una **condición de corrección**, no en un paso más. Un procedimiento con ese peso merece su propia skill autocontenida y su propia autoverificación, no una sección enterrada al final de una skill más grande donde el agente puede quedarse sin atención justo ahí.

##### Skills existentes que se modifican

| Skill | Qué cambia |
|---|---|
| `spec-generator/SKILL.md` | Las secciones que definían `Acceptance Criteria` / `Business Rules` / `Edge Cases` / `Error Cases` se reemplazan por una referencia a `workflow/criterion-format` más una guía de *cómo agrupar reglas en criterios* |

> **Nota, contra lo que este documento afirmaba antes:** `spec-generator` **no se achicó** — quedó en 406 líneas contra 403. Lo que se ahorró delegando el formato se gastó en la guía de agrupación, que es contenido nuevo y necesario: mapear reglas del PRD a criterios es la decisión difícil de la fase, y antes no estaba escrita en ningún lado porque las cuatro secciones planas no la requerían. La ganancia de la delegación no es tamaño, es **una sola definición del formato para cinco consumidores**.

##### Routing: lo único que se agrega al `.agent.md`

`temper-analyst` gana dos filas en su tabla de fases, y nada más:

| Situación detectada | Fase | Skills a cargar |
|---|---|---|
| El target ya existe en `Plan/` y el pedido lo modifica | `phase-4-change-proposal` | `workflow/analyst/spec-delta` + `workflow/criterion-format` |
| Hay un cambio aprobado sin aplicar | `phase-5-change-application` | `workflow/analyst/spec-delta-apply` + `workflow/criterion-format` |

Las fases 4 y 5 **no son continuación de la secuencia greenfield**: son la entrada de evolución, alcanzable en cualquier momento después de la fase 3. La regla de detección es una sola línea — *si el artefacto que el pedido toca ya existe en `Plan/`, es un cambio, no una generación*.

---

#### 03.8 — Superficie de cambio

| Archivo | Qué cambia |
|---|---|
| 🆕 `assets/skills/workflow/criterion-format/SKILL.md` | Nueva. El formato del criterio, única fuente de verdad |
| 🆕 `assets/skills/workflow/analyst/spec-delta/SKILL.md` | Nueva. Proponer el cambio |
| 🆕 `assets/skills/workflow/analyst/spec-delta-apply/SKILL.md` | Nueva. Aplicarlo |
| `assets/skills/spec-generator/SKILL.md` | Delega el formato de criterio a la skill nueva; `STORY.md` gana la línea `**History:**`. Queda más chica |
| `assets/agents/temper-analyst.agent.md` | Sólo routing: dos filas de fase nuevas y la regla de detección |
| `assets/agents/temper-tasks.agent.md` | La task declara `Implements:` y deja de copiar los AC; carga `workflow/criterion-format` |
| `assets/skills/setup-tasks/SKILL.md` | `Implements: none` — la task de SETUP **conserva** sus reglas inline (ver nota abajo) |
| `assets/skills/workflow/task-lifecycle/SKILL.md` | Estados `stale` y `obsolete`; lectura defensiva extendida a los criterios; prohibición de leer `HISTORY.md` |
| `assets/skills/feature-decomposition/SKILL.md` | `FEATURE.md` gana `**History:**` |
| `assets/skills/workflow/analyst/report-formats/SKILL.md` | El Delta Analysis Report de PRD se alinea con el formato del delta |
| `assets/skills/workflow/friday/analyst-communication/SKILL.md` | Cómo FRIDAY detecta un pedido de cambio y delega las fases 4 y 5; el gate de aprobación |
| `assets/skills/workflow/friday/state-schema/SKILL.md` | `phase-4-change-proposal` / `phase-5-change-application`; estados `stale`/`obsolete` en `pending_tasks[]` |
| `assets/skills/workflow/friday/implementation-delegation/SKILL.md` | Cómo se delega una task `stale`; qué hacer con una `obsolete` |
| `assets/agents/temper-tester.agent.md` | Carga `workflow/criterion-format`; las etiquetas reemplazan las secciones que leía |
| `assets/agents/temper-friday.agent.md` | Routing de entrada: las cinco fases del analyst, la regla de que aprobar y aplicar son un turno, y el prerequisito sobre implementación |
| `assets/agents/temper-review.agent.md` | Matriz de trazabilidad por escenario (`Criterion` + `Happy`/`Edge`/`Error`); se elimina la tabla de `Edge cases` |

**16 archivos, 3 de ellos nuevos.** Es mayor que MEJ-01 (18 archivos pero casi todos de una línea). El costo real está concentrado en `spec-generator` y `temper-tasks`, que cambian de formato; el resto son referencias y routing.

> **El archivo 15 no estaba en la estimación.** Las tres skills de FRIDAY definen *cómo* se maneja un
> cambio, pero ninguna dice *cuándo cargarlas* — eso vive en `temper-friday.agent.md`, que enumeraba
> tres fases del analyst. Sin esas líneas, el circuito quedaba escrito y muerto: FRIDAY no tenía por
> dónde entrar. Es el mismo patrón que en `temper-analyst.agent.md` — en el `.agent.md` sólo entra
> el routing, pero **tiene que entrar**.

> **Excepción detectada al implementar: `Implements:` sólo aplica a tasks de user story.** Las tasks
> de `setup`, `bug` y `refactor` no cuelgan de ninguna story, así que no tienen criterios que
> declarar: llevan `Implements: none` y **conservan sus reglas inline**, porque no hay ningún otro
> lugar donde puedan vivir. Sin esta excepción, la lectura defensiva de `task-lifecycle` —que exige
> `Implements:` resoluble— haría fallar el readiness de toda task de SETUP.

> **Nota de presupuesto (medida, no estimada).** Un pedido de cambio carga 404 líneas de skill (`spec-delta` 245 + `criterion-format` 159), contra las 565 que costaría regenerar la story entera (`spec-generator` 406 + `criterion-format` 159). El turno de aplicación carga 425 (`spec-delta-apply` 266 + 159). Un agente que trabaja en greenfield no carga ninguna de las tres skills de cambio.

---

#### 03.9 — Criterio de aceptación

Sobre un proyecto ya construido, pedir *"el nombre del producto ahora debe ser único por categoría, no global"* produce:

1. Un `DELTA.md` en la story afectada con el criterio modificado completo y su `Why`.
2. Una entrada en `Plan/INDEX.md § Pending changes`.
3. Un gate donde el usuario ve exactamente qué cambia y qué tasks quedan afectadas, antes de que se toque nada.
4. Al aprobar: `STORY.md` actualizado, `HISTORY.md` con una línea, las tasks que implementaban ese criterio en `stale`, y el `Changes/` borrado.
5. Los agentes de implementación reciben la story nueva y no ven rastro del delta.

---

#### 03.10 — Qué NO resuelve

- **La formalización de la aplicación como contrato auditable.** Acá el delta se aplica dentro del flujo del analyst (§03.4bis). Convertir eso en un procedimiento escrito paso a paso, con autoverificación del resultado, es **MEJ-04** — que queda reducido a eso, porque el *cuándo* y el *quién* ya están decididos.
- **Cambios hechos a mano fuera del pipeline.** Si alguien edita el código sin pasar por un delta, la story queda desactualizada y nada lo detecta. Es el `sync` inverso — MEJ-04 path D, explícitamente fuera de v1.
- **La propuesta previa al delta** (el *por qué* a nivel de cambio, no de criterio) y el concepto de change como work item con tasks propias: sigue siendo **MEJ-02**, ahora reducido.

---

### MEJ-04 — Aplicación del delta: cerrar el ciclo spec ↔ código

> **ESTADO: IMPLEMENTADO — 2026-07-31.** Ver §0 para las dos decisiones que lo cerraron: exclusividad
> de target entre cambios pendientes, y el bloque `Stale since:` / `Obsolete since:` en la task.
> Título original: *"`temper-ai archive` / `sync`"*. Renombrado al diseñar MEJ-03: no hay comando. La aplicación la ejecuta un agente (§03.4bis).

**Problema.** GAP-A, la mitad que falta: aunque exista el delta (MEJ-03), alguien tiene que mergearlo en la spec base y archivar el cambio.

**Referencia OpenSpec.** `/opsx:archive` mergea deltas en `specs/` y mueve el change a `changes/archive/`. `/opsx:sync` reconcilia specs con el estado actual.

**Paths posibles:**

| Path | Descripción | Pros | Contras | Veredicto |
|---|---|---|---|---|
| **A** | Merge determinista por CLI (`temper-ai archive <change-id>`) | Reproducible; sin tokens; auditable | **El usuario se puede olvidar de correrlo** | ❌ **Descartado** — §03.4bis |
| **B** | El agente lee el delta y reescribe la story | Ocurre siempre, en el mismo turno de la aprobación; sin paso salteable | Consume tokens | ✅ **Elegido**, con `temper-analyst` — no un agente nuevo |
| **C** | Merge por CLI + verificación por LLM | Lo mejor de ambos | Hereda el paso salteable de A | ❌ **Descartado** — §03.4bis |
| **D** | `sync` inverso: leer el código implementado y actualizar las stories | Resuelve los cambios hechos a mano fuera del pipeline | Mucho más caro y propenso a error | Exploración futura, no v1 |

**Decisión:** **B**, ejecutado por `temper-analyst` en el mismo turno en que el usuario aprueba. Se descarta crear un `temper-archivist`: el analyst ya escribe el delta y ya conoce el formato.

> ⚠️ **MEJ-04 quedó muy reducido por MEJ-03.** Ya están decididos el **quién** (`temper-analyst`), el **cuándo** (al aprobarse, no al terminar de implementar — §03.2) y el **qué pasa con el delta** (se borra, no se archiva — §03.5). No hay carpeta de archivo ni disparo al cerrar el último task. **Lo único que queda** es escribir el procedimiento de aplicación paso a paso, con autoverificación del resultado, para que el agente no tenga margen de interpretación.

**Esfuerzo:** L → **S/M** tras MEJ-03 · **Impacto:** Alto · **Riesgo:** Medio
**Depende de:** **MEJ-03** (ya no MEJ-02). **No tiene sentido implementarlo antes.**

**Decisiones abiertas — ambas cerradas:**
- ~~¿Qué pasa si un delta se aprueba sobre una story que cambió desde que el delta se escribió?~~ → **Se previene**: un artefacto es target de un solo cambio pendiente a la vez (`spec-delta` Fase B). Ver §0.
- ~~¿Qué autoverifica el agente después de aplicar?~~ → **Ya estaba resuelto**: la Fase G de `spec-delta-apply` hace las tres verificaciones que este ítem pedía como mínimo, más cinco.

---

### MEJ-05 — Validación de `friday-state.json` contra su schema

> **IMPLEMENTADO — 2026-08-02, por el path C, junto con DEU-04.** El diagnóstico de abajo es falso en
> su afirmación central: **sí había validador**, con 20 reglas, y el problema era que ocho de ellas
> dependían de enums duplicados que envejecieron. El path A queda descartado por el mismo principio
> de §8.4 que ya mató a `temper-ai validate` en MEJ-01 y al path B de MEJ-06. Ver §0.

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

> **ESTADO: IMPLEMENTADO — 2026-08-01, por un camino distinto al de este ítem.**
> El problema y los paths de abajo quedan como registro: **el diagnóstico era falso en las dos
> mitades** y la recomendación (path B) se descartó por el mismo principio que mató a
> `temper-ai validate` en MEJ-01. Ver §0 antes de usar nada de esta sección.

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

> **DESCARTADO — 2026-08-01.** Las tres afirmaciones del diagnóstico eran falsas y la recomendación
> se apoyaba en un `explore` que no es un agente de TemperAI sino el built-in de Claude Code. Lo que
> quedó en su lugar es **MEJ-10**. Ver §0. Lo de abajo se conserva sólo como registro.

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

> **IMPLEMENTADO — 2026-08-02, por el camino opuesto al que propone el ítem.** El usuario decidió que
> no hay paralelismo, y al verificar apareció que FRIDAY nunca leía `BUILD.md`. Se borraron
> `temper-plan` y `BUILD.md` enteros. **Los cuatro paths de abajo quedan descartados**, incluida la
> recomendación preliminar. Ver §0.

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

> **IMPLEMENTADO — 2026-08-02. La skill se borró entera.** El ítem describía el menor de siete
> problemas: la skill no la cargaba ningún agente. Ver §0.

Texto original del ítem, conservado como registro: *"`temper-analyst` aparece dos veces con límites
distintos (5.000 y 15.000) y `temper-architect` dos veces con 3.000. El total declarado (88.000) no
cuadra con las filas listadas. **Esfuerzo:** trivial. Candidato a quick win."*

### DEU-03 — `temper-plan` y `temper-docs` sin skills

> **IMPLEMENTADO — 2026-08-02.** La pregunta del ítem tenía respuesta —el propio sistema ya tenía
> una skill de plantillas con un solo consumidor— y no era el problema. El defecto real era la
> frontera architect ↔ docs escrita tres veces, que hacía que dos agentes produjeran el mismo
> documento de endpoints. Ver §0.

Texto original del ítem, conservado como registro: *"Ambos declaran política de skills «ninguna»
(`docs/skills.md` §11). Sus contratos viven enteros dentro del `.agent.md`, lo que rompe la
separación agente/skill que el resto del sistema respeta. **A evaluar:** ¿es intencional por
simplicidad, o son los dos agentes que quedaron sin refactorizar?"*

### DEU-04 — Tamaño de `friday-state.json`

> **IMPLEMENTADO — 2026-08-02, junto con MEJ-05.** No eran ~40 campos sino **76**, y el fallo no era
> hipotético: el único state file real del repo llevaba dos meses inválido contra su propio schema.
> Ver §0.

Texto original del ítem, conservado como registro: *"~40 campos, colas de gaps, `pending_interaction`
anidado, `session_metrics` con `risk_score` calculado. Es el punto de fallo más probable del sistema
y depende de que un LLM lo mantenga bien formado. **Relacionado con:** MEJ-05 (path C)."*

### DEU-05 — Agentes con "fresh context" auto-declarado

> **IMPLEMENTADO — 2026-08-01.** El diagnóstico acertaba la mitad. Ver §0.

Texto original del ítem, conservado como registro: *"Varios agentes (`tasks`, `plan`, `review`,
`tester`, `devops`) contienen la instrucción «Before starting your work, start a NEW conversation».
Un subagente no puede iniciar una conversación nueva; la instrucción es inejecutable tal como está
escrita y depende de que el orquestador lo haga. **A evaluar:** reformular como precondición del
orquestador, no como instrucción al subagente."*

### DEU-06 — `assets/commands/` sobre artefactos inexistentes

> **IMPLEMENTADO — 2026-08-01. La carpeta se borró entera.** Ver §0.

Detectado de paso al cerrar MEJ-07. Los tres comandos apuntaban a un `.temper/orchestrator-state.md`
y un agente `temper-orchestrator` que no existen — pero el hallazgo real fue que `AgentTargets.cs`
no define ningún `CommandsPath`: **el instalador nunca los desplegó**.

### DEU-07 — Comandos de CLI que son no-ops

> **IMPLEMENTADO — 2026-08-01. `snapshot`, `incremental` y `budget` borrados enteros.** Ver §0.

No salió del análisis de OpenSpec: salió de mirar juntos los pendientes que MEJ-08 y DEU-02 habían
dejado anotados en `src/`. Los tres comandos leían artefactos de modelos del workflow ya borrados
(`constitution.md`/`spec.md`/`design.md`/`tasks.md` en `snapshot`, el grafo de 7 fases con
`temper-plan` en `incremental`, `.temper/budget.md` en `budget`), y ninguno tenía productor. No
devolvían resultados equivocados: **no hacían nada**, siempre por la misma rama.

**Deuda que dejó abierta:** el registro de comandos del CLI está **triplicado** —`Program.cs` lo
mantiene dos veces (el `config.AddCommand` y el array de `RunMenu`) y `MenuCommand.cs` una tercera—,
sin nada que sincronice las tres listas. Es la razón de que la superficie de DEU-07 triplicara lo
estimado. **A evaluar:** una única fuente de verdad para la lista de comandos.

### DEU-08 — `temper-review`: agente on-demand que se declaraba fase obligatoria

> **IMPLEMENTADO — 2026-08-01. El agente se borró entero.** Ver §0.

Estaba anotado como *"decidir si `temper-review` sigue en el flujo"*, postergado cuatro veces. La
pregunta no tenía respuesta porque partía de un supuesto falso: **FRIDAY ya lo ruteaba sólo a
pedido** y no participaba de ninguna transición de estado. El `pending-review` de una task es la
aprobación del usuario, no la suya.

Lo que quedaba era un contrato que se describía como *"the sixth agent in the TemperAI SDD
workflow"*, con una compuerta de build que MEJ-06 ya había vuelto redundante, un entregable que no
tenía permiso de escribir, y dos mitades escritas contra modelos distintos de criterio.

**Deuda que dejó abierta, y se cerró en la misma ola a pedido del usuario:** `temper-frontend` no
verificaba criterios al cerrar una task, mientras `temper-backend` sí (`:498-499`). Se le agregó la
sección `## Criterion Verification` con las dos mismas afirmaciones y ninguna más. La cadena de
garantías que reemplazó a `temper-review` quedó cerrada de los dos lados.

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
| **3 — Brownfield** | **MEJ-03** → MEJ-04 → MEJ-02 | Cerrar GAP-A. Orden invertido respecto del original — ver §8.3 | Ola 1 |
| **4 — Higiene diferida** | MEJ-05, MEJ-09 | Replantear a la luz del criterio de MEJ-01 (nada que dependa de acción humana) | Ola 3 |
| **5 — Throughput** | MEJ-08 | Sólo si el resto está estable | Ola 3 |

### 8.3 Reglas de secuencia

- **MEJ-01 va primero** entre las mejoras. Toca 15 archivos de contrato y cambia el formato de identificador que usan todos los demás ítems; hacerlo después obligaría a rehacer trabajo.
- **DEU-01 se ejecuta antes que MEJ-01.** Ya está decidido (eliminar JARVIS); hacerlo primero evita editar 4 archivos de contrato que van a borrarse.
- ~~**MEJ-02 → MEJ-03 → MEJ-04 es una cadena.**~~ **Corregido al diseñar MEJ-03: el orden es MEJ-03 → MEJ-04 → MEJ-02.** La regla original asumía que el delta necesitaba una carpeta de cambio previa. No la necesita: MEJ-03 lo ubica al lado del artefacto que modifica (§03.4), y el refactor feature-centric ya había dado hogar a las stories. MEJ-02 pasó de precondición a continuación, y encogió a la propuesta previa del cambio.
- **MEJ-04 sigue después de MEJ-03**, y por la razón original: no hay delta que aplicar antes. Pero quedó reducido a escribir el procedimiento de aplicación — el quién, el cuándo y el destino del delta ya los decidió MEJ-03.
- **MEJ-05 y MEJ-09 se replantean, no se implementan como están.** Ambos fueron escritos asumiendo un `temper-ai validate` que quedó descartado.
- **MEJ-08 va último.** Introduce concurrencia; conviene tener el resto estable antes.

### 8.4 Criterio transversal adoptado

De la discusión de MEJ-01 sale una regla que aplica a **todo** el backlog y conviene respetar al evaluar cada ítem:

> **Nada que dependa de que un humano se acuerde de correrlo.**
> Si un problema se puede eliminar cambiando el diseño (que fue el caso de los identificadores), esa es la solución. Si no, se resuelve como obligación en el contrato del agente. Un comando externo es el último recurso, no el primero.

**Refinamiento surgido de MEJ-03 — cuándo el comando externo no es siquiera un último recurso:**

> Si el paso puede saltearse y el estado que deja saltearlo es **indistinguible del estado correcto para el usuario**, el comando externo está **descartado**, no relegado. Lo ejecuta un agente, dentro del turno.

El caso testigo es la aplicación del delta (§03.4bis): si el usuario aprueba un cambio y después se olvida de correr el comando que lo aplica, cree que el cambio está hecho, la spec quedó vieja, las tasks siguen en `done` y los agentes implementan contra la versión anterior — sin ninguna señal. Un mecanismo salteable ahí no es una mejora parcial: reintroduce el gap que el ítem venía a cerrar.

El criterio para distinguirlo: preguntarse **qué se ve si el paso no se corre**. Si se ve un error, un faltante o algo evidentemente incompleto, un comando es tolerable. Si se ve exactamente lo mismo que si hubiera funcionado, tiene que ejecutarlo el agente.

### 8.5 Plantilla para el análisis posterior de cada ítem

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
