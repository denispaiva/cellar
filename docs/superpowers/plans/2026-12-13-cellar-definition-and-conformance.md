# Cellar Definition and Storage-Independent Conformance Documentation Plan

> **For agentic workers:** Do not execute this plan until a human approves this exact revision. When execution is authorized, use the available plan-execution workflow task by task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Mejorar la definición documental de Cellar, integrar la especificación aprobada de contratos semánticos sin duplicarla y diseñar la evidencia futura necesaria para sustentar conformidad y portabilidad independientes del almacenamiento.

**Architecture:** La especificación de contratos sigue siendo la única fuente editable de semántica operativa. `README.md` será la fuente de la narrativa del producto y distinguirá capacidades actuales de aspiración; `docs/initiative-model.md` conservará el modelo conceptual de información; un nuevo `docs/storage-independent-conformance.md` definirá niveles de evidencia, gates y reglas para formular afirmaciones de conformidad. La fase documental es ejecutable después de aprobar este plan; cualquier implementación o suite ejecutable queda condicionada a decisiones humanas y tecnológicas posteriores.

**Tech Stack:** Markdown, referencias Git fijadas y utilidades POSIX disponibles en macOS (`grep`, `test`, `find`, `git`). No se selecciona tecnología ejecutable.

**Spec:** `docs/superpowers/specs/2026-12-13-storage-independent-contracts-design.md`

**Planning baseline:** `5bfd284`

## Authorization and execution boundary

La autorización humana del 2026-12-13 permite preparar este plan, no ejecutarlo. Tras una aprobación posterior de la revisión exacta del plan podrán ejecutarse únicamente Tasks 1–3 y la verificación documental final.

Continúan bloqueados: código, harness ejecutable, tipos o interfaces de programación, backend, protocolo, esquema, CLI, proveedor, primera instancia, primer adaptador, segundo adaptador y cualquier afirmación de conformidad ejecutable o portabilidad. La sección `Fases condicionadas por gates` define qué decisiones deben habilitar futuros planes separados.

## Source ownership

| Fuente | Responsabilidad única | No debe contener |
|---|---|---|
| `README.md` | Razón de ser, misión, promesas observables, límites, estado actual y aspiración del producto | Catálogo de errores, precondiciones detalladas o copia de las seis operaciones |
| `docs/initiative-model.md` | Información conceptual, identidad, relaciones y momento de aparición | Implementación, protocolo o una segunda definición del contrato |
| `docs/superpowers/specs/2026-12-13-storage-independent-contracts-design.md` | Semántica canónica de operaciones, invariantes, errores, autorización y recuperación | Elección de adaptador o evidencia que aún no existe |
| `docs/storage-independent-conformance.md` | Niveles de evidencia, criterios de independencia, matriz requerida, gates y reglas para formular afirmaciones | Reglas de negocio duplicadas o resultados de adaptadores futuros |
| `docs/examples/synthetic-journey/coverage.md` | Evidencia histórica de cobertura documental del modelo | Afirmaciones de conformidad ejecutable o estado actual del producto |

## Global constraints

- No modificar plantillas, código, configuración o datos de una instancia.
- No elegir lenguaje, backend, protocolo, esquema, CLI, primera instancia, adaptador o proveedor.
- No convertir la especificación en JSON Schema, OpenAPI, tipos, endpoints ni comandos.
- Mantener una fuente editable por dato y enlazar en lugar de copiar semántica.
- Separar hechos actuales, diseño aprobado, aspiraciones y evidencia futura.
- Toda promesa debe tener un resultado observable, evidencia disponible y límite declarado.
- Un adaptador puede demostrar conformidad de ese adaptador bajo condiciones identificadas; no demuestra portabilidad.
- Se necesitan al menos dos adaptadores independientes que superen la misma matriz semántica para sustentar portabilidad dentro del alcance probado.
- Una demostración con dos configuraciones o wrappers de la misma implementación no cuenta como dos adaptadores independientes.
- Los gates pendientes no se resuelven con defaults ni con decisiones del ejecutor.
- No abrir PR ni fusionar como parte de este plan.

## Review focus

