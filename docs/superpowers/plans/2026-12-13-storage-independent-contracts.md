# Storage-Independent Cellar Contracts Documentation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Validar documentalmente la propuesta de contratos independientes del almacenamiento, publicar trazas y escenarios de conformidad reproducibles y enlazarlos desde las fuentes vigentes sin implementar un contrato ejecutable.

**Architecture:** La especificación aprobada sigue siendo la única fuente editable de la semántica. Un ejemplo derivado bajo `docs/examples/synthetic-contracts/` aplica sus seis operaciones al recorrido sintético y registra cobertura y contraejemplos; los documentos existentes solo enlazan esa propuesta y su evidencia, sin copiar reglas. Esta etapa termina en un veredicto documental y decisiones humanas pendientes.

**Tech Stack:** Markdown, Git y utilidades POSIX disponibles en macOS (`grep`, `test`, `sed`).

**Spec:** `docs/superpowers/specs/2026-12-13-storage-independent-contracts-design.md`

## Global Constraints

- No implementar backend, protocolo, esquema persistente, CLI, proveedor, endpoints ni tipos ejecutables.
- No congelar serialización, URI de referencias, formato de IDs o representación de revisiones.
- La especificación es la única fuente editable de la semántica; las trazas y matrices son evidencia derivada.
- Mantener separados producto reutilizable, datos sintéticos y decisiones de una instancia.
- Toda evidencia nueva debe declararse ficticia y no operativa.
- Cellar conserva identidad, revisión activa y puntero de planificación activa; Blends conserva las reglas generales del método.
- No presentar la validación documental como prueba de permisos, aislamiento, atomicidad o recuperación ejecutables.
- No modificar Blends, Brix, VCX ni una instancia desde este repositorio.
- No abrir PR ni ejecutar este plan sin autorización humana posterior sobre su revisión exacta.

## Review Focus

- Una actualización desde `initiative-r2` cuando `initiative-r3` es activa debe producir `revision-conflict` sin sucesora; Task 2 lo fija en `SC-08`.
- Reusar un `operationId` con otra intención debe producir `idempotency-conflict`; Task 2 lo fija en `SC-12`.
- Un corte en cada estado de graduación debe reanudar la misma operación sin dos planificaciones activas; Task 2 lo fija en `SC-10` y `SC-13`.
- Permiso técnico y autoridad de dominio deben fallar de forma independiente; Task 2 lo fija en `SC-15`.
- Una reserva externa huérfana no debe convertirse en planificación activa ni bloquear la recuperación; Task 2 lo fija en `SC-16`.

---

### Task 1: Trazar las seis operaciones sobre el caso sintético

**Files:**
- Create: `docs/examples/synthetic-contracts/README.md`

**Interfaces:**
- Consumes: la especificación `d63aa4a`, `docs/examples/synthetic-journey/README.md`, `docs/examples/synthetic-journey/initiative.md` y `docs/examples/synthetic-journey/coverage.md`.
- Produces: seis trazas conceptuales con entradas, revisión esperada, autoridad, referencias, resultado, recibo y límites; Task 2 las usa como preparación de escenarios.

- [ ] **Step 1: Confirmar la línea base y la ausencia del artefacto**

Run:

```bash
git cat-file -e d63aa4a^{commit}
test ! -e docs/examples/synthetic-contracts/README.md
grep -F 'caseRevision' docs/examples/synthetic-journey/README.md
```

Expected: las tres comprobaciones terminan con exit `0`; la última muestra `synthetic-case-r2`.

- [ ] **Step 2: Crear el aviso, procedencia y reglas de lectura del ejemplo**

Crear `docs/examples/synthetic-contracts/README.md` con:

- el aviso exacto `Caso completamente ficticio; no representa una instancia, contrato ejecutable ni autorización real`;
- `designRevision=d63aa4a` y `caseRevision=synthetic-case-r2`;
- enlaces a la especificación, al recorrido y a su cobertura;
- una declaración de que el documento es evidencia derivada y no otra fuente de semántica o datos;
- una nota de que los nombres de operaciones y valores son conceptuales, no payloads, rutas, comandos ni esquema.

- [ ] **Step 3: Escribir la traza de registro**

Agregar `## OP-01 · Registrar iniciativa admitida` con:

