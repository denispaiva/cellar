# Synthetic Cellar Journey Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Validar el modelo mínimo de Cellar con un recorrido sintético reproducible, alinear las plantillas solo donde la evidencia revele brechas y publicar el veredicto sin elegir almacenamiento.

**Architecture:** Un conjunto durable bajo `docs/examples/synthetic-journey/` instancia primero las plantillas vigentes y registra su cobertura de base. Después se ajusta solamente la plantilla general de iniciativa, se actualiza el caso y se conserva en la matriz la diferencia entre cobertura inicial y final.

**Tech Stack:** Markdown, referencias Git por commit, comprobaciones con Git y utilidades POSIX disponibles en macOS (`grep`, `test`, `curl`).

**Spec:** `docs/superpowers/specs/2026-12-12-synthetic-journey-design.md`

## Global Constraints

- Todo dato del caso es ficticio y no operativo; cada artefacto debe declararlo.
- La línea base local es Cellar `b33adcc`; las externas son VCX `cb94b7fb58b1427d6413e1e17a71989a6fdefc4d` y Blends `3ebef6775cda5a9c20e1694b0a0004b76c1807c1`.
- Fijar una revisión externa no la adopta ni transfiere su autoridad a Cellar.
- No elegir backend, protocolo, formato persistente, librería, proveedor ni formato normativo de IDs.
- No afirmar controles ejecutables de permisos, aislamiento, concurrencia o recuperación.
- Registrar las brechas de base antes de modificar una plantilla.
- Mantener una sola fuente editable por dato activo y distinguirla de revisiones históricas inmutables.
- No modificar Blends, Brix ni VCX desde este repositorio.

## Review Focus

- Una fuente externa mutable o inaccesible debe quedar fijada por commit o bloquear solo las filas dependientes; Task 1 lo prueba.
- Ningún marcador `{{...}}` puede sobrevivir dentro del caso instanciado; Tasks 2, 3 y 6 lo prueban.
- Renombrar o graduar la iniciativa no puede cambiar `cellarId + initiativeId`; Tasks 3, 4 y 6 lo prueban.
- Reporte del consejo, admisión, presupuesto y graduación deben seguir siendo decisiones diferentes; Tasks 2, 3 y 4 lo prueban.
- La matriz no puede convertirse en fuente editable ni ocultar las brechas previas al ajuste; Tasks 4 y 6 lo prueban.

---

### Task 1: Fijar procedencia y escenario

**Files:**
- Create: `docs/examples/synthetic-journey/README.md`

**Interfaces:**
- Consumes: el diseño aprobado, `README.md`, `docs/initiative-model.md` y las revisiones externas fijadas en las restricciones globales.
- Produces: los identificadores sintéticos, la secuencia del recorrido y la tabla de procedencia que usarán todas las tareas posteriores.

- [ ] **Step 1: Comprobar que las revisiones fijadas son recuperables**

Run:

```bash
git cat-file -e b33adcc^{commit}
curl -fsSL -o /dev/null https://raw.githubusercontent.com/denispaiva/vcx/cb94b7fb58b1427d6413e1e17a71989a6fdefc4d/docs/architecture/interoperability.md
curl -fsSL -o /dev/null https://raw.githubusercontent.com/denispaiva/vcx/cb94b7fb58b1427d6413e1e17a71989a6fdefc4d/docs/architecture/responsibility-matrix.md
curl -fsSL -o /dev/null https://raw.githubusercontent.com/denispaiva/vcx/cb94b7fb58b1427d6413e1e17a71989a6fdefc4d/docs/decisions/README.md
curl -fsSL -o /dev/null https://raw.githubusercontent.com/denispaiva/blends/3ebef6775cda5a9c20e1694b0a0004b76c1807c1/docs/idea-intake.md
curl -fsSL -o /dev/null https://raw.githubusercontent.com/denispaiva/blends/3ebef6775cda5a9c20e1694b0a0004b76c1807c1/docs/idea-to-project.md
```