- El estado actual no puede redactarse como si Cellar ya tuviera permisos, aislamiento, recuperación o contratos ejecutables; Task 2 lo comprueba con afirmaciones y límites separados.
- El README y el modelo no pueden copiar operaciones o errores de la especificación; Tasks 2 y 3 comprueban enlaces y ausencia de duplicación.
- Una prueba favorable de un solo adaptador no puede llamarse portabilidad; Task 1 fija la escalera de afirmaciones y el contraejemplo correspondiente.
- La conformidad debe incluir conflictos, referencias inválidas, timeouts, concurrencia e interrupciones, no solo caminos favorables; Task 1 fija la matriz mínima.
- Custodia y recuperación, autoridad portfolio-owner/PO y cambios incompatibles no pueden inferirse de una implementación; Task 1 los conserva como gates humanos.

---

## Fase A · Documentación ejecutable después de aprobar el plan

### Task 1: Diseñar la evidencia de conformidad independiente del almacenamiento

**Files:**
- Create: `docs/storage-independent-conformance.md`

**Interfaces:**
- Consumes: `docs/superpowers/specs/2026-12-13-storage-independent-contracts-design.md`, `docs/initiative-model.md` y `docs/examples/synthetic-journey/coverage.md`.
- Produces: una fuente canónica para niveles de evidencia, independencia de adaptadores, matriz de escenarios, contenido mínimo de un paquete de evidencia, gates y reglas de afirmación. Tasks 2 y 3 solo la enlazan.

- [ ] **Step 1: Verificar la base y que el documento no exista**

Run:

```bash
git cat-file -e 5bfd284^{commit}
test ! -e docs/storage-independent-conformance.md
test -f docs/superpowers/specs/2026-12-13-storage-independent-contracts-design.md
test -f docs/examples/synthetic-journey/coverage.md
```

Expected: exit `0`; la fuente nueva todavía no existe y las fuentes de entrada sí.

- [ ] **Step 2: Crear propósito, estado y frontera de fuentes**

Crear `docs/storage-independent-conformance.md` con:

- fecha `2026-12-13` y estado `propuesta de diseño de evidencia; no implementada`;
- propósito: definir qué evidencia permite afirmar cobertura documental, conformidad de un adaptador y portabilidad;
- enlaces a la especificación, al modelo y a la cobertura sintética;
- declaración explícita de que la especificación define comportamiento y este documento define evidencia y límites de las afirmaciones;
- no objetivos: tecnología, harness, primera instancia, adaptador, proveedor, protocolo o esquema.

- [ ] **Step 3: Definir la escalera de evidencia y afirmaciones permitidas**

Agregar una tabla con estos niveles:

| Nivel | Evidencia mínima | Afirmación permitida | Afirmación prohibida |
|---|---|---|---|
| `E0 · Coherencia documental` | Fuentes enlazadas, criterios y contraejemplos trazables | El diseño representa el comportamiento esperado | Existe un control ejecutable |
| `E1 · Conformidad de adaptador` | Un adaptador autorizado supera la matriz completa bajo versión y entorno identificados | Ese adaptador se comportó conforme dentro del alcance probado | Cellar es portable entre almacenamientos |
| `E2 · Portabilidad sustentada` | Al menos dos adaptadores independientes superan la misma matriz y se comparan límites | La semántica fue portable entre los adaptadores y condiciones probados | Funciona con cualquier almacenamiento o entorno |

Definir `adaptadores independientes` como implementaciones que no comparten el mismo camino de persistencia ni son wrappers o configuraciones de un mismo adaptador. Pueden compartir la especificación y la suite de conformidad. La independencia y sus límites deben ser revisados y registrados antes de aceptar `E2`.

- [ ] **Step 4: Definir la unidad y el paquete de evidencia**

La unidad evaluada debe identificar:

- versión o revisión exacta de la especificación;
- identidad y revisión del adaptador;
- tecnología y entorno declarados, solo después de su gate;
- perfil de método y autoridad aplicables;
- escenario, precondiciones, entradas conceptuales y resultado esperado enlazados a la especificación;
- resultado observado, recibos y revisión activa resultante;
- punto de fallo inyectado cuando corresponda;
- fecha, productor, revisor independiente, limitaciones y datos omitidos o redactados;
- relación entre operación, `operationId`, revisión evaluada y referencias verificadas;
- comando o procedimiento reproducible autorizado, sin secretos.

El paquete no duplica datos de la iniciativa como otra fuente editable y no conserva secretos, credenciales o locks vivos.

- [ ] **Step 5: Definir la matriz mínima de escenarios**

