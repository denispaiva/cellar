# Recorrido sintético de Cellar

**Caso completamente ficticio; no representa una instancia ni una autorización real.** Sus nombres, IDs, importes, decisiones y evidencias existen solo para comprobar el modelo documental de Cellar. Los identificadores ilustran relaciones y no proponen un formato normativo.

## Propósito de la validación

El caso sigue una propuesta ficticia para identificar tramos peatonales con sombra y comparar rutas. Permite comprobar continuidad desde su preparación hasta su graduación como proyecto, sin afirmar que el problema, la solución o sus resultados existan en el mundo real.

| Metadato de validación | Valor |
|---|---|
| `caseRevision` | `synthetic-case-r2` |
| `baselineCoverageCommit` | `d792f73` |
| `alignedTemplateCommit` | `6768c23` |

## Línea base y procedencia

Las revisiones fijan la base reproducible evaluada. Una fotografía externa no equivale a adoptar su contenido ni otorga a Cellar autoridad para modificarlo.

| Fuente | Revisión exacta | Estado en este caso | Secciones utilizadas |
|---|---|---|---|
| Cellar | `b33adcc` | Producto local y diseño aprobado para esta validación; el modelo mínimo sigue propuesto | `README.md`, `docs/initiative-model.md` y las cuatro plantillas |
| [Interoperabilidad de VCX](https://github.com/denispaiva/vcx/blob/cb94b7fb58b1427d6413e1e17a71989a6fdefc4d/docs/architecture/interoperability.md) | `cb94b7fb58b1427d6413e1e17a71989a6fdefc4d` | Fotografía de validación; no adoptada por fijarla aquí | Contratos, fuentes canónicas y preparación de productos independientes |
| [Matriz de responsabilidades de VCX](https://github.com/denispaiva/vcx/blob/cb94b7fb58b1427d6413e1e17a71989a6fdefc4d/docs/architecture/responsibility-matrix.md) | `cb94b7fb58b1427d6413e1e17a71989a6fdefc4d` | Fotografía de validación; no adoptada por fijarla aquí | Método, conducción, Cellar, Blends y Brix |
| [Decisiones de VCX](https://github.com/denispaiva/vcx/blob/cb94b7fb58b1427d6413e1e17a71989a6fdefc4d/docs/decisions/README.md) | `cb94b7fb58b1427d6413e1e17a71989a6fdefc4d` | Fuente externa de autoridad; esta copia solo identifica la revisión consultada | VCX-D020, VCX-D029, VCX-D053 y VCX-D063 |
| [Ingreso de ideas de Blends](https://github.com/denispaiva/blends/blob/3ebef6775cda5a9c20e1694b0a0004b76c1807c1/docs/idea-intake.md) | `3ebef6775cda5a9c20e1694b0a0004b76c1807c1` | Fotografía de validación; no adoptada por fijarla aquí | Preparación, revisión humana, consejo y admisión |
| [Recorrido de idea a proyecto de Blends](https://github.com/denispaiva/blends/blob/3ebef6775cda5a9c20e1694b0a0004b76c1807c1/docs/idea-to-project.md) | `3ebef6775cda5a9c20e1694b0a0004b76c1807c1` | Fotografía de validación; no adoptada por fijarla aquí | Exploración, gate, graduación e interrupciones |

## Identidades ilustrativas

| Entidad o rol | Identidad estable | Nombre visible o función |
|---|---|---|
| Portfolio | `synthetic-cellar-001` | Álamo |
| Preparación | `synthetic-submission-001` | Propuesta previa al ingreso |
| Iniciativa | `synthetic-initiative-001` | «Mapa de sombra peatonal»; luego «Rutas frescas» |
| Responsable del portfolio | `synthetic-role-portfolio-owner` | Autoridad sobre propósito y decisiones mientras es idea |
| Product Owner | `synthetic-role-product-owner` | Autoridad asignada al graduar el proyecto |

El cambio de nombre visible no cambia la pareja de identidad `synthetic-cellar-001 + synthetic-initiative-001`.

## Recorrido

1. **Preparación.** `synthetic-submission-001` conserva la captura `capture-r1`, sus fuentes ficticias y el documento `proposal-r1`; todavía no integra el portfolio.
2. **Autorización de consulta.** `send-decision-001` autoriza enviar exactamente `proposal-r1` al consejo y no autoriza su ingreso.
3. **Consejo.** `council-report-001` asesora sobre `proposal-r1`, declara sus límites y no constituye evidencia externa ni aprobación.
4. **Admisión.** `admission-decision-001`, emitida después de revisar el reporte, admite la propuesta en `synthetic-cellar-001` y relaciona la preparación con `synthetic-initiative-001`.
5. **Registro.** `initiative-r1` publica la misma identidad con `kind=idea` y `lifecycleState=registered`.
6. **Arquitectura y FinOps.** `reference-architecture-r1` sustenta `finops-r1`; ambos son propuestas. Sus escenarios no autorizan gasto ni cambian el ciclo de vida.
7. **Exploración.** `budget-decision-001` autoriza un alcance ficticio y acotado. `initiative-r2` pasa a `exploring` y referencia `exploration-record-001`.
8. **Gate.** `definition-r1` y `gate-evidence-001` permiten publicar `initiative-r3` como `gate-ready`; esa preparación no la convierte por sí sola en proyecto.
9. **Graduación.** `graduation-decision-001` evalúa `initiative-r3`, conserva la identidad, asigna `synthetic-role-product-owner` y autoriza `kind=project` con `lifecycleState=graduated`.
10. **Conducción.** `initiative-r4` es la revisión activa y referencia [`planning-r1`](#planificación-sintética); `graduated` sigue siendo el antecedente del ciclo de vida.

## Exploración sintética

`exploration-record-001` pertenece a `initiative-r2` y registra solo resultados inventados para comprobar el recorrido.

- **Alcance autorizado:** `budget-decision-001` limita la exploración a `scenario-manual-r1`, `synthetic-period-001` y 10 UMS; no autoriza el prototipo de 24 UMS.
- **Capacidad:** comparación documental de observaciones y comprensión ficticias; no existe producto, servicio, equipo de campo o fuente de datos real.
- **Bloqueos:** datos, participantes, tarifas, permisos y exactitud reales permanecen ausentes. Bloquean una validación real, no el recorrido puramente sintético.

### Preguntas decisivas y resultados sintéticos

| Pregunta | Resultado sintético | Evidencia referenciada | Consecuencia dentro del caso |
|---|---|---|---|
| ¿La sombra cambia lo suficiente entre alternativas? | Cuatro de seis tramos inventados superan el umbral ficticio definido antes de observarlos | `synthetic-observation-r1` | Permite evaluar comunicación de incertidumbre; no prueba variación real |
| ¿Puede comunicarse incertidumbre sin parecer garantía? | Una primera redacción fue malinterpretada por dos de cinco participantes ficticios; una revisión con rango y aviso fue interpretada correctamente por cinco de cinco | `synthetic-interpretation-r1` y `synthetic-interpretation-r2` | Conserva la segunda redacción como condición de definición |
| ¿La alternativa manual alcanza el aprendizaje con menor costo? | La comparación manual cubre las preguntas por 8 UMS frente a 24 UMS del prototipo ficticio | [`finops.md#escenarios-y-supuestos`](./finops.md#escenarios-y-supuestos) | Descarta el prototipo para la primera validación |

### Resultados sintéticos

El registro responde las tres preguntas dentro del escenario, consume 8 de las 10 UMS ficticias autorizadas y conserva la incertidumbre. No se incurrió gasto real ni se obtuvo evidencia externa. `gate-evidence-001` resume estos resultados sin ampliar su alcance.

## Definición sintética

`definition-r1` se construye sobre `exploration-record-001` y no reemplaza sus evidencias.

- **Propuesta de valor:** comparar rutas ficticias por rango de sombra y procedencia, mostrando la incertidumbre antes de cualquier elección.
- **Vía de validación:** repetir primero la alternativa manual con criterios definidos y comprobar que la persona distingue estimación de garantía.
- **Alternativas:** no intervenir, publicar información estática o construir un prototipo. La definición elige la prueba manual como menor costo suficiente.
- **Definición acotada:** una comparación documental de un área y horario sintéticos; excluye recomendaciones reales, operación y despliegue.
- **Criterio de gate:** cada pregunta decisiva tiene resultado y evidencia sintéticos, el escenario permanece dentro del presupuesto autorizado y los bloqueos reales se declaran como límites, no como hechos resueltos.

## Planificación sintética

Esta sección es la única fuente editable del estado de trabajo del caso.

| Campo | Valor |
|---|---|
| `planningId` | `planning-r1` |
| `workStatus` | `planned` |
| `ownerRef` | `synthetic-role-product-owner` |
| `sourceRevision` | `initiative-r4` |
| `scope` | Preparar la validación documental limitada por `definition-r1`; no operar un producto real |

## Interrupción y reanudación

El caso simula un corte después de conservar `graduation-decision-001` y antes de publicar `initiative-r4`. Durante el corte, `initiative-r3` sigue siendo la única revisión activa y no se publica `planning-r1`. Al reanudar, la operación comprueba que la revisión esperada continúa siendo `initiative-r3`, publica `initiative-r4` y activa una sola referencia de planificación. El documento describe el resultado requerido; no demuestra que exista todavía un control ejecutable de concurrencia o recuperación.

## Registros propios de este caso

Esta sección es la fuente documental de las decisiones, la asesoría y la evidencia sintética breve. Las vistas de propuesta, iniciativa y FinOps las enlazan; cualquier resumen fuera de aquí es derivado y no se edita de forma independiente.

### send-decision-001

- **Fecha sintética:** 2026-01-02.
- **Autoridad:** `synthetic-author-001`.
- **Revisión evaluada:** `proposal-r1`.
- **Veredicto:** autorizar la consulta al consejo.
- **Fundamento:** obtener asesoría sobre incertidumbre y alternativa de menor costo antes de decidir ingreso.
- **Evidencia:** revisión humana ficticia de `proposal-r1`.
- **Riesgos pendientes:** fuentes y beneficiarios reales no verificados.
- **No autoriza:** ingreso, exploración, gasto o graduación.

### council-report-001

- **Fecha sintética:** 2026-01-03.
- **Productor:** consejo ficticio.
- **Revisión analizada:** `proposal-r1`.
- **Hallazgo:** la propuesta no define todavía un umbral de diferencia ni demuestra que un prototipo aporte más aprendizaje que la observación manual.
- **Recomendación:** si la propuesta ingresa, explorar primero la alternativa manual y probar la comprensión de la incertidumbre.
- **Límites:** asesoría basada solo en material sintético; no es evidencia externa, admisión ni autorización de gasto.

### admission-decision-001

- **Fecha sintética:** 2026-01-04.
- **Autoridad:** `synthetic-role-portfolio-owner`.
- **Revisión evaluada:** `proposal-r1` y `council-report-001`.
- **Veredicto:** admitir la propuesta y asignar `synthetic-initiative-001` dentro de `synthetic-cellar-001`.
- **Fundamento:** conservar identidad y contexto mientras se evalúa la alternativa manual recomendada.
- **Evidencia:** propuesta revisada y asesoría con límites explícitos.
- **Riesgos pendientes:** problema, datos y personas reales sin verificar.
- **No autoriza:** exploración, presupuesto, producto o graduación.

### budget-decision-001

- **Fecha sintética:** 2026-01-06.
- **Autoridad:** `synthetic-role-portfolio-owner`.
- **Revisión evaluada:** `initiative-r1`, `reference-architecture-r1` y `finops-r1`.
- **Veredicto:** autorizar `scenario-manual-r1` durante `synthetic-period-001`, con límite documental de 10 UMS.
- **Fundamento:** es la alternativa de menor costo que puede responder las preguntas decisivas del caso.
- **Evidencia:** comparación de escenarios de [`finops-r1`](./finops.md#escenarios-y-supuestos).
- **Riesgos pendientes:** unidades, tarifas y esfuerzo son inventados; no existe enforcement.
- **No autoriza:** `scenario-prototype-r1`, dinero real, ampliación, despliegue o fase posterior.

### gate-evidence-001

- **Fecha sintética:** 2026-01-08.
- **Productor:** `synthetic-exploration-producer`.
- **Origen:** [`exploration-record-001`](#exploración-sintética), incluidas `synthetic-observation-r1` y `synthetic-interpretation-r2`.
- **Afirmación sustentada:** dentro del escenario ficticio, la alternativa manual responde las tres preguntas decisivas y permite construir `definition-r1` sin usar el prototipo.
- **Límites:** no sustenta eficacia, costo, seguridad o necesidad reales y no constituye aprobación.

### graduation-decision-001

- **Fecha sintética:** 2026-01-09.
- **Autoridad:** `synthetic-role-portfolio-owner`.
- **Revisión evaluada:** `initiative-r3`, `definition-r1` y `gate-evidence-001`.
- **Veredicto:** graduar la misma identidad a `kind=project`, publicar el nombre visible «Rutas frescas» y asignar `synthetic-role-product-owner`.
- **Fundamento:** el gate sintético tiene preguntas respondidas, alternativa elegida y límites explícitos.
- **Evidencia:** `gate-evidence-001` y definición acotada.
- **Riesgos pendientes:** validación real ausente y reparto detallado entre responsable y PO pendiente.
- **No autoriza:** gasto, operación real, otra fase o sustitución de `ownerRef`.

## Índice de iniciativas

El índice identifica y localiza; el estado completo pertenece a la fuente de la iniciativa.

| `cellarId + initiativeId` | Fuente canónica del contexto activo |
|---|---|
| `synthetic-cellar-001 + synthetic-initiative-001` | [`initiative.md`](./initiative.md) |

## Artefactos del caso

- [`cellar.md`](./cellar.md): identidad y custodia del portfolio ficticio.
- [`proposal.md`](./proposal.md): preparación, consejo y admisión.
- [`initiative.md`](./initiative.md): contexto activo de la iniciativa.
- [`finops.md`](./finops.md): estimación y presupuesto separados.
- [`coverage.md`](./coverage.md): matriz, contraejemplos y veredicto.

Los enlaces forman parte del índice del caso y deben resolver dentro de esta carpeta.

## Veredicto de la validación

### Hechos comprobados

- Los 28 campos conceptuales del modelo mínimo tienen una fila trazable en [`coverage.md`](./coverage.md).
- La línea base dejó 14 brechas de representación en la plantilla general; la plantilla alineada y [`initiative.md`](./initiative.md) exponen esas referencias sin mover sus fuentes propietarias.
- `synthetic-cellar-001 + synthetic-initiative-001` permanece estable al renombrar, explorar y graduar.
- `lifecycleState=graduated` y el estado referenciado por `workStatusRef` son dimensiones distintas y tienen fuentes separadas.
- Consulta al consejo, reporte, admisión, presupuesto y graduación quedan como decisiones o asesorías diferentes, con revisiones y límites explícitos.
- Los diez contraejemplos tienen un fallo documental esperado. Esto demuestra cobertura del caso, no controles ejecutables.

### Brechas pendientes

- No existen contratos ejecutables para identidad, revisiones, autoridad, integridad referencial o transiciones.
- No se han demostrado aislamiento entre instancias, permisos, detección de conflictos, recuperación ni idempotencia.
- El traspaso detallado de competencias entre `ownerRef` y `productOwnerRef` sigue dependiendo de una decisión externa.
- Las revisiones fijadas de VCX y Blends son fotografías reproducibles; este caso no las adopta ni resuelve su evolución.

### Hipótesis

- La estructura documental podría servir como entrada para contratos portables, pero el caso no demuestra qué formato o adaptador conviene.
- Una interfaz futura podría aplicar las mismas reglas desde CLI y conversación, pero no existe evidencia para elegir esos adaptadores.
- La interrupción descrita parece recuperable bajo comparación de revisión; falta probarla sobre un almacenamiento autorizado.

### Operaciones necesarias para contratos futuros

1. Registrar una iniciativa admitida preservando `submissionRef` y asignando identidad dentro de `cellarId`.
2. Leer una iniciativa por identidad compuesta y `revisionRef`.
3. Actualizar desde una revisión esperada y rechazar conflictos sin sobrescribir otra revisión.
4. Transicionar `lifecycleState` solo con autoridad, decisión y evidencia aplicables a la revisión evaluada.
5. Resolver y comprobar referencias sin convertir el índice o la matriz en fuentes paralelas.
6. Reanudar una graduación interrumpida sin duplicar la iniciativa ni activar dos planificaciones.

Estas operaciones describen comportamiento observable. No eligen protocolo, backend, formato persistente ni separación ejecutable de custodia y conducción.