Expected: exit `0`. Si una fuente falla, registrar cuál es inaccesible en el README y marcar como bloqueadas, no aprobadas, las futuras filas dependientes.

- [ ] **Step 2: Crear el relato y la tabla de procedencia**

Crear `README.md` con el aviso «Caso completamente ficticio; no representa una instancia ni una autorización real», las seis fuentes anteriores —Cellar y los cinco documentos externos— con commit, estado de adopción y secciones usadas, y estos identificadores ilustrativos:

- `cellarId`: `synthetic-cellar-001`, nombre visible «Álamo».
- `submissionId`: `synthetic-submission-001`.
- `initiativeId`: `synthetic-initiative-001`.
- nombre inicial: «Mapa de sombra peatonal»; nombre posterior: «Rutas frescas».
- responsable del portfolio: `synthetic-role-portfolio-owner`.
- PO asignado al graduar: `synthetic-role-product-owner`.

Describir las diez etapas del diseño y una interrupción entre la decisión de graduación y la publicación de la revisión activa, con reanudación sobre la misma identidad.

Agregar `Índice de iniciativas` con una única fila que localice `synthetic-cellar-001 + synthetic-initiative-001` en `./initiative.md`, sin copiar su estado completo.

- [ ] **Step 3: Verificar la base reproducible**

Run:

```bash
grep -F 'b33adcc' docs/examples/synthetic-journey/README.md
grep -F 'cb94b7fb58b1427d6413e1e17a71989a6fdefc4d' docs/examples/synthetic-journey/README.md
grep -F '3ebef6775cda5a9c20e1694b0a0004b76c1807c1' docs/examples/synthetic-journey/README.md
grep -F 'Caso completamente ficticio' docs/examples/synthetic-journey/README.md
```

Expected: las cuatro búsquedas devuelven al menos una línea y exit `0`.

- [ ] **Step 4: Commit**

```bash
git add docs/examples/synthetic-journey/README.md
git commit -m "docs: fija escenario sintético de Cellar"
```

### Task 2: Instanciar portfolio y propuesta previa al ingreso

**Files:**
- Create: `docs/examples/synthetic-journey/cellar.md`
- Create: `docs/examples/synthetic-journey/proposal.md`

**Interfaces:**
- Consumes: IDs, roles y secuencia de Task 1; `templates/cellar/README.md`; `templates/idea/README.md`.
- Produces: la fuente del portfolio ficticio y la historia documentada desde captura hasta admisión.

- [ ] **Step 1: Instanciar `cellar.md` sin agregar campos a la plantilla**

Resolver todos los marcadores con datos ficticios. Hacer que `initiativeIndexRef` apunte a `./README.md#índice-de-iniciativas`, que las referencias de almacenamiento y recuperación se declaren conceptuales y no implementadas, y que la autoridad de acceso no afirme permisos ejecutables.

- [ ] **Step 2: Instanciar `proposal.md` con decisiones separadas**

Usar `synthetic-submission-001`, conservar una explicación original ficticia, identificar preguntas asesinas y distinguir estas revisiones y decisiones: documento `proposal-r1`, OK de envío `send-decision-001`, consejo `council-report-001` sobre `proposal-r1` y admisión `admission-decision-001` posterior al reporte. Referenciar `synthetic-initiative-001` solo desde la sección posterior al ingreso.

- [ ] **Step 3: Probar marcadores, autoridad e identidad**

Run:

```bash
! grep -R -n '{{[^}]*}}' docs/examples/synthetic-journey/cellar.md docs/examples/synthetic-journey/proposal.md
grep -F 'send-decision-001' docs/examples/synthetic-journey/proposal.md
grep -F 'council-report-001' docs/examples/synthetic-journey/proposal.md
grep -F 'admission-decision-001' docs/examples/synthetic-journey/proposal.md
grep -F 'synthetic-initiative-001' docs/examples/synthetic-journey/proposal.md
```

Expected: sin marcadores; las cuatro referencias están presentes y son distintas.

- [ ] **Step 4: Commit**