Crear una matriz por categorías, referenciando —sin reescribir— los quince criterios de aceptación de la especificación:

- identidad, pertenencia a Cellar y revisiones;
- admisión, decisiones y autoridad;
- transición y separación entre ciclo y estado de trabajo;
- resolución e integridad de referencias;
- conflicto de revisión e idempotencia;
- timeouts, dependencia no disponible y resultado incierto;
- cortes después de `accepted`, `validated`, `prepared` y `committed`;
- graduaciones concurrentes y una única planificación activa;
- separación entre permiso técnico y autoridad de dominio.

Para cada escenario exigir estas columnas: `scenarioId`, criterio canónico enlazado, preparación, acción o corte, resultado observable, efectos prohibidos, evidencia capturada, entorno, adaptador y veredicto. El documento no fija serialización de esas columnas.

- [ ] **Step 6: Registrar contraejemplos obligatorios**

Incluir como mínimo:

- documentación coherente presentada como control ejecutable;
- un adaptador exitoso presentado como portabilidad;
- dos configuraciones, drivers superficiales o wrappers del mismo adaptador presentados como independientes;
- dos adaptadores que solo prueban caminos favorables;
- una prueba de recuperación sin cortes en los cuatro puntos de la graduación;
- un reintento con otro `operationId` después de timeout;
- una referencia mutable aceptada como evidencia verificable;
- dos planificaciones activas temporalmente y luego compensadas;
- una decisión de dominio aceptada como credencial técnica;
- resultados sin revisión exacta, entorno, límites o revisor identificados.

Cada contraejemplo debe indicar qué afirmación invalida y qué evidencia adicional permitiría reevaluarla.

- [ ] **Step 7: Registrar gates humanos y tecnológicos**

Crear esta tabla sin resolver sus valores:

| Gate | Tipo | Decisión pendiente | Qué bloquea | Autoridad requerida |
|---|---|---|---|---|
| `H-01` | Humano | Significado operativo de custodia y recuperación | Criterios de preservación, restauración y evidencia de recuperación | Responsable humano designado para custodia |
| `H-02` | Humano | Competencias entre portfolio-owner y PO | Matriz de autorización posterior a graduación | Autoridad de gobierno del portfolio y proyectos |
| `H-03` | Humano | Autoridad para cambios incompatibles | Versionado público, deprecación y adopción | Responsable designado del contrato |
| `H-04` | Humano | Primera instancia y primer adaptador autorizados | Cualquier prueba ejecutable con datos y entorno concretos | Responsable de la instancia y del producto |
| `T-01` | Tecnológico con aprobación humana | Lenguaje, backend, protocolo, esquema, CLI y proveedor aplicables | Plan de implementación y harness | Autoridad del producto dentro del alcance autorizado |
| `T-02` | Tecnológico con aprobación humana | Plazos, límites de espera, reintentos y retención | Oráculos de timeout, deduplicación y expiración | Responsables operativos y del contrato |

Explicar que un gate cerrado debe registrar autoridad, objeto, revisión, alcance y qué no autoriza. El cierre de un gate no cierra los demás.

- [ ] **Step 8: Definir veredictos y revisión independiente**

Los únicos veredictos son `cubierto documentalmente`, `conforme en el adaptador y alcance probados`, `portabilidad sustentada en los adaptadores y alcance probados`, `fallo`, `bloqueado por gate` y `no evaluado`.

Exigir que:

- quien implementa un adaptador no sea la única persona o agente que aprueba su evidencia;
- un fallo permanezca visible y no se retire de la matriz para obtener resultado favorable;
- una excepción identifique autoridad, condición exceptuada, riesgo y revisión;
- `E2` compare los dos paquetes `E1`, incluidas diferencias y límites, en vez de sumar dos etiquetas favorables.

- [ ] **Step 9: Verificar contenido y ausencia de selección tecnológica**

Run:

```bash
grep -F 'E0 · Coherencia documental' docs/storage-independent-conformance.md
grep -F 'E1 · Conformidad de adaptador' docs/storage-independent-conformance.md
grep -F 'E2 · Portabilidad sustentada' docs/storage-independent-conformance.md
grep -F 'al menos dos adaptadores independientes' docs/storage-independent-conformance.md
grep -F 'H-01' docs/storage-independent-conformance.md
grep -F 'H-02' docs/storage-independent-conformance.md
grep -F 'H-03' docs/storage-independent-conformance.md
grep -F 'H-04' docs/storage-independent-conformance.md
grep -F 'T-01' docs/storage-independent-conformance.md
grep -F 'T-02' docs/storage-independent-conformance.md
! grep -E 'openapi:|application/json|CREATE TABLE|/api/v[0-9]|class [A-Z]|interface [A-Z]' docs/storage-independent-conformance.md
git diff --check -- docs/storage-independent-conformance.md
```