- entrada: `synthetic-cellar-001`, `synthetic-submission-001`, `proposal-r1`, `council-report-001` y `admission-decision-001`;
- autoridad: `synthetic-role-portfolio-owner`, distinguida del principal técnico ficticio;
- clave de efecto: Cellar más decisión de admisión;
- resultado: Cellar asigna `synthetic-initiative-001` y publica `initiative-r1`, `kind=idea`, `lifecycleState=registered`;
- reintento: misma identidad y revisión; otra intención con el mismo ID falla;
- contraejemplo: reporte de consejo sin decisión posterior no registra.

- [ ] **Step 4: Escribir las trazas de lectura y actualización**

Agregar:

- `## OP-02 · Leer identidad y revisión`, leyendo exactamente `synthetic-cellar-001 + synthetic-initiative-001 + initiative-r3` y sin sustituirla por `initiative-r4`;
- `## OP-03 · Actualizar desde revisión esperada`, con un caso favorable conceptual desde `initiative-r2` a `initiative-r3` y el conflicto CE-08 cuando `initiative-r3` ya es activa;
- en OP-03, declarar que identidad, ciclo, graduación y planificación no son parche genérico.

- [ ] **Step 5: Escribir las trazas de transición y resolución**

Agregar:

- `## OP-04 · Transicionar lifecycleState`, usando la autorización `budget-decision-001` para `registered → exploring`, con perfil adoptado referenciado pero no copiado;
- `## OP-05 · Resolver referencia verificable`, usando `gate-evidence-001`, `definition-r1` y un contraejemplo mutable o roto equivalente a CE-09;
- resultados `verified`, `declared-only`, `integrity-mismatch` y `not-found-or-hidden`, definidos solo por enlace a la especificación.

- [ ] **Step 6: Escribir la traza de graduación y reanudación**

Agregar `## OP-06 · Aplicar o reanudar graduación` con:

- identidad, `initiative-r3`, `graduation-decision-001`, `gate-evidence-001`, `definition-r1` y PO asignado;
- estados observables `accepted`, `validated`, `prepared` y `committed`;
- preparación idempotente de `planning-r1` como referencia todavía no activa;
- commit conjunto de `initiative-r4` y el único puntero activo a `planning-r1`;
- resultado de reintentar después de cada corte y tratamiento de una reserva huérfana;
- afirmación explícita de que la traza no demuestra atomicidad ejecutable.

- [ ] **Step 7: Verificar presencia, procedencia y ausencia de formato congelado**

Run:

```bash
test "$(grep -c '^## OP-0[1-6] ·' docs/examples/synthetic-contracts/README.md)" -eq 6
grep -F 'designRevision' docs/examples/synthetic-contracts/README.md
grep -F 'Caso completamente ficticio; no representa una instancia, contrato ejecutable ni autorización real' docs/examples/synthetic-contracts/README.md
grep -F 'no demuestra atomicidad ejecutable' docs/examples/synthetic-contracts/README.md
! grep -E 'application/json|openapi:|JSON Schema|CREATE TABLE|https?://[^ )]*/(api|v1)/' docs/examples/synthetic-contracts/README.md
```

Expected: seis operaciones, revisión y avisos presentes; no aparece una representación ejecutable o endpoint accidental.

- [ ] **Step 8: Commit**

```bash
git add -- docs/examples/synthetic-contracts/README.md
git commit -m "docs: traza operaciones sintéticas de Cellar" -- docs/examples/synthetic-contracts/README.md
```

### Task 2: Publicar la matriz documental de conformidad y recuperación

**Files:**
- Create: `docs/examples/synthetic-contracts/conformance.md`
- Modify: `docs/examples/synthetic-contracts/README.md`

**Interfaces:**
- Consumes: las seis trazas de Task 1 y los quince criterios de aceptación de la especificación.
- Produces: escenarios `SC-01` a `SC-16`, errores esperados y un veredicto limitado a cobertura documental; Task 3 enlaza este resultado.

- [ ] **Step 1: Comprobar que la matriz todavía no existe**

Run:

```bash
test ! -e docs/examples/synthetic-contracts/conformance.md
test "$(grep -c '^## OP-0[1-6] ·' docs/examples/synthetic-contracts/README.md)" -eq 6
```

Expected: exit `0`.

- [ ] **Step 2: Crear la estructura de la matriz**

Crear `conformance.md` con el mismo aviso ficticio de Task 1, una declaración de evidencia derivada y esta tabla:

| ID | Operación o invariante | Preparación sintética | Acción o corte | Resultado esperado | Error esperado | Alcance no demostrado |
|---|---|---|---|---|---|---|

La columna `Error esperado` usa los conceptos exactos de la especificación o `N/A` para resultados favorables. La columna final impide presentar la matriz como ejecución.