```bash
git add docs/examples/synthetic-journey/cellar.md docs/examples/synthetic-journey/proposal.md
git commit -m "docs: instancia ingreso sintético"
```

### Task 3: Instanciar iniciativa y FinOps con las plantillas de base

**Files:**
- Create: `docs/examples/synthetic-journey/initiative.md`
- Create: `docs/examples/synthetic-journey/finops.md`

**Interfaces:**
- Consumes: Task 1, Task 2, `templates/initiative/README.md` y `templates/finops/README.md` sin modificar.
- Produces: el contexto final de la misma iniciativa y la separación entre estimación, presupuesto y gasto real.

- [ ] **Step 1: Instanciar la plantilla vigente de iniciativa**

Usar `synthetic-initiative-001`, nombre final «Rutas frescas», `kind=project`, `status=graduated` y `codeRef=no existe`. Mantener el mismo ID que la propuesta admitida y referenciar desde las fuentes de trabajo las decisiones y evidencias narradas en `README.md`; no agregar todavía los campos ausentes de la plantilla.

- [ ] **Step 2: Instanciar FinOps sin inventar gasto real**

Usar arquitectura `reference-architecture-r1`, estimación `finops-r1`, dos escenarios ficticios, presupuesto acotado `budget-decision-001` para exploración y gasto real «no incurrido ni conciliado». Declarar que las cifras son datos sintéticos y que una alerta no es un límite duro.

- [ ] **Step 3: Probar continuidad y separación de decisiones**

Run:

```bash
! grep -R -n '{{[^}]*}}' docs/examples/synthetic-journey/initiative.md docs/examples/synthetic-journey/finops.md
grep -F 'synthetic-initiative-001' docs/examples/synthetic-journey/initiative.md docs/examples/synthetic-journey/finops.md
grep -F 'budget-decision-001' docs/examples/synthetic-journey/finops.md
grep -F 'no incurrido ni conciliado' docs/examples/synthetic-journey/finops.md
grep -F 'no es un límite duro' docs/examples/synthetic-journey/finops.md
```

Expected: sin marcadores y todas las afirmaciones requeridas presentes.

- [ ] **Step 4: Commit**

```bash
git add docs/examples/synthetic-journey/initiative.md docs/examples/synthetic-journey/finops.md
git commit -m "docs: instancia iniciativa y FinOps sintéticos"
```

### Task 4: Registrar cobertura de base y contraejemplos

**Files:**
- Create: `docs/examples/synthetic-journey/coverage.md`

**Interfaces:**
- Consumes: los cuatro artefactos de Tasks 2 y 3 y los 28 campos conceptuales de `docs/initiative-model.md`.
- Produces: una fila trazable por campo, diez contraejemplos y la lista de brechas previa a cualquier cambio de plantilla.

- [ ] **Step 1: Crear la matriz de campos**

Usar las nueve columnas definidas por el diseño. Incluir exactamente estos requisitos: `cellarId`, `initiativeId`, `displayName`, `kind`, `ownerRef`, `productOwnerRef`, `captureRef`, `submissionRef`, `ideaDocumentRef`, `councilReportRef`, `admissionDecisionRef`, `referenceArchitectureRef`, `finopsRef`, `budgetDecisionRef`, `mission`, `vision`, `lifecycleState`, `workStatusRef`, `explorationRef`, `definitionRef`, `decisionRefs`, `evidenceRefs`, `governanceRef`, `codeRef`, `planningRef`, `backlogRef`, `handoffRef` y `revisionRef`.

Cada resultado debe comenzar con `Base:` y clasificarse como `cubierto`, `brecha de plantilla`, `decisión pendiente` o `no aplicable`, con fundamento. Como mínimo, registrar como brechas de la plantilla general los campos ausentes o ambiguos `displayName`, `productOwnerRef`, `captureRef`, `submissionRef`, `ideaDocumentRef`, `councilReportRef`, `admissionDecisionRef`, `finopsRef`, `workStatusRef`, `explorationRef`, `definitionRef` y `revisionRef`; no corregirlos todavía.