Expected: los tres niveles y seis gates están presentes; no aparece una interfaz o esquema ejecutable accidental; no hay errores de whitespace.

- [ ] **Step 10: Commit**

```bash
git add -- docs/storage-independent-conformance.md
git commit -m "docs: diseña evidencia de conformidad de Cellar" -- docs/storage-independent-conformance.md
```

### Task 2: Aclarar la definición y el estado del producto

**Files:**
- Modify: `README.md`

**Interfaces:**
- Consumes: la especificación aprobada y `docs/storage-independent-conformance.md` de Task 1.
- Produces: narrativa canónica del producto con promesas observables, evidencia actual, límites y separación entre presente y aspiración. Task 3 la usa como frontera de producto, no como fuente de campos.

- [ ] **Step 1: Capturar la línea base de afirmaciones**

Run:

```bash
grep -F '## Misión' README.md
grep -F '## Estado y contexto' README.md
grep -F 'El próximo paso propuesto es diseñar contratos independientes del almacenamiento' README.md
! grep -F '## Razón de ser' README.md
! grep -F '## Promesas observables y límites' README.md
! grep -F '## Estado actual y aspiración' README.md
```

Expected: el README conserva la estructura anterior y todavía presenta los contratos como trabajo futuro.

- [ ] **Step 2: Agregar la razón de ser sin duplicar misión o visión**

Agregar `## Razón de ser` antes de `Misión`. Debe explicar que Cellar existe para que identidad, autoridad, procedencia y continuidad de un portfolio no dependan de un orquestador, ruta o almacenamiento concreto. No debe prometer que esa independencia ya esté implementada.

Conservar `Misión` como lo que hace el producto y `Visión` como futuro deseado. Ajustar solo las frases que confundan mecanismos ya disponibles con alcance diseñado.

- [ ] **Step 3: Agregar promesas observables con evidencia y límites**

Agregar `## Promesas observables y límites` con una tabla de cuatro columnas: `Promesa`, `Resultado observable`, `Evidencia actual`, `Límite actual`.

Incluir exactamente estas cinco promesas enlazadas a la especificación, sin copiar sus precondiciones o errores:

1. identidad compuesta estable al renombrar, mover o graduar;
2. lectura por revisión y rechazo de actualización obsoleta;
3. transición vinculada a autoridad, decisión y evidencia aplicables;
4. referencias con destino, procedencia e integridad verificables;
5. graduación reanudable sin duplicar iniciativa ni planificación activa.

Para las cinco, la evidencia actual es documental: modelo, caso sintético o especificación. El límite debe negar explícitamente control ejecutable hasta que exista evidencia `E1` conforme al documento de conformidad.

- [ ] **Step 4: Separar estado actual y aspiración**

Reemplazar `## Estado y contexto` por `## Estado actual y aspiración`, conservando sus referencias útiles y distinguiendo:

**Estado actual comprobado:**

- definición de producto y plantillas manuales;
- modelo mínimo conceptual;
- caso sintético y cobertura de 28 campos;
- especificación semántica aprobada y todavía no ejecutable;
- diseño de evidencia de conformidad, cuando Task 1 exista.

**Aspiración no demostrada:**

- acceso y recuperación portables;
- aislamiento y permisos efectivos;
- recuperación ante fallos;
- conformidad de adaptadores;
- portabilidad entre almacenamientos.

Declarar que `E1` requiere un adaptador y que `E2` requiere al menos dos adaptadores independientes; no anticipar su resultado.

- [ ] **Step 5: Integrar las fuentes sin duplicarlas**

Actualizar `Fuentes de trabajo y dependencias` para agregar filas separadas:

- `Semántica de operaciones de portfolio` → especificación aprobada;
- `Evidencia de conformidad y portabilidad` → `docs/storage-independent-conformance.md`, propuesta y no implementada.