- [ ] **Step 3: Registrar `SC-01` a `SC-09`**

Crear una fila por estos criterios:

- `SC-01`: renombre o movimiento conserva identidad;
- `SC-02`: mismo `initiativeId` en otro Cellar no es equivalente;
- `SC-03`: consejo sin admisión devuelve `decision-not-applicable` o no permite registrar;
- `SC-04`: FinOps sin presupuesto no permite explorar;
- `SC-05`: alerta no sustituye límite ni decisión;
- `SC-06`: `graduated` y `planned` siguen dimensiones distintas;
- `SC-07`: asignar PO conserva `ownerRef`;
- `SC-08`: revisión obsoleta devuelve `revision-conflict` sin sucesora;
- `SC-09`: referencia rota o mutable devuelve `reference-not-verifiable` o `integrity-mismatch`.

Cada fila enlaza el `CE-` correspondiente de `../synthetic-journey/coverage.md` cuando exista.

- [ ] **Step 4: Registrar cortes y concurrencia en `SC-10` a `SC-14`**

Agregar:

- `SC-10`: cortes tras `accepted`, `validated`, `prepared` y `committed` reanudan el mismo resultado;
- `SC-11`: repetir cada comando con el mismo ID e intención no duplica efectos;
- `SC-12`: mismo ID y otra intención devuelve `idempotency-conflict`;
- `SC-13`: dos graduaciones concurrentes producen como máximo un commit y una planificación activa;
- `SC-14`: timeout distingue `not-accepted`, `pending` y resultado desconocido para el consumidor, y exige repetir el mismo comando e ID.

- [ ] **Step 5: Registrar autoridad separada y reserva huérfana**

Agregar:

- `SC-15`: principal con permiso sin autoridad devuelve `authority-not-applicable`; decisión válida sin permiso técnico devuelve `forbidden`; ninguno produce efectos;
- `SC-16`: una reserva externa preparada y no referenciada permanece inactiva, puede reutilizarse por la misma intención y no bloquea el commit o recuperación aunque no pueda limpiarse.

- [ ] **Step 6: Agregar el veredicto documental**

Agregar secciones `Hechos comprobables en documentos`, `Brechas ejecutables`, `Decisiones humanas pendientes` y `Hipótesis`.

El veredicto debe:

- afirmar solo que las seis operaciones y dieciséis escenarios tienen semántica esperada trazable;
- negar expresamente que la matriz pruebe permisos, aislamiento, atomicidad, idempotencia o recuperación implementados;
- enlazar las decisiones abiertas de la especificación sin copiar su lista;
- indicar que elegir primera instancia, adaptador y perfil normativo requiere autoridad posterior.

- [ ] **Step 7: Enlazar la matriz desde el índice del ejemplo**

Agregar a `docs/examples/synthetic-contracts/README.md` una sección `## Artefactos y veredicto` que enlace `conformance.md`, lo identifique como matriz derivada y resuma el resultado sin copiar los dieciséis escenarios.

- [ ] **Step 8: Verificar cobertura nominal y errores críticos**

Run:

```bash
test "$(grep -c '^| SC-[0-9][0-9] |' docs/examples/synthetic-contracts/conformance.md)" -eq 16
grep -F 'SC-08' docs/examples/synthetic-contracts/conformance.md | grep -F 'revision-conflict'
grep -F 'SC-12' docs/examples/synthetic-contracts/conformance.md | grep -F 'idempotency-conflict'
grep -F 'SC-15' docs/examples/synthetic-contracts/conformance.md | grep -F 'authority-not-applicable' | grep -F 'forbidden'
grep -F 'SC-16' docs/examples/synthetic-contracts/conformance.md | grep -F 'inactiva'
grep -F 'no demuestra' docs/examples/synthetic-contracts/conformance.md
grep -F './conformance.md' docs/examples/synthetic-contracts/README.md
```

Expected: dieciséis filas exactas y todos los fallos de mayor riesgo visibles.

- [ ] **Step 9: Commit**

```bash
git add -- docs/examples/synthetic-contracts/README.md docs/examples/synthetic-contracts/conformance.md
git commit -m "docs: valida semántica de contratos de Cellar" -- docs/examples/synthetic-contracts/README.md docs/examples/synthetic-contracts/conformance.md
```

### Task 3: Integrar la propuesta sin crear fuentes paralelas

**Files:**
- Modify: `README.md`
- Modify: `docs/initiative-model.md`
- Modify: `docs/examples/synthetic-journey/README.md`