- [ ] **Step 2: Documentar los diez contraejemplos del diseño**

Para cada uno, registrar entrada alterada, fallo esperado, fuente que lo detecta y alcance no demostrado. Incluir explícitamente el renombre a «Rutas frescas» sin cambio de ID, la actualización basada en revisión obsoleta y la interrupción de graduación sin dos planificaciones activas.

- [ ] **Step 3: Verificar cobertura nominal y preservación de brechas**

Run:

```bash
for field in cellarId initiativeId displayName kind ownerRef productOwnerRef captureRef submissionRef ideaDocumentRef councilReportRef admissionDecisionRef referenceArchitectureRef finopsRef budgetDecisionRef mission vision lifecycleState workStatusRef explorationRef definitionRef decisionRefs evidenceRefs governanceRef codeRef planningRef backlogRef handoffRef revisionRef; do grep -F "\`$field\`" docs/examples/synthetic-journey/coverage.md >/dev/null || exit 1; done
test "$(grep -c '^| CE-' docs/examples/synthetic-journey/coverage.md)" -eq 10
grep -F 'Base: brecha de plantilla' docs/examples/synthetic-journey/coverage.md
```

Expected: exit `0`, diez filas `CE-` y al menos una brecha de base visible.

- [ ] **Step 4: Commit**

```bash
git add docs/examples/synthetic-journey/coverage.md
git commit -m "docs: registra cobertura inicial de Cellar"
```

### Task 5: Alinear la plantilla general de iniciativa

**Files:**
- Modify: `templates/initiative/README.md`

**Interfaces:**
- Consumes: las brechas de base de Task 4.
- Produces: una plantilla que representa todos los campos propios de iniciativa sin duplicar sus fuentes referenciadas.

- [ ] **Step 1: Hacer explícita identidad, autoridad y revisión**

En la tabla `Identidad`, conservar `initiativeId`, `kind`, `cellarId` y `codeRef`; agregar `displayName`, cambiar `owner` por `ownerRef`, cambiar `status` por `lifecycleState` y agregar `productOwnerRef` y `revisionRef`. Indicar que el PO puede estar pendiente mientras sea idea y que la revisión identifica el contexto activo, no el formato de persistencia.

- [ ] **Step 2: Agregar procedencia del ingreso**

Crear una tabla `Procedencia` con `captureRef`, `submissionRef`, `ideaDocumentRef`, `councilReportRef` y `admissionDecisionRef`. Explicar que son referencias a sus fuentes y no copias editables.

- [ ] **Step 3: Agregar preparación y evolución**

Crear una tabla `Preparación y evolución` con `referenceArchitectureRef`, `finopsRef`, `budgetDecisionRef`, `workStatusRef`, `explorationRef` y `definitionRef`. Mantener `planningRef`, `backlogRef`, `decisionRefs`, `evidenceRefs`, `handoffRef` y `governanceRef` en `Fuentes de trabajo`, usando sus nombres conceptuales exactos.

- [ ] **Step 4: Verificar presencia y ausencia de semántica antigua**

Run:

```bash
for field in displayName ownerRef productOwnerRef lifecycleState revisionRef captureRef submissionRef ideaDocumentRef councilReportRef admissionDecisionRef referenceArchitectureRef finopsRef budgetDecisionRef workStatusRef explorationRef definitionRef; do grep -F "\`$field\`" templates/initiative/README.md >/dev/null || exit 1; done
! grep -F '| `owner` |' templates/initiative/README.md
! grep -F '| `status` |' templates/initiative/README.md
```

Expected: todos los nombres conceptuales presentes; `owner` y `status` ya no aparecen como campos ambiguos.

- [ ] **Step 5: Commit**

```bash
git add templates/initiative/README.md
git commit -m "docs: alinea plantilla de iniciativa con el modelo"
```

### Task 6: Revalidar el caso y publicar el veredicto

**Files:**
- Modify: `docs/examples/synthetic-journey/initiative.md`
- Modify: `docs/examples/synthetic-journey/coverage.md`
- Modify: `docs/examples/synthetic-journey/README.md`
- Modify: `README.md`

