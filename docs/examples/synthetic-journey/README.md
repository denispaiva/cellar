# Recorrido sintético de Cellar

**Caso completamente ficticio; no representa una instancia ni una autorización real.** Sus nombres, IDs, importes, decisiones y evidencias existen solo para comprobar el modelo documental de Cellar. Los identificadores ilustran relaciones y no proponen un formato normativo.

## Propósito de la validación

El caso sigue una propuesta ficticia para identificar tramos peatonales con sombra y comparar rutas. Permite comprobar continuidad desde su preparación hasta su graduación como proyecto, sin afirmar que el problema, la solución o sus resultados existan en el mundo real.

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
10. **Conducción.** `initiative-r4` es la revisión activa y referencia `planning-r1`, cuyo estado de trabajo es `planned`; `graduated` sigue siendo el antecedente del ciclo de vida.

## Interrupción y reanudación

El caso simula un corte después de conservar `graduation-decision-001` y antes de publicar `initiative-r4`. Durante el corte, `initiative-r3` sigue siendo la única revisión activa y no se publica `planning-r1`. Al reanudar, la operación comprueba que la revisión esperada continúa siendo `initiative-r3`, publica `initiative-r4` y activa una sola referencia de planificación. El documento describe el resultado requerido; no demuestra que exista todavía un control ejecutable de concurrencia o recuperación.

## Registros propios de este caso

Esta tabla es la fuente documental de las decisiones y evidencias sintéticas breves. Los documentos de iniciativa y FinOps las referencian; no mantienen una segunda redacción editable.

| Registro | Naturaleza | Revisión evaluada | Autoridad o productor | Alcance y límite |
|---|---|---|---|---|
| `send-decision-001` | Decisión | `proposal-r1` | Autor ficticio de la propuesta | Autoriza consulta al consejo, no ingreso |
| `council-report-001` | Asesoría | `proposal-r1` | Consejo ficticio | Recomienda y explicita incertidumbre; no aprueba |
| `admission-decision-001` | Decisión | `proposal-r1` y `council-report-001` | `synthetic-role-portfolio-owner` | Registra la idea, no autoriza exploración ni gasto |
| `reference-architecture-r1` | Modelo propuesto | `initiative-r1` | Brix ficticio | Base de estimación, no implementación aprobada |
| `budget-decision-001` | Decisión | `reference-architecture-r1` y `finops-r1` | `synthetic-role-portfolio-owner` | Autoriza solo la exploración y sus límites ficticios |
| `gate-evidence-001` | Evidencia sintética | `exploration-record-001` | Productor ficticio declarado | Sustenta la definición dentro del caso; no prueba hechos reales |
| `graduation-decision-001` | Decisión | `initiative-r3`, `definition-r1` y `gate-evidence-001` | `synthetic-role-portfolio-owner` | Gradúa y asigna PO; no autoriza otra fase o gasto |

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

Los enlaces a artefactos posteriores forman parte del índice previsto y quedarán resueltos al completar el caso.
