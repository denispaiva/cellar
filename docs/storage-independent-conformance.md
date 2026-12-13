# Evidencia de conformidad independiente del almacenamiento

Fecha: 2026-12-13. Estado: propuesta de diseño de evidencia; no implementada.

## Propósito

Definir qué evidencia permite afirmar coherencia documental, conformidad de un adaptador y portabilidad de la semántica de Cellar entre almacenamientos. Este documento no demuestra esas propiedades: delimita los resultados, contraejemplos y revisiones que una evaluación futura deberá conservar.

La [especificación de contratos semánticos](./superpowers/specs/2026-12-13-storage-independent-contracts-design.md) es la fuente editable del comportamiento, las invariantes, los resultados y los errores. El [modelo mínimo](./initiative-model.md) define la información conceptual. La [cobertura sintética](./examples/synthetic-journey/coverage.md) es evidencia histórica de representación documental. Este documento solo define niveles y requisitos de evidencia; no copia las otras fuentes ni convierte una expectativa en un control.

## No objetivos

- Elegir lenguaje, backend, protocolo, esquema, CLI, proveedor, primera instancia o adaptador.
- Diseñar un harness, una interfaz de código, un formato de payload o una topología de ejecución.
- Declarar conforme una implementación que todavía no existe.
- Sustituir la autorización humana, el perfil de método o las decisiones particulares de una instancia.
- Presentar el caso sintético como prueba de permisos, aislamiento, concurrencia o recuperación ejecutables.

## Escalera de evidencia y afirmaciones

| Nivel | Evidencia mínima | Afirmación permitida | Afirmación prohibida |
|---|---|---|---|
| `E0 · Coherencia documental` | Fuentes enlazadas, criterios y contraejemplos trazables | El diseño representa el comportamiento esperado | Existe un control ejecutable |
| `E1 · Conformidad de adaptador` | Un adaptador autorizado cubre el baseline, la trazabilidad contractual completa aplicable y la matriz negativa bajo versión y entorno identificados | Ese adaptador se comportó conforme dentro del alcance probado | Cellar es portable entre almacenamientos |
| `E2 · Portabilidad sustentada` | Al menos dos adaptadores independientes con diferencias de almacenamiento materialmente relevantes cubren `E1` y comparan límites | La semántica fue portable entre las implementaciones y condiciones exactas probadas | Funciona con cualquier almacenamiento o entorno |

Para sustentar `E2` se necesitan al menos dos adaptadores independientes. Son independientes cuando no comparten el mismo camino de persistencia y no son configuraciones, drivers superficiales o wrappers de una implementación común. Además deben exhibir diferencias de almacenamiento materialmente relevantes para la propiedad evaluada, como modelos distintos de atomicidad, consistencia o fallo, sin exigir aquí una tecnología concreta. Pueden compartir la especificación y la suite de conformidad: lo que no pueden compartir es la ejecución cuya independencia se pretende probar. La revisión debe registrar el fundamento y los límites de esa independencia antes de aceptar `E2`; si la diferencia material no puede demostrarse, la afirmación se limita exactamente a las implementaciones y condiciones probadas y no se generaliza como independencia del almacenamiento.

Superar un nivel no prueba los siguientes. Dos resultados `E1` tampoco producen automáticamente `E2`: una comparación explícita debe comprobar que evaluaron la misma revisión contractual y matriz, explicar las diferencias de entorno y limitar la afirmación a lo realmente comparable.

Los quince criterios originales son un baseline necesario pero no suficiente para `E1`. La trazabilidad de cobertura debe relacionar escenarios y evidencia con cada operación, invariante, resultado y familia de error aplicable de la especificación, además de sus criterios negativos posteriores, sin copiar su semántica. Si falta cobertura trazable, la afirmación se limita a los criterios efectivamente probados y no puede usar el veredicto completo `E1`.

## Unidad y paquete de evidencia

Cada unidad evaluada identifica:

- versión o revisión exacta de la especificación;
- identidad y revisión del adaptador;
- tecnología y entorno declarados, solo después de cerrar su gate;
- perfil de método y autoridad aplicables;
- escenario y criterio canónico enlazado;
- precondiciones y entradas conceptuales, sin imponer serialización;
- resultado esperado según la especificación;
- resultado observado, recibos y revisión activa resultante;
- relación entre operación, `operationId`, revisión evaluada y referencias verificadas;
- punto de fallo inyectado cuando corresponda;
- fecha, productor y revisor independiente;
- limitaciones, omisiones y datos redactados;
- comando o procedimiento reproducible autorizado, sin secretos.