**Interfaces:**
- Consumes: la plantilla alineada de Task 5 y toda la evidencia de base.
- Produces: el caso final sin marcadores, la comparación base/final y el estado actualizado del producto.

- [ ] **Step 1: Reinstanciar `initiative.md` desde la plantilla alineada**

Agregar los nuevos campos con referencias a las fuentes ya existentes. Mantener `synthetic-cellar-001 + synthetic-initiative-001`, registrar `productOwnerRef=synthetic-role-product-owner`, separar `lifecycleState=graduated` de `workStatusRef` con estado `planned` y conservar el renombre como historia, no como identidad.

- [ ] **Step 2: Actualizar la matriz sin borrar la evidencia inicial**

En cada fila afectada, conservar `Base: brecha de plantilla` y agregar `Final: cubierto` con la referencia exacta a la plantilla y al caso. Las brechas que dependan de contratos ejecutables o decisiones externas deben seguir como pendientes y no convertirse en cubiertas por redacción.

- [ ] **Step 3: Emitir el veredicto del caso**

En el README del caso, separar `Hechos comprobados`, `Brechas pendientes`, `Hipótesis` y `Operaciones necesarias para contratos futuros`. Enumerar sin elegir representación: registrar, leer por identidad y revisión, actualizar con detección de conflicto, transicionar con autoridad, resolver referencias y reanudar una graduación interrumpida.

- [ ] **Step 4: Actualizar el estado del producto**

En el README raíz, enlazar el caso, reemplazar la afirmación de que la plantilla general no representa todo el modelo por el resultado demostrado y aclarar que el modelo sigue propuesto. Sustituir el «Próximo entregable propuesto» ya realizado por el próximo paso propuesto: diseñar contratos independientes del almacenamiento usando las operaciones derivadas, sujeto a autoridad y aprobación posteriores.

- [ ] **Step 5: Ejecutar la verificación final**

Run:

```bash
! grep -R -n '{{[^}]*}}' docs/examples/synthetic-journey
test -f docs/examples/synthetic-journey/README.md
test -f docs/examples/synthetic-journey/cellar.md
test -f docs/examples/synthetic-journey/proposal.md
test -f docs/examples/synthetic-journey/initiative.md
test -f docs/examples/synthetic-journey/finops.md
test -f docs/examples/synthetic-journey/coverage.md
for link in $(grep -RhoE '\]\(\./[^)#]+' docs/examples/synthetic-journey | sed 's/^](//'); do test -e "docs/examples/synthetic-journey/$link" || exit 1; done
grep -F 'Base: brecha de plantilla' docs/examples/synthetic-journey/coverage.md
grep -F 'Final: cubierto' docs/examples/synthetic-journey/coverage.md
grep -F 'synthetic-initiative-001' docs/examples/synthetic-journey/proposal.md docs/examples/synthetic-journey/initiative.md docs/examples/synthetic-journey/finops.md
grep -F 'lifecycleState' docs/examples/synthetic-journey/initiative.md
grep -F 'workStatusRef' docs/examples/synthetic-journey/initiative.md
grep -F 'synthetic-journey' README.md
git diff --check
```

Expected: todos los comandos salen con `0`; las brechas históricas y su cobertura final siguen visibles; no hay marcadores ni errores de whitespace.

- [ ] **Step 6: Revisar el diff contra el diseño**

Run:

```bash
git diff b33adcc -- README.md docs/initiative-model.md templates docs/examples docs/superpowers
```

Expected: solo documentación dentro del alcance; `docs/initiative-model.md` permanece sin cambios salvo que una contradicción demostrada haya exigido detenerse y revisar previamente este plan.

- [ ] **Step 7: Commit**

```bash
git add README.md docs/examples/synthetic-journey/README.md docs/examples/synthetic-journey/initiative.md docs/examples/synthetic-journey/coverage.md
git commit -m "docs: publica validación sintética de Cellar"
```