Actualizar `Resultado actual y próximo paso propuesto` para indicar que el diseño semántico ya existe. El próximo paso documental es integrar y revisar definición y evidencia; cualquier ejecución está bloqueada por los gates del documento de conformidad.

No enumerar los errores, la envolvente común ni las seis operaciones completas en el README.

- [ ] **Step 6: Verificar claridad, enlaces y límites**

Run:

```bash
grep -F '## Razón de ser' README.md
grep -F '## Promesas observables y límites' README.md
grep -F '## Estado actual y aspiración' README.md
grep -F 'docs/superpowers/specs/2026-12-13-storage-independent-contracts-design.md' README.md
grep -F 'docs/storage-independent-conformance.md' README.md
grep -F 'al menos dos adaptadores independientes' README.md
! grep -F 'El próximo paso propuesto es diseñar contratos independientes del almacenamiento' README.md
! grep -E 'idempotency-conflict|effect-conflict|operation-pending|identity-reservation-conflict' README.md
test -f docs/superpowers/specs/2026-12-13-storage-independent-contracts-design.md
test -f docs/storage-independent-conformance.md
git diff --check -- README.md
```

Expected: las tres nuevas secciones y dos fuentes canónicas están enlazadas; la narrativa obsoleta desaparece; el catálogo semántico no se duplica.

- [ ] **Step 7: Commit**

```bash
git add -- README.md
git commit -m "docs: aclara definición y promesas de Cellar" -- README.md
```

### Task 3: Integrar contratos y evidencia en el modelo conceptual

**Files:**
- Modify: `docs/initiative-model.md`

**Interfaces:**
- Consumes: narrativa de Task 2, especificación semántica y diseño de evidencia de Task 1.
- Produces: frontera explícita entre información conceptual, comportamiento contractual y evidencia, sin cambiar plantillas ni fijar persistencia.

- [ ] **Step 1: Confirmar ambigüedades y enlaces ausentes**

Run:

```bash
grep -F 'Al admitir la propuesta se asigna o confirma `initiativeId`' docs/initiative-model.md
! grep -F '2026-12-13-storage-independent-contracts-design.md' docs/initiative-model.md
! grep -F 'storage-independent-conformance.md' docs/initiative-model.md
```

Expected: la asignación aún es ambigua respecto de quién asigna y el modelo no enlaza las dos fuentes posteriores.

- [ ] **Step 2: Alinear asignación de identidad con la decisión aprobada**

Reemplazar la frase ambigua por una que declare: Cellar asigna `initiativeId` dentro de `cellarId` al registrar, o confirma una reserva propia válida; el formato y mecanismo de reserva siguen pendientes de implementación.

No modificar los demás campos conceptuales ni introducir un formato de ID.

- [ ] **Step 3: Agregar la frontera entre modelo, contrato y evidencia**

Agregar después de `Propósito y fuente` una sección `## Relación con contratos y conformidad` que establezca:

- este documento es la fuente de información conceptual y aparición progresiva;
- la especificación aprobada es la fuente de semántica de operaciones, resultados, errores e invariantes;
- `docs/storage-independent-conformance.md` es la fuente de niveles y requisitos de evidencia;
- enlazar no adopta una tecnología ni convierte una propuesta en control ejecutable;
- una contradicción se corrige en la fuente propietaria y las otras se enlazan, no se sincronizan por copia.

- [ ] **Step 4: Actualizar lectura y custodia sin duplicar operaciones**

En `Lectura, actualización y custodia`, enlazar la especificación después de la descripción general y el diseño de conformidad después de los límites de recuperación.

Mantener la descripción conceptual existente. No copiar la lista de seis operaciones, estados de recibo, catálogo de errores, niveles `E0`–`E2` o gates.

- [ ] **Step 5: Verificar identidad, fronteras y ausencia de esquema**

Run:

```bash
grep -F 'Cellar asigna `initiativeId` dentro de `cellarId`' docs/initiative-model.md
grep -F '## Relación con contratos y conformidad' docs/initiative-model.md
grep -F '2026-12-13-storage-independent-contracts-design.md' docs/initiative-model.md
grep -F 'storage-independent-conformance.md' docs/initiative-model.md
! grep -E 'idempotency-conflict|effect-conflict|operation-pending|E0 ·|E1 ·|E2 ·|H-01|T-01' docs/initiative-model.md
! grep -E 'openapi:|application/json|CREATE TABLE|/api/v[0-9]' docs/initiative-model.md
git diff --check -- docs/initiative-model.md
```

