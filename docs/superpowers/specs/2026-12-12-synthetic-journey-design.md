# Diseño de validación del recorrido sintético de Cellar

Fecha: 2026-12-12. Estado: propuesta para aprobación. Este documento diseña una validación documental; no aprueba un contrato ejecutable, una instancia real ni una tecnología de almacenamiento.

## Intención

Validar que el modelo mínimo y las plantillas de Cellar pueden representar, sin fuentes editables paralelas, el recorrido completo de una propuesta ficticia: preparación, consejo, admisión, registro como idea, FinOps, exploración, gate y graduación a proyecto.

La validación debe producir evidencia concreta de las brechas documentales antes de definir formatos de máquina, interfaces o almacenamiento. El resultado esperado es saber qué campos y relaciones ya están cubiertos, cuáles requieren ajustar las plantillas y qué decisiones siguen abiertas.

## Objetivos

- Instanciar un caso inequívocamente sintético usando las plantillas vigentes.
- Trazar cada dato conceptual del modelo mínimo hasta una fuente editable, una autoridad y el momento en que aparece.
- Comprobar identidad estable, procedencia, revisiones y continuidad entre propuesta, idea y proyecto.
- Separar el ciclo de vida de la iniciativa del estado de su trabajo.
- Probar contraejemplos que podrían atravesar los controles documentales.
- Ajustar las plantillas solo cuando el caso demuestre una ausencia o ambigüedad material.
- Dejar una base suficiente para diseñar posteriormente contratos independientes del almacenamiento.

## No objetivos

- Elegir backend, protocolo, CLI, librería, proveedor o formato persistente.
- Crear una instancia operativa de Cellar o adoptar el caso como portfolio real.
- Implementar permisos, aislamiento, concurrencia o recuperación; solo precisar qué deberán demostrar.
- Cambiar el método de Blends, las capacidades de Brix o las decisiones compartidas de VCX.
- Convertir las plantillas de autoría en configuración activa o esquemas ejecutables.
- Resolver el traspaso completo de autoridad entre responsable del portfolio y PO si el caso confirma que sigue siendo una decisión externa pendiente.

## Antiobjetivos

El trabajo se considerará fallido aunque los documentos parezcan completos si:

- inventa aprobaciones, evidencia, importes o capacidades técnicas;
- duplica un mismo dato en dos fuentes editables sin declarar cuál prevalece;
- usa nombres, rutas o tipos como identidad;
- presenta el reporte del consejo como autorización o evidencia externa;
- confunde una estimación FinOps con presupuesto aprobado;
- convierte `graduated` en estado de trabajo o crea una iniciativa nueva al graduar;
- introduce supuestos de una instancia concreta en el producto reutilizable;
- acomoda el caso para que las plantillas pasen sin registrar sus brechas.

## Restricciones

- El producto reutilizable y los datos del caso deben permanecer distinguidos. Todo artefacto del caso indicará que es ficticio y no operativo.
- Una fuente canónica por dato no impide conservar revisiones históricas inmutables; debe quedar identificada la revisión activa.
- Los IDs se interpretarán junto con `cellarId`; los nombres visibles podrán cambiar sin alterar identidad.
- Las referencias externas se representarán como referencias declaradas. No se copiará código, políticas generales, transacciones ni datos de otra instancia.
- Los marcadores de las plantillas se resolverán en el caso o se declararán explícitamente no aplicables. Permanecerán intactos en las plantillas hasta que una brecha justifique un cambio.
- Una brecha del modelo no se cerrará eligiendo tecnología. Se registrará como decisión pendiente si excede el alcance documental.
- Antes de instanciar el caso se registrará la revisión exacta de Cellar y de cada fuente externa utilizada. Una versión adoptada expresamente tendrá precedencia; si no existe, se fijará la revisión accesible al comenzar como línea base reproducible de la validación, sin presentarla como norma aprobada. Un cambio posterior exigirá reevaluar solo las filas afectadas.
- Si una fuente externa necesaria no está accesible ni tiene una revisión adoptada recuperable, se bloqueará el veredicto de los requisitos que dependan de ella y continuará el trabajo independiente.