El paquete reúne esas unidades, la matriz completa, los fallos y el veredicto. No replica datos de una iniciativa como otra fuente editable y no conserva secretos, credenciales ni locks vivos. Una vista o resumen se deriva del paquete y no puede cambiar su resultado.

## Matriz mínima de escenarios

Los escenarios remiten a los [criterios de aceptación canónicos](./superpowers/specs/2026-12-13-storage-independent-contracts-design.md#verificación-y-criterios-de-aceptación). Los quince criterios originales forman el baseline; los criterios negativos agregados y el mapa de cobertura contractual completan la evaluación sin reescribir su semántica.

| Categoría | Criterios canónicos | Evidencia que debe quedar visible |
|---|---|---|
| Identidad, pertenencia y revisiones | 1, 2 y 8 | Identidad compuesta, revisión esperada, revisión activa y ausencia de sucesora indebida |
| Admisión, decisiones y autoridad | 3, 4, 5, 15 y 16 | Autoridad, permisos independientes por componente, decisión, evidencia, redacciones y efectos rechazados |
| Ciclo y estado de trabajo | 6 y 7 | Estado de ciclo, referencia al trabajo e historia de `ownerRef` y `productOwnerRef` |
| Referencias e integridad | 9 | Destino, revisión o integridad, procedencia y fallo verificable |
| Idempotencia y reintentos | 11, 12 y 14 | Identidad e intención de operación, recibo anterior y estado tras timeout |
| Interrupciones y concurrencia | 10, 13 y 17 | Corte inyectado, carrera con actualización ordinaria, revisión publicada y planificación activa única |

Cada escenario debe conservar estas columnas conceptuales: `scenarioId`, criterio canónico enlazado, preparación, acción o corte, resultado observable, efectos prohibidos, evidencia capturada, entorno, adaptador y veredicto. Los nombres facilitan trazabilidad; no fijan un esquema de datos.

El mapa de cobertura agrega, para cada elemento aplicable, referencia a operación, invariante, resultado o familia de error; escenarios favorables y negativos; evidencia capturada; adaptador; entorno y veredicto. Una fila ausente queda `no evaluado`, no cubierta por proximidad con otro criterio.

La matriz incluye caminos favorables y fallos pertinentes: conflictos de revisión, referencias inválidas, timeouts, dependencias no disponibles, resultado incierto, graduaciones concurrentes y cortes después de `accepted`, `validated`, `prepared` y `committed`.

## Contraejemplos obligatorios

| Contraejemplo | Afirmación que invalida | Evidencia adicional para reevaluar |
|---|---|---|
| Documentación coherente presentada como control ejecutable | `E1` y `E2` | Ejecución completa y revisada sobre un adaptador autorizado |
| Un adaptador favorable presentado como portabilidad | `E2` | Segundo adaptador independiente y comparación de ambos paquetes `E1` |
| Dos configuraciones, drivers superficiales o wrappers del mismo adaptador presentados como independientes | `E2` | Dos caminos de persistencia independientes y fundamento revisado |
| Dos adaptadores que prueban solo caminos favorables | `E1` y `E2` | Matriz completa con fallos, efectos prohibidos e interrupciones |
| Recuperación evaluada sin cortes en los cuatro estados de graduación | Conformidad de recuperación | Cortes observados tras `accepted`, `validated`, `prepared` y `committed` |
| Reintento con otro `operationId` después de timeout | Idempotencia y ausencia de duplicados | Repetición con la misma identidad e intención y recibo resultante |
| Referencia mutable aceptada como verificable | Integridad referencial | Revisión inmutable, digest o prueba equivalente según el uso |
| Dos planificaciones activas temporalmente y luego compensadas | Publicación consistente | Evidencia de que nunca coexistieron como activas |
| Decisión de dominio usada como credencial técnica | Autorización | Comprobaciones separadas de autenticación, permiso y autoridad |
| Lectura de revisión usada para revelar componentes con permisos distintos | Confidencialidad de referencias, recibos o revisión activa | Pruebas negativas por componente, redacción independiente y `not-found-or-hidden` cuando revelar existencia ampliaría acceso |
| Graduación reanudada que publica después de que una actualización ordinaria ganó la revisión activa | Concurrencia, autoridad de la decisión y publicación consistente | Carrera observada, compare-and-swap o fencing y resultado `revision-conflict` sin publicación |
| Dos implementaciones separadas sin diferencias de almacenamiento materialmente relevantes presentadas como independencia del almacenamiento | Alcance de `E2` | Diferencias materiales revisadas o afirmación limitada a las implementaciones exactas probadas |
| Resultado sin revisión, entorno, límites o revisor identificados | Cualquier veredicto favorable | Paquete completo, reproducible y revisado dentro del alcance declarado |

Un contraejemplo permanece visible aunque después se corrija. La nueva evidencia se agrega con identidad y revisión propias; no reescribe el fallo para mejorar el veredicto.

## Gates humanos y tecnológicos

Esta tabla es la única vista local del estado de los gates. Enlaza la fuente canónica de los cierres documentales y no copia su decisión completa.

| Gate | Tipo | Estado | Fuente o decisión pendiente | Alcance o bloqueo vigente | Autoridad requerida |
|---|---|---|---|---|---|
| `H-01` | Humano | Resuelto documentalmente el 2026-12-13; mecanismos no implementados | [VCX-D089 · revisión `973de21dc1c3a32b6549b975e59d3d641b195ef5`](https://github.com/denispaiva/vcx/blob/973de21dc1c3a32b6549b975e59d3d641b195ef5/docs/decisions/README.md) | Fija el gobierno conceptual de custodia y recuperación; no fija objetivos concretos por instancia ni demuestra preservación o restauración | Responsable humano designado para custodia |
| `H-02` | Humano | Resuelto documentalmente el 2026-12-13; mecanismos no implementados | [VCX-D089 · revisión `973de21dc1c3a32b6549b975e59d3d641b195ef5`](https://github.com/denispaiva/vcx/blob/973de21dc1c3a32b6549b975e59d3d641b195ef5/docs/decisions/README.md) | Fija el reparto conceptual entre responsable del portfolio y PO; no implementa autenticación, permisos ni enforcement | Autoridad de gobierno del portfolio y proyectos |
| `H-03` | Humano | Resuelto documentalmente el 2026-12-13; mecanismos no implementados | [VCX-D089 · revisión `973de21dc1c3a32b6549b975e59d3d641b195ef5`](https://github.com/denispaiva/vcx/blob/973de21dc1c3a32b6549b975e59d3d641b195ef5/docs/decisions/README.md) | Fija el gobierno conceptual de cambios incompatibles; no identifica a la persona con autoridad ni implementa mecanismos de versionado o migración | Responsable designado del contrato |
| `H-04` | Humano | Pendiente | Primera instancia y primer adaptador autorizados | Bloquea cualquier prueba ejecutable con datos y entorno concretos | Responsable de la instancia y del producto |
| `T-01` | Tecnológico con aprobación humana | Pendiente | Lenguaje, backend, protocolo, esquema, CLI y proveedor aplicables | Bloquea el plan de implementación y el harness | Autoridad del producto dentro del alcance autorizado |
| `T-02` | Tecnológico con aprobación humana | Pendiente | Plazos, límites de espera, reintentos y retención | Bloquea oráculos de timeout, deduplicación y expiración | Responsables operativos y del contrato |

Cerrar un gate exige registrar autoridad, objeto, revisión, alcance y qué no autoriza. Los cierres documentales de VCX-D089 satisfacen esa exigencia solo para el gobierno conceptual de H-01, H-02 y H-03: no producen controles ejecutables ni resuelven los gates restantes. Una recomendación técnica o un resultado favorable no reemplaza la decisión humana competente.

## Veredictos y revisión

Los únicos veredictos son:

- `cubierto documentalmente`;
- `conforme en el adaptador y alcance probados`;
- `portabilidad sustentada en los adaptadores y alcance probados`;
- `fallo`;
- `bloqueado por gate`;
- `no evaluado`.

Quien implementa un adaptador no puede ser la única persona o agente que aprueba su evidencia. La revisión independiente comprueba matriz, resultados, fallos conservados, condiciones de independencia y límites de la afirmación.

Un fallo no se retira para obtener un resultado favorable. Una excepción identifica autoridad, condición exceptuada, riesgo, revisión y alcance, sin presentarse como cumplimiento. Para `E2`, la revisión compara los dos paquetes `E1`, sus diferencias y sus límites; no suma dos etiquetas favorables.

## Estado y siguiente límite

Este documento alcanza `E0` solo cuando sus enlaces, categorías, contraejemplos y gates hayan sido revisados junto con las fuentes canónicas. No produce `E1` ni `E2`.

Un plan ejecutable para `E1` permanece bloqueado por H-04, T-01 y T-02 hasta autorizar un adaptador y entorno concretos y resolver las elecciones tecnológicas y operativas aplicables. Aun si ese adaptador resulta conforme, la portabilidad permanece bloqueada hasta disponer de un segundo adaptador independiente y comparar ambos resultados bajo la misma semántica.