**Interfaces:**
- Consumes: la especificación y el veredicto de Task 2.
- Produces: rutas canónicas desde la presentación del producto, el modelo conceptual y el caso que originó las operaciones.

- [ ] **Step 1: Demostrar que los documentos todavía no enlazan la especificación**

Run:

```bash
! grep -F '2026-12-13-storage-independent-contracts-design.md' README.md
! grep -F '2026-12-13-storage-independent-contracts-design.md' docs/initiative-model.md
! grep -F '2026-12-13-storage-independent-contracts-design.md' docs/examples/synthetic-journey/README.md
```

Expected: las tres comprobaciones terminan con exit `0` antes de editar.

- [ ] **Step 2: Actualizar el estado y próximo paso del producto**

En `README.md`:

- enlazar la especificación y la validación sintética de contratos desde `Estado y contexto` o `Fuentes de trabajo y dependencias`;
- cambiar `Resultado actual y próximo paso propuesto` solo lo necesario para decir que existe una propuesta semántica pendiente de revisión y evidencia derivada;
- conservar explícito que no existen backend, protocolo, formato persistente, CLI ni controles ejecutables;
- no copiar operaciones, errores o decisiones abiertas.

- [ ] **Step 3: Enlazar el contrato desde el modelo mínimo**

En `docs/initiative-model.md`, al final de `Lectura, actualización y custodia`, enlazar la especificación como diseño posterior propuesto. Aclarar en una frase que el modelo sigue definiendo información y la especificación define comportamiento; ninguno constituye esquema o implementación.

- [ ] **Step 4: Enlazar el trabajo posterior desde el recorrido original**

En `docs/examples/synthetic-journey/README.md`, después de `Operaciones necesarias para contratos futuros`, agregar un párrafo que enlace:

- la especificación como propuesta posterior;
- `../synthetic-contracts/README.md` como aplicación derivada;
- `../synthetic-contracts/conformance.md` como matriz documental.

No cambiar el veredicto histórico ni presentar las revisiones externas fijadas como adoptadas.

- [ ] **Step 5: Verificar enlaces, fuente única y límites**

Run:

```bash
grep -F '2026-12-13-storage-independent-contracts-design.md' README.md
grep -F '2026-12-13-storage-independent-contracts-design.md' docs/initiative-model.md
grep -F '2026-12-13-storage-independent-contracts-design.md' docs/examples/synthetic-journey/README.md
grep -F '../synthetic-contracts/README.md' docs/examples/synthetic-journey/README.md
grep -F '../synthetic-contracts/conformance.md' docs/examples/synthetic-journey/README.md
test -f docs/superpowers/specs/2026-12-13-storage-independent-contracts-design.md
test -f docs/examples/synthetic-contracts/README.md
test -f docs/examples/synthetic-contracts/conformance.md
! grep -R -n '{{[^}]*}}' docs/examples/synthetic-contracts
git diff --check
```

Expected: todos los enlaces objetivo existen, no quedan marcadores y Git no informa errores de whitespace.

- [ ] **Step 6: Revisar que las fuentes enlazantes no dupliquen el catálogo**

Run:

```bash
! grep -F 'idempotency-conflict' README.md docs/initiative-model.md docs/examples/synthetic-journey/README.md
! grep -F 'operation-pending' README.md docs/initiative-model.md docs/examples/synthetic-journey/README.md
! grep -F 'identity-reservation-conflict' README.md docs/initiative-model.md docs/examples/synthetic-journey/README.md
```

Expected: los tres conteos son cero; el catálogo permanece solo en la especificación.

- [ ] **Step 7: Commit**

```bash
git add -- README.md docs/initiative-model.md docs/examples/synthetic-journey/README.md
git commit -m "docs: enlaza diseño de contratos de Cellar" -- README.md docs/initiative-model.md docs/examples/synthetic-journey/README.md
```

## Verificación final del plan ejecutado

La ejecución futura termina solo después de correr:

```bash
git diff --check origin/main...
test "$(grep -c '^## OP-0[1-6] ·' docs/examples/synthetic-contracts/README.md)" -eq 6
test "$(grep -c '^| SC-[0-9][0-9] |' docs/examples/synthetic-contracts/conformance.md)" -eq 16
grep -F 'no demuestra' docs/examples/synthetic-contracts/conformance.md
! grep -R -n '{{[^}]*}}' docs/examples/synthetic-contracts
git status --short
```

Expected: diff sin errores, seis operaciones, dieciséis escenarios, límites explícitos, ningún marcador y árbol limpio. Esta verificación acepta documentación; no demuestra conformidad ejecutable.