## Enfoques considerados

### 1. Caso sintético primero, con matriz de cobertura — seleccionado

Instanciar las plantillas actuales, confrontarlas con el modelo mínimo y modificar solo lo que la evidencia del caso exija. Es el enfoque de menor costo que prueba el próximo entregable declarado por el producto y mantiene reversibles las decisiones técnicas.

### 2. Contrato o esquema primero

Formalizar de inmediato campos y operaciones en JSON Schema, OpenAPI u otro contrato. Facilitaría validaciones automáticas, pero congelaría semántica todavía propuesta y mezclaría el modelo conceptual con decisiones de representación.

### 3. CLI con almacenamiento local

Construir un recorrido tangible sobre archivos. Permitiría aprender de la ejecución, pero codificaría ambigüedades actuales y podría crear una migración implícita. Solo sería razonable más adelante como spike descartable y expresamente autorizado.

## Caso sintético

Se usará un portfolio, una propuesta y una iniciativa completamente ficticios. El escenario incluirá estas transiciones y decisiones:

1. Una persona prepara una propuesta con fuentes, revisión y destino tentativo.
2. El humano autoriza enviar una revisión concreta al consejo.
3. El consejo devuelve asesoría con límites y referencia a la revisión analizada.
4. El responsable del portfolio admite la propuesta mediante una decisión posterior e independiente.
5. Cellar asigna identidad estable y registra la iniciativa como `idea` y `registered`.
6. Brix propone una arquitectura de referencia; FinOps compara escenarios sin autorizar gasto.
7. Una decisión humana autoriza un alcance acotado de exploración y la iniciativa pasa a `exploring`.
8. La evidencia de exploración permite declararla `gate-ready`.
9. Una decisión de graduación conserva la identidad, asigna PO y cambia `kind` a `project` y el ciclo a `graduated`.
10. La planificación del proyecto mantiene su propio estado de trabajo, referenciado y no copiado en el ciclo de vida.

El caso también mostrará una interrupción recuperable entre la decisión de graduación y la publicación del contexto actualizado, sin dejar dos seguimientos activos.

## Artefactos previstos

El caso vivirá bajo `docs/examples/synthetic-journey/`, separado de las plantillas:

- `README.md`: aviso de ficción, relato del recorrido, revisiones activas y resultado de la validación.
- `cellar.md`: instancia ficticia de la plantilla de Cellar.
- `proposal.md`: propuesta previa al ingreso, instanciada desde la plantilla de idea.
- `initiative.md`: fuente activa de identidad y contexto de la iniciativa; sus cambios de nombre, tipo y estado conservan el mismo ID.
- `finops.md`: estimación ficticia con escenarios y una decisión de presupuesto separada.
- `coverage.md`: matriz de cobertura, contraejemplos, brechas y veredicto.

Los reportes, decisiones, evidencia y revisiones necesarias para demostrar relaciones podrán representarse como registros breves dentro del `README.md` o del documento propietario del dato. Solo se creará un archivo adicional cuando necesite identidad o revisión independiente para probar una relación; no se crearán archivos vacíos por anticipación.

El `README.md` incluirá además una tabla de procedencia con la URL o ubicación, revisión exacta, estado de adopción y secciones utilizadas de Cellar, Blends y VCX. Esa tabla identifica la base evaluada; no reemplaza las fuentes ni les atribuye autoridad nueva.

## Matriz de cobertura

`coverage.md` tendrá una fila por campo conceptual de `docs/initiative-model.md` y por invariante transversal relevante, con estas columnas:

| Columna | Propósito |
|---|---|
| Requisito | Campo, relación o invariante evaluado |
| Primera aparición | Momento del recorrido en que pasa a ser requerido |
| Fuente editable | Único documento propietario del dato activo |
| Referencia o representación | Campo o enlace que lo expone sin duplicarlo |
| Autoridad | Rol o decisión que puede establecerlo |
| Revisión | Identidad de la revisión evaluada o modificada |
| Prueba favorable | Evidencia del caso que satisface el requisito |
| Contraejemplo | Variación que debe ser rechazada o quedar inválida |
| Resultado | Cubierto, brecha de plantilla, decisión pendiente o no aplicable, con fundamento |