Expected: la autoridad de asignación y las tres fuentes están claras; el modelo no duplica contrato, evidencia ni tecnología.

- [ ] **Step 6: Commit**

```bash
git add -- docs/initiative-model.md
git commit -m "docs: enlaza modelo con contratos y conformidad" -- docs/initiative-model.md
```

## Fases condicionadas por gates — no ejecutables desde este plan

Estas fases describen la secuencia futura y no contienen tareas implementables. Cada una requiere una autorización humana nueva y un plan separado con archivos, interfaces y pruebas exactos después de resolver sus gates.

### Gate group 1: Semántica operativa de gobierno

Resolver y registrar:

- `H-01`: significado operativo de custodia y recuperación;
- `H-02`: competencias portfolio-owner/PO;
- `H-03`: autoridad para cambios incompatibles.

**Habilita:** completar los oráculos de autorización, recuperación, versionado y deprecación. No autoriza tecnología ni una instancia.

### Gate group 2: Primer alcance ejecutable

Resolver y registrar:

- `H-04`: primera instancia y primer adaptador autorizados, datos permitidos, aislamiento y recuperación;
- `T-01`: lenguaje, backend, protocolo, esquema, CLI y proveedor aplicables;
- `T-02`: plazos, reintentos, resultado incierto y retención.

**Habilita:** redactar un plan técnico separado para un harness y un primer adaptador. Ese plan deberá identificar interfaces de código, pruebas, inyección de fallos, protección de datos y recuperación; nada de eso se inventa aquí.

### Gate group 3: Evidencia `E1`

Un primer adaptador autorizado ejecuta la matriz completa, incluidos contraejemplos y cortes. Una revisión independiente evalúa el paquete.

**Afirmación máxima si pasa:** `conforme en el adaptador y alcance probados`. Sigue bloqueada cualquier afirmación de portabilidad.

### Gate group 4: Segundo adaptador independiente y evidencia `E2`

Después de aceptar `E1`, una decisión humana autoriza otro adaptador que satisfaga el criterio de independencia. El segundo usa la misma revisión contractual y matriz, salvo diferencias registradas que bloqueen comparación.

**Afirmación máxima si ambos pasan y se comparan:** `portabilidad sustentada en los adaptadores y alcance probados`. No autoriza generalizar a cualquier almacenamiento.

## Final documentary verification after Tasks 1–3

Run:

```bash
git diff --check 5bfd284...HEAD
git diff --name-only 5bfd284...HEAD
test -f docs/superpowers/plans/2026-12-13-cellar-definition-and-conformance.md
test -f docs/storage-independent-conformance.md
test -f docs/superpowers/specs/2026-12-13-storage-independent-contracts-design.md
test "$(git diff --name-only 5bfd284...HEAD | grep -Ec '^(README.md|docs/initiative-model.md|docs/storage-independent-conformance.md|docs/superpowers/plans/2026-12-13-cellar-definition-and-conformance.md)$')" -eq 4
test "$(git diff --name-only 5bfd284...HEAD | wc -l | tr -d ' ')" -eq 4
! git diff --name-only 5bfd284...HEAD | grep -E '^(templates/|src/|lib/|app/|package.json|pyproject.toml|Cargo.toml|go.mod)'
grep -F 'al menos dos adaptadores independientes' docs/storage-independent-conformance.md
grep -F 'bloqueado por gate' docs/storage-independent-conformance.md
grep -F '## Estado actual y aspiración' README.md
grep -F '## Relación con contratos y conformidad' docs/initiative-model.md
git status --short
```

Expected:

- diff sin errores de whitespace;
- exactamente cuatro archivos dentro del alcance desde `5bfd284`: este plan, README, modelo y diseño de conformidad;
- ningún cambio en plantillas, código o configuración;
- árbol limpio después de los tres commits de ejecución;
- ninguna afirmación superior a la evidencia disponible.

## Completion boundary

Después de aprobar y ejecutar Tasks 1–3 puede afirmarse únicamente que la definición documental, la integración de fuentes y el diseño de evidencia fueron actualizados y verificados. Permanecen bloqueados todos los planes técnicos y las afirmaciones `E1` o `E2` hasta cerrar los gates correspondientes y producir evidencia ejecutable revisada.