La matriz es evidencia de la revisión, no otra fuente operativa. No mantendrá valores del portfolio que deban editarse allí.

## Contraejemplos obligatorios

- Cambiar `displayName` o una ruta no cambia `initiativeId`.
- Reutilizar el mismo `initiativeId` bajo otro `cellarId` no vuelve equivalentes las iniciativas.
- Un reporte del consejo sin decisión humana posterior no registra la propuesta.
- Una arquitectura o estimación sin presupuesto autorizado no inicia exploración.
- Una alerta de gasto no se presenta como límite duro.
- `graduated` no sustituye un estado de trabajo `planned` o `active`.
- Asignar `productOwnerRef` no sobrescribe la historia de `ownerRef`.
- Una actualización basada en una revisión obsoleta se identifica como conflicto; el documento no simula que ya existe el control ejecutable.
- Una referencia rota o mutable sin revisión verificable no sustenta la afirmación correspondiente.
- Una interrupción de la graduación no deja simultáneamente dos fuentes activas de planificación.

## Secuencia de realización

1. Crear los artefactos sintéticos con las plantillas vigentes, sin cambiarlas.
2. Completar la matriz contra el modelo mínimo y registrar brechas antes de corregirlas.
3. Revisar los contraejemplos y clasificar cada fallo por su fuente: plantilla, modelo, contrato futuro o decisión externa.
4. Proponer y aplicar el ajuste documental mínimo a las plantillas o al modelo cuando el repositorio tenga autoridad para hacerlo.
5. Actualizar el caso desde las plantillas ajustadas y repetir la matriz, conservando la evidencia de la brecha original en el resultado.
6. Emitir el veredicto y enumerar las decisiones que bloquean el diseño de contratos ejecutables.

## Verificación y criterios de aceptación

La validación se aceptará cuando:

- todos los campos conceptuales del modelo tengan una fila con resultado fundamentado;
- todos los marcadores usados por las cuatro plantillas queden resueltos o declarados no aplicables en el caso;
- cada dato activo tenga exactamente una fuente editable identificada;
- la propuesta, la iniciativa registrada y el proyecto graduado conserven procedencia e identidad conforme al modelo;
- las decisiones identifiquen autoridad, alcance, revisión y aquello que no autorizan;
- ciclo de vida y estado de trabajo permanezcan separados;
- cada contraejemplo obligatorio tenga el fallo esperado o documente una brecha;
- los enlaces relativos internos del caso resuelvan;
- todas las fuentes del recorrido tengan revisión exacta y estado de adopción declarados;
- no haya marcadores `{{...}}` sin resolver dentro del caso sintético;
- el reporte final separe hechos comprobados, brechas, decisiones pendientes e hipótesis;
- ninguna conclusión afirme aislamiento, permisos, recuperación o control de concurrencia ejecutables que no hayan sido implementados.

## Decisiones reservadas para después

El trabajo no elegirá la representación de revisiones, el formato de IDs, el backend, el protocolo ni la separación ejecutable de custodia y conducción. El resultado sí deberá enumerar las operaciones que el caso demuestra necesarias para que una etapa posterior pueda diseñar contratos sin depender del almacenamiento.

## Decisiones de diseño tomadas aquí

- El caso será durable y versionado porque constituye evidencia reproducible del diseño, no datos baratos de ejecución.
- Se usará una sola iniciativa para probar continuidad; los casos homónimos entre Cellars aparecerán solo como contraejemplo.
- La matriz tendrá cobertura completa del modelo, pero los artefactos permanecerán mínimos y se crearán por necesidad demostrada.
- Las brechas se registrarán antes de cambiar las plantillas para evitar una validación circular.
- Las dependencias externas se fijarán por revisión para obtener una validación reproducible; fijarlas no equivale a adoptarlas ni a transferir su autoridad a Cellar.
- El veredicto documental habilitará diseñar contratos, no implementar directamente un backend.
