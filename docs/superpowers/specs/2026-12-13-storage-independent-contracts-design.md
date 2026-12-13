# Diseño de contratos de Cellar independientes del almacenamiento

Fecha: 2026-12-13. Estado: especificación documental formalizada para revisión humana; las cuatro decisiones de diseño de este documento fueron aprobadas el 2026-12-13 sobre la revisión base `2b349fb`. Esta aprobación no autoriza implementar un backend, protocolo, esquema persistente, CLI, proveedor ni contrato ejecutable.

## Intención

Definir la semántica observable mínima con la que Cellar registra, lee y evoluciona una iniciativa sin depender de cómo o dónde se almacena. El diseño parte del recorrido sintético y convierte sus brechas ejecutables en obligaciones de contrato: identidad y revisión, autoridad, integridad referencial, conflictos, idempotencia, espera acotada y recuperación.

El contrato pertenece al producto Cellar porque organiza y protege operaciones de portfolio. Consume el método versionado de Blends para decidir qué transiciones son admisibles, pero no copia ni redefine sus reglas. Una instancia conserva sus asignaciones, decisiones y fuentes; el contrato no le concede autoridad nueva.

## Aprobación y alcance de esta etapa

La aprobación humana registrada el 2026-12-13 identifica como objeto el diseño presentado en el registro conversacional indicado por el humano como respuesta de índice 85, sobre la revisión base `2b349fb`. Aprueba como bloque las cuatro decisiones enumeradas en [Decisiones confirmadas para este diseño](#decisiones-confirmadas-para-este-diseño).

El alcance autorizado es formalizar y verificar esta especificación documental en `docs/superpowers/specs/`. Quedan fuera de esa autorización la implementación ejecutable, las elecciones de backend, protocolo, esquema o CLI, la preparación de un plan, la apertura de un pull request, la fusión y la resolución por inferencia de decisiones humanas nuevas.

## Evidencia y autoridad de las fuentes

- [`README.md`](../../../README.md) declara como próximo paso estos contratos y mantiene pendientes backend, formato persistente y versión ejecutable.
- [`docs/initiative-model.md`](../../initiative-model.md) define los datos conceptuales, la identidad compuesta, las revisiones, las decisiones y la lectura y actualización esperadas.
- El [recorrido sintético](../../examples/synthetic-journey/README.md) deriva seis operaciones y una interrupción recuperable; su [matriz](../../examples/synthetic-journey/coverage.md) aporta diez contraejemplos. La evidencia es documental y no demuestra controles ejecutables.
- La revisión `cb94b7fb58b1427d6413e1e17a71989a6fdefc4d` de [interoperabilidad de VCX](https://github.com/denispaiva/vcx/blob/cb94b7fb58b1427d6413e1e17a71989a6fdefc4d/docs/architecture/interoperability.md) asigna a Cellar identidad, estructura y operaciones de portfolio, y exige que cada interfaz declare propósito, versión, entradas, resultados, errores, efectos y permisos.
- La misma revisión de la [matriz de responsabilidades](https://github.com/denispaiva/vcx/blob/cb94b7fb58b1427d6413e1e17a71989a6fdefc4d/docs/architecture/responsibility-matrix.md) conserva el método en Blends, la custodia y conducción en Cellar y la autoridad humana en el responsable del portfolio o PO según el tramo.
- El [registro de decisiones de VCX](https://github.com/denispaiva/vcx/blob/cb94b7fb58b1427d6413e1e17a71989a6fdefc4d/docs/decisions/README.md) en esa revisión conserva la autoridad y consecuencias de VCX-D020, VCX-D029, VCX-D053 y VCX-D063; citarlo aquí no concede permisos nuevos.
- [VCX-D089](https://github.com/denispaiva/vcx/blob/973de21dc1c3a32b6549b975e59d3d641b195ef5/docs/decisions/README.md) resuelve documentalmente el gobierno conceptual de custodia, las competencias posteriores a graduación y los cambios incompatibles del contrato público; no implementa esos mecanismos ni resuelve H-04, T-01 o T-02.
- La revisión `3ebef6775cda5a9c20e1694b0a0004b76c1807c1` del [recorrido de Blends](https://github.com/denispaiva/blends/blob/3ebef6775cda5a9c20e1694b0a0004b76c1807c1/docs/idea-to-project.md) exige que la graduación sea identificable, reanudable y consistente, sin dos fuentes activas de seguimiento.

Fijar esas revisiones hace reproducible el fundamento; no adopta silenciosamente futuras modificaciones ni convierte documentos externos en fuentes editables de este contrato.

## Objetivos

- Precisar las seis operaciones mínimas como comportamiento observable, no como métodos de una tecnología.
- Mantener identidad estable, revisiones inmutables y una única revisión activa por iniciativa.
- Rechazar escrituras basadas en una revisión obsoleta sin sobrescribir trabajo válido.
- Separar autenticación técnica, permiso de operación, autoridad de dominio, decisión y evidencia.
- Resolver referencias con procedencia e integridad suficientes para el uso solicitado.
- Hacer seguros los reintentos de operaciones con efectos mediante identidad de operación y deduplicación.
- Permitir reanudar una graduación después de un corte sin duplicar iniciativa, acta o planificación activa.
- Definir resultados y errores que permitan al consumidor corregir, reintentar, reanudar o elevar una decisión sin inspeccionar el almacenamiento.
- Mantener separados versión de contrato, perfil de método, revisión de iniciativa y revisión de una referencia.

## No objetivos

- Elegir serialización, protocolo, transporte, lenguaje, framework, base de datos, sistema de archivos, nube o proveedor de identidad.
- Congelar JSON Schema, OpenAPI, URI de referencias, formato de IDs, representación de revisiones o estructura de tablas y eventos.
- Diseñar CLI, conversación, interfaz gráfica, búsqueda, listado masivo, importación, exportación o migraciones.
- Definir las reglas generales del ciclo de Blends ni el traspaso completo de competencias después de graduar.
- Implementar aislamiento, respaldo, restauración, locks distribuidos o transacciones entre servicios concretos.
- Autorizar una instancia, un gasto, una transición real o la modificación de un portfolio existente.

## Antiobjetivos

El diseño se considerará fallido si una implementación conforme pudiera:

- usar nombre, ruta, `kind` o revisión como sustituto de `cellarId + initiativeId`;
- admitir una iniciativa solo porque existe asesoría del consejo;
- aceptar como autoridad una identidad declarada por el propio solicitante sin verificarla;
- tratar una decisión válida como credencial técnica;
- sobrescribir una revisión activa desde una revisión obsoleta;
- considerar verificable un enlace mutable sin revisión o integridad suficiente;
- informar éxito de graduación antes de publicar conjuntamente la revisión graduada y una sola referencia activa de planificación;
- reintentar con una identidad nueva después de un timeout y duplicar efectos;
- mantener estado editable de la iniciativa o planificación en un índice o recibo derivado;
- exigir acceso directo al almacenamiento para completar una operación ordinaria.

## Restricciones

- Una fuente editable por dato activo; las revisiones históricas y los recibos son registros inmutables, no fuentes activas paralelas.
- Un Cellar puede referenciar almacenamientos externos, pero conserva bajo su contrato la identidad, la revisión activa y el puntero de planificación activa.
- Las plantillas siguen siendo material de autoría. Este contrato no las convierte en configuración ni permisos.
- Los adaptadores implementan el contrato de Cellar; no trasladan sus invariantes a cada consumidor.
- El acceso directo o no autorizado a un almacenamiento queda fuera de la garantía. Una implementación debe poder impedirlo o declararlo como canal no conforme antes de operar datos reales.
- Toda espera es finita. Una ausencia de respuesta no equivale a rechazo, aprobación ni éxito.

## Enfoques considerados

### 1. Repositorio CRUD con coordinación en el consumidor

Exponer creación, lectura y comparación y reemplazo, dejando transiciones y recuperación a Blends u otros consumidores. Es la alternativa más simple en superficie, pero duplica reglas entre consumidores y no conserva una frontera única para autoridad, referencias y graduación. No satisface la invariante de una sola planificación activa.

### 2. Comandos y consultas semánticos — seleccionado

Exponer operaciones del dominio con precondiciones y resultados explícitos, revisiones opacas y recibos idempotentes. Los adaptadores deciden cómo cumplir la atomicidad y persistencia, mientras Cellar conserva las invariantes. Es el menor nivel de complejidad que cubre los contraejemplos del caso.

Costo: requiere un evaluador de autorización, un resolver de referencias y una disciplina de recibos y recuperación en cada adaptador conforme. También exige publicar capacidades y límites de espera del adaptador.

### 3. Libro de hechos y proyecciones

Tratar toda modificación como evento inmutable y las lecturas como proyecciones reconstruibles. Facilita auditoría y repetición, pero introduce orden de eventos, proyecciones, evolución de eventos y consistencia de lectura antes de demostrar esa necesidad. Aunque podría ocultar el backend, congelaría una semántica cercana a event sourcing. Se descarta para esta etapa.

## Vocabulario conceptual

| Término | Semántica |
|---|---|
| Identidad de iniciativa | Pareja estable `cellarId + initiativeId`; `initiativeId` lo asigna Cellar dentro del namespace del Cellar al registrar |
| Revisión | Versión inmutable del contexto de una iniciativa; `revisionRef` es opaco para el consumidor |
| Revisión activa | Única revisión desde la que se aceptan cambios ordinarios y que localiza el índice del Cellar |
| Principal | Identidad autenticada que solicita una operación; no equivale a autoridad de dominio |
| Autoridad | Asignación verificable que permite decidir en un ámbito, objeto y revisión determinados |
| Decisión | Registro inmutable de autoridad, alcance, revisión evaluada, veredicto, fundamento, evidencia, riesgos y límites |
| Evidencia | Fuente identificada con productor, fecha, afirmación sustentada, revisión o integridad y límites |
| Referencia | Identidad de otra fuente o registro, con contexto suficiente para resolver el destino esperado |
| Identidad de operación | `operationId` no reutilizable dentro del Cellar y tipo de operación; identifica reintentos del mismo pedido |
| Clave de efecto | Relación de dominio que no puede producirse dos veces aunque lleguen distintas identidades de operación |
| Recibo de operación | Registro inmutable de la intención normalizada, estado, efectos y resultado de una operación aceptada |
| Planificación activa | Único puntero controlado por Cellar hacia la fuente editable vigente del trabajo; el contenido puede residir fuera |

El formato, longitud y generación física de esos identificadores quedan deliberadamente abiertos.

## Invariantes

1. Una identidad compuesta corresponde como máximo a una iniciativa registrada.
2. Registrar asigna o confirma una reserva válida de `initiativeId`; ningún consumidor puede imponer una identidad arbitraria sin validación de Cellar.
3. Cada iniciativa registrada tiene una sola revisión activa. Publicar una sucesora conserva la anterior como histórica.
4. Una actualización ordinaria no cambia `cellarId`, `initiativeId`, `lifecycleState`, `kind` ni la planificación activa; esos cambios requieren operaciones semánticas específicas.
5. Una transición evalúa la revisión activa exacta, el perfil de método adoptado y decisiones y evidencias aplicables a esa revisión.
6. Asignar `productOwnerRef` no elimina ni reescribe `ownerRef` ni su historia.
7. Una iniciativa graduada tiene como máximo una planificación activa. El estado de trabajo de esa planificación no sustituye `lifecycleState`.
8. Una referencia histórica conserva qué destino y revisión o integridad se verificaron. Una caída posterior de la fuente no reescribe el resultado histórico, pero puede degradar una verificación actual.
9. Una operación confirmada no vuelve a producir sus efectos. Una operación pendiente se reanuda con la misma identidad.
10. Un error de precondición, autorización o integridad no publica una revisión ni activa una planificación.

## Envolvente común de las operaciones

Todo comando con efectos incluye conceptualmente:

- `operationId`, único y no reutilizable dentro del tipo de operación y Cellar;
- principal autenticado y contexto de delegación, si existe;
- Cellar y objeto afectados;
- revisión esperada cuando el objeto ya existe;
- intención normalizada, utilizada para detectar reutilización incompatible del ID;
- deadline solicitado, limitado por la capacidad anunciada del adaptador;
- versión pública del contrato que el consumidor aplica.

Cellar calcula o conserva una huella estable de la intención normalizada. Repetir `operationId` con la misma intención devuelve el recibo existente o continúa la operación pendiente. Repetirlo con otra intención devuelve `idempotency-conflict` y no aplica efectos.

Las consultas no requieren identidad de operación porque no producen efectos, aunque un adaptador puede aceptar una correlación diagnóstica que no participa de la semántica de dominio.

## Operaciones mínimas

Los nombres siguientes son conceptuales y no fijan nombres de funciones, rutas o comandos.

### Registrar una iniciativa admitida

**Propósito.** Crear la identidad canónica y la primera revisión activa después de una decisión humana de admisión.

**Entrada conceptual.** `cellarId`; referencia a preparación y captura; documento de idea; reporte del consejo; decisión de admisión posterior; datos mínimos iniciales; reserva de identidad opcional emitida por Cellar; `operationId`; principal y deadline.

**Precondiciones.** El Cellar existe y admite escrituras; el principal puede registrar; la decisión procede de la autoridad del portfolio, cubre ese Cellar y las revisiones referenciadas y no ha sido revocada por una fuente aplicable; reporte y documento corresponden a lo evaluado; las referencias requeridas son verificables; la clave de efecto `(cellarId, admissionDecisionRef)` no registró otra iniciativa.

**Efecto.** Cellar asigna `initiativeId` dentro de su namespace o confirma una reserva válida, publica una revisión inicial con `kind=idea` y `lifecycleState=registered`, relaciona `submissionRef` y conserva el recibo. La asignación no prescribe algoritmo ni formato.

**Resultado favorable.** Identidad compuesta, `revisionRef` inicial, referencias verificadas, estado `committed` y recibo durable.

**Reintento y concurrencia.** La misma operación devuelve la misma identidad y revisión. Otra operación para la misma decisión devuelve el resultado ganador si expresa el mismo efecto, o `effect-conflict` si pretende otro registro. Una colisión de identidad reservada se rechaza sin elegir silenciosamente otra identidad.

### Leer una iniciativa por identidad y revisión

**Propósito.** Recuperar de forma reproducible una revisión exacta sin confundirla con el estado actual.

**Entrada conceptual.** Identidad compuesta, `revisionRef` exacto, principal, deadline y versión del contrato.

**Precondiciones.** Permiso de lectura sobre la iniciativa y revisión solicitadas. Ese permiso no concede por inferencia acceso a referencias, recibos o a la condición de revisión activa.

**Resultado favorable.** La revisión inmutable y solo los componentes que el principal puede conocer. Las referencias, los recibos y la indicación de revisión activa se autorizan o redactan por separado; la redacción no sustituye la revisión pedida por otra ni permite inferir el componente oculto. Si el principal no puede conocer siquiera la existencia de un componente, se preserva `not-found-or-hidden`.

**Límites.** No existe selector implícito `latest` en esta operación. El índice o una consulta de localización futura puede informar la revisión activa, pero una decisión reproducible debe nombrar la revisión exacta.

### Actualizar desde una revisión esperada

**Propósito.** Publicar una revisión sucesora para cambios ordinarios de contexto sin perder actualizaciones concurrentes.

**Entrada conceptual.** Identidad, `expectedRevisionRef`, conjunto semántico de cambios, nuevas referencias o retiros permitidos, `operationId`, principal y deadline.

**Precondiciones.** La revisión esperada es la activa; el principal puede modificar los campos afectados; cada cambio conserva la única fuente editable; las referencias obligatorias resultantes son verificables.

**Cambios excluidos.** Identidad, `lifecycleState`, cambios de `kind`, asignación de PO asociada a graduación y activación de planificación. Un adaptador no puede aceptar esos cambios como parche genérico.

**Resultado favorable.** Nueva revisión activa y recibo con la revisión base y la sucesora. La revisión anterior permanece legible.

**Conflicto.** Si la activa cambió, devuelve `revision-conflict` con la revisión activa solo cuando el principal puede conocerla. No mezcla, rebasea ni reintenta automáticamente.

### Transicionar `lifecycleState`

**Propósito.** Aplicar una transición distinta de la graduación compuesta, conservando decisión, autoridad y evidencia.

**Entrada conceptual.** Identidad, revisión esperada, estado destino, decisión, evidencias, `governanceRef` o perfil de método adoptado, `operationId`, principal y deadline.

**Precondiciones.** La revisión es activa; el perfil es el adoptado por esa instancia y permite la transición; la decisión identifica la misma revisión y alcance; la autoridad era competente al decidir; las evidencias requeridas son verificables; el principal puede aplicar la decisión.

**Frontera.** Blends define las reglas generales y los requisitos de evidencia del perfil. Cellar resuelve la versión adoptada, verifica la decisión particular y publica el resultado. Ausencia o incompatibilidad del perfil bloquea la transición; Cellar no inventa una regla por defecto.

**Resultado favorable.** Nueva revisión activa con el nuevo `lifecycleState`, referencias a decisión y evidencia y recibo de transición. `workStatusRef` permanece independiente.

**Graduación.** La transición a `graduated` usa la operación compuesta siguiente, no esta operación genérica.

### Resolver y verificar una referencia

**Propósito.** Determinar si una referencia identifica el destino requerido y si su revisión o integridad es suficiente para el uso solicitado.

**Entrada conceptual.** Referencia, contexto de origen, tipo y relación esperados, requisito de integridad, principal y deadline.

**Comprobaciones.** Resolución en el almacenamiento declarado; pertenencia al ámbito esperado; tipo y relación; revisión, digest o prueba equivalente cuando corresponda; permisos de origen y destino; procedencia mínima.

**Resultados.** `verified` con identidad y revisión o integridad comprobadas; `declared-only` cuando el destino existe pero no satisface el nivel requerido; `not-found-or-hidden` cuando no puede revelarse existencia; `integrity-mismatch`; `unavailable`; o `deadline-exceeded`.

Una operación con efectos solo puede usar `declared-only` si su perfil declara expresamente esa referencia como informativa. Decisiones, autoridad y evidencia requeridas para publicar deben estar `verified`.

El recibo de resolución registra qué se comprobó y cuándo. No convierte una copia derivada en fuente editable ni garantiza disponibilidad futura.

### Aplicar o reanudar una graduación

**Propósito.** Convertir una iniciativa `gate-ready` en el mismo proyecto graduado y publicar una sola planificación activa, incluso después de una interrupción.

**Identidades.** `operationId` identifica el pedido y sus reintentos. La clave de efecto `(initiativeIdentity, graduationDecisionRef, evaluatedRevisionRef)` impide que otra identidad de operación aplique nuevamente la misma graduación.

**Entrada conceptual.** Identidad, revisión `gate-ready` esperada, decisión de graduación, definición y evidencia de gate, `productOwnerRef`, perfil adoptado, destino de planificación preparado o especificación conceptual para crearlo, `operationId`, principal y deadline.

**Precondiciones.** La revisión evaluada es la activa al iniciar o existe un recibo pendiente que ya la validó; el responsable del portfolio emitió una decisión aplicable que asigna PO; no se exige aceptación adicional del PO en este alcance; el perfil permite graduar; misión, visión, alcance, autoridad y referencias mínimas son verificables; no existe otra graduación comprometida ni otra planificación activa para el resultado. Un recibo pendiente no reserva silenciosamente la revisión activa: la publicación debe volver a comprobarla o poseer exclusión equivalente.

**Secuencia semántica.** La implementación debe poder demostrar estos estados sin estar obligada a persistirlos con esos nombres:

1. `accepted`: registra durablemente identidad e intención antes de un efecto externo reintentable.
2. `validated`: fija revisión, decisión, perfil, autoridad y recibos de referencia evaluados.
3. `prepared`: la revisión sucesora y la planificación están listas pero todavía no son fuentes activas visibles.
4. `committed`: publica indivisiblemente la revisión con `kind=project`, `lifecycleState=graduated`, `productOwnerRef` e historia conservada, junto con el único puntero activo de planificación.

**Control de concurrencia al commit.** La publicación usa compare-and-swap sobre la revisión activa o una reserva con fencing equivalente que impide que una revisión distinta se publique entre validación y commit. Si una actualización ordinaria gana antes del commit, la graduación termina en `revision-conflict` sin publicar revisión ni planificación activa; reanudar exige revalidar la nueva revisión y, ante un cambio material, obtener una nueva decisión aplicable.

Un rechazo de precondición termina sin efectos activos. Un fallo después de `accepted` conserva un estado pendiente reanudable. El consumidor repite la misma operación; no crea otra decisión, iniciativa, acta o planificación.

**Límite de consistencia.** Cellar controla conjuntamente la revisión activa y el puntero de planificación activa. El contenido de planificación puede estar en otro almacenamiento. Si debe prepararse externamente, se crea como reserva no activa e idempotente; solo el commit de Cellar la hace vigente. Un residuo preparado puede limpiarse o reutilizarse, pero nunca aparece como segunda planificación activa.

**Contrato mínimo del destino externo.** Sin fijar protocolo, el destino debe poder preparar idempotentemente por clave de efecto una fuente de planificación todavía no activa, devolver una referencia inmutable o con integridad verificable y permitir leerla para comprobar identidad, contenido y procedencia antes del commit. Repetir la preparación con la misma intención devuelve la misma referencia; otra intención sobre la misma clave falla. Retirar una reserva que Cellar no referencia puede ser una capacidad opcional de limpieza: su ausencia no bloquea commit ni convierte el residuo en planificación activa. El destino no decide qué planificación está activa; esa autoridad pertenece únicamente al puntero publicado por Cellar.

**Resultado favorable.** Identidad sin cambios, revisión graduada, PO asignado, decisión y evidencia preservadas, `planningRef` activo único y recibo `committed`.

## Identidad, idempotencia y retención de operaciones

- `operationId` se genera fuera o dentro de Cellar según el adaptador, pero Cellar valida su unicidad y nunca lo interpreta como autoridad.
- La huella de intención incluye objeto, revisión esperada, cambios o transición, decisiones y destinos de efecto. Campos diagnósticos como correlación o deadline no cambian la intención cuando no alteran efectos.
- Usar el mismo ID con otra huella produce `idempotency-conflict`, incluso si la primera operación fue rechazada después de ser aceptada.
- Un nuevo ID no elude claves de efecto ni conflictos de revisión.
- Los recibos comprometidos y las claves de efecto se conservan al menos durante la retención de la iniciativa y sus decisiones. No se define una purga en esta etapa.
- Si una implementación futura admite expiración, debe devolver `operation-identity-expired`; nunca puede ejecutar como nueva una identidad cuyo resultado ya no puede descartar con seguridad.

## Espera, reintentos y resultado incierto

- Cada adaptador anuncia un deadline máximo y las operaciones que pueden quedar pendientes. Los valores numéricos pertenecen al adaptador y a su entorno autorizado.
- El consumidor puede pedir un deadline menor. Superarlo devuelve `deadline-exceeded` con estado `not-accepted`, `pending` o `outcome-unknown-to-caller` cuando pueda determinarse sin mentir.
- Una consulta o resolución sin efectos puede reintentarse según `retryAfter` cuando exista.
- Un comando se reintenta únicamente con la misma identidad e intención. Cambiar el deadline no cambia la intención.
- No se agrega una séptima consulta pública de operaciones en este alcance. Repetir el mismo comando devuelve su recibo terminal o continúa el estado pendiente. Una consulta separada por `operationId` podrá proponerse después como extensión compatible si un adaptador demuestra esa necesidad.
- La implementación no repite automáticamente una decisión humana, crea otra operación ni amplía alcance para recuperarse.
- Una dependencia no disponible devuelve si la operación no fue aceptada o quedó pendiente; el consumidor no necesita interpretar errores del proveedor.

## Autorización

La decisión de permitir un efecto requiere tres comprobaciones independientes:

1. **Autenticación:** quién es el principal y qué delegación verificable presenta.
2. **Permiso técnico:** qué operación puede solicitar sobre el Cellar, iniciativa, revisión y referencias afectadas.
3. **Autoridad de dominio:** qué persona o rol podía emitir la decisión concreta sobre ese objeto, revisión y alcance.

El solicitante no puede autoasignarse `ownerRef`, `productOwnerRef` o autoridad mediante el payload. Una decisión preservada en Cellar no crea su autenticidad; debe resolver a una asignación aplicable.

En este alcance, el responsable del portfolio admite, decide transiciones del tramo de idea y gradúa; la decisión de graduación asigna al PO. No se exige aceptación adicional del PO. VCX-D089 fija el reparto conceptual posterior entre responsable y PO; esta especificación no implementa la autenticación, los permisos ni el enforcement que deberán aplicarlo.

Leer una iniciativa, resolver una referencia, conocer un recibo y revelar la revisión activa pueden tener permisos distintos. La implementación evalúa cada componente por separado y redacta el que no esté autorizado, sin usar el permiso de lectura de la revisión como permiso transitivo. Cuando revelar existencia ampliaría acceso, el contrato devuelve `not-found-or-hidden`; los registros internos conservan la causa exacta para auditoría autorizada.

## Integridad referencial

El contrato no fija una sintaxis universal de referencias. Cada referencia resoluble debe permitir identificar:

- el almacenamiento o resolver declarado, sin descubrimiento implícito de rutas;
- el objeto y ámbito esperados;
- una revisión inmutable, digest o prueba de integridad cuando el uso lo exige;
- el tipo de relación con la iniciativa;
- la procedencia y autoridad de la fuente.

El perfil adoptado clasifica cada relación como requerida para publicar o informativa. Una referencia requerida rota, oculta para el verificador, mutable sin revisión suficiente o de tipo equivocado bloquea el efecto. Una informativa puede conservarse como `declared-only`, con esa limitación visible.

Una verificación histórica no reemplaza recuperación: el recibo demuestra qué se evaluó, mientras la política de custodia determina si el contenido debe preservarse o solo localizarse.

## Versionado y compatibilidad

Se mantienen cuatro ejes separados:

1. **Versión pública del contrato de Cellar:** cambia cuando cambian operaciones, resultados o garantías.
2. **Versión del perfil de método o gobierno:** determina reglas de transición y requisitos de evidencia adoptados por una instancia.
3. **`revisionRef` de iniciativa:** identifica contenido de una iniciativa concreta.
4. **Revisión o integridad de referencia:** identifica el destino exacto evaluado.

Agregar información opcional o un nuevo error recuperable puede ser compatible si consumidores anteriores pueden conservar su comportamiento seguro. Conforme a VCX-D089, cambiar una precondición, efecto, invariante, significado de un resultado o requisito obligatorio es incompatible y exige una versión pública mayor nueva, evaluación de impacto, migración o recuperación y convivencia o retiro declarados. Cada instancia adopta la nueva versión de forma explícita; una actualización de producto no actualiza silenciosamente su contrato o perfil.

La representación y política concreta de versiones se decidirán al elegir el primer contrato ejecutable; esta propuesta fija solo la obligación de declararlas y negociarlas explícitamente.

## Errores accionables

Los códigos son conceptos estables; su codificación queda para el protocolo futuro.

| Error | Significado | Efectos activos | Acción del consumidor |
|---|---|---|---|
| `invalid-request` | Faltan datos o la intención es contradictoria | Ninguno | Corregir sin asumir que se aceptó |
| `unsupported-contract-version` | Consumidor y adaptador no comparten semántica compatible | Ninguno | Negociar o actualizar explícitamente |
| `unauthenticated` | No se verificó principal o delegación | Ninguno | Autenticarse; no alterar la decisión |
| `forbidden` | El principal conocido carece de permiso técnico | Ninguno | Obtener permiso competente o desistir |
| `not-found-or-hidden` | No existe el objeto o no puede revelarse | Ninguno | Corregir identidad o elevar acceso |
| `identity-reservation-conflict` | La reserva no es válida o ya fue consumida por otro registro | Ninguno | Solicitar o localizar una reserva válida |
| `already-registered` | La decisión de admisión ya produjo una iniciativa | Ninguno nuevo | Usar la identidad y revisión del recibo ganador |
| `revision-conflict` | La revisión esperada dejó de ser activa | Ninguno | Leer la revisión autorizada y decidir cómo reconciliar |
| `invalid-transition` | El perfil no permite origen, destino o requisitos actuales | Ninguno | Corregir estado o satisfacer el método sin inventar excepción |
| `authority-not-applicable` | La autoridad no cubre objeto, revisión, tiempo o alcance | Ninguno | Obtener una decisión de autoridad competente |
| `decision-not-applicable` | La decisión no evalúa las revisiones o efecto solicitados | Ninguno | Revisar materialmente y emitir una decisión nueva si corresponde |
| `reference-not-verifiable` | Una referencia requerida no alcanza el nivel de integridad | Ninguno | Corregir o preservar una revisión verificable |
| `integrity-mismatch` | El destino no coincide con la revisión o digest declarados | Ninguno | Detener; investigar la fuente, no actualizar el digest por inferencia |
| `idempotency-conflict` | Un `operationId` fue reutilizado con otra intención | Ninguno nuevo | Recuperar el pedido original o usar un ID nuevo solo para otra operación válida |
| `effect-conflict` | Otra operación ya reclama la misma clave de efecto con resultado incompatible | Ninguno nuevo | Leer el recibo ganador y revisar la decisión |
| `operation-pending` | Hay trabajo aceptado que requiere reanudación | Solo reservas no activas | Repetir la misma operación e identidad |
| `operation-identity-expired` | No puede demostrarse que reejecutar sea seguro | Ninguno nuevo | Reconciliar manualmente; no reintentar como nuevo |
| `dependency-unavailable` | Una fuente o resolver no respondió dentro del límite | Ninguno o estado pendiente indicado | Reintentar según el mismo recibo y `retryAfter` |
| `deadline-exceeded` | El consumidor dejó de esperar | Según estado indicado | Repetir el mismo comando e ID para obtener el recibo o reanudar |
| `invariant-violation` | El adaptador detectó un estado que no puede publicar con seguridad | No debe declarar éxito | Bloquear escrituras afectadas y activar recuperación autorizada |

Los diagnósticos incluyen campo o referencia afectados, estado de aceptación, revisión segura conocida y próxima acción cuando el permiso de lectura lo permita. No exponen consultas, rutas o errores internos del proveedor como contrato público.

## Integridad y atomicidad de publicación

Para registro, actualización y transición, una operación favorable publica una única revisión sucesora junto con su recibo. Un adaptador puede usar transacción, compare-and-swap, lock, commit de archivos u otro mecanismo, pero debe demostrar que una caída no deja dos revisiones activas.

Para graduación, el límite lógico de commit incluye:

- sustitución de la revisión activa esperada por la revisión graduada;
- conservación de la decisión y recibo de aplicación;
- activación del único `planningRef`;
- asociación de la clave de efecto con el resultado.

Si esos datos se distribuyen físicamente, el adaptador debe usar reserva, exclusión y recuperación equivalentes. No puede compensar borrando historia ni publicar temporalmente dos planificaciones activas. Una reserva externa abandonada no es activa y su recuperación se identifica por la misma operación.

## Recuperación

- Antes de aceptar, un fallo no crea recibo ni efecto; repetir el mismo ID puede iniciar la operación.
- Después de aceptar y antes de preparar, el recibo conserva la intención y la causa; reanudar vuelve a validar dependencias que puedan haber cambiado sin sustituir la revisión evaluada.
- Después de preparar, reanudar reutiliza artefactos reservados cuya integridad coincide. Si no coincide, bloquea con `integrity-mismatch` y no los reescribe silenciosamente.
- Después de commit, cualquier reintento devuelve el mismo resultado terminal.
- Una operación competidora sobre la revisión base puede ganar en cualquier momento antes del commit. La publicación compara la revisión activa o verifica su fencing; la perdedora termina en `revision-conflict` sin publicar, aunque ya hubiera alcanzado `prepared`.
- Una decisión cuya revisión cambió materialmente no puede recuperarse aplicándola a la nueva revisión; requiere una nueva decisión.
- `invariant-violation` bloquea las escrituras del objeto afectado hasta reconciliación autorizada. La lectura histórica segura continúa cuando el adaptador puede demostrarla.

## Verificación y criterios de aceptación

Una futura implementación solo podrá declararse conforme si demuestra, sobre un adaptador autorizado y con fallos inyectados dentro de su alcance:

1. Renombrar o mover una fuente no cambia la identidad compuesta.
2. El mismo `initiativeId` bajo otro `cellarId` no identifica la misma iniciativa.
3. Un reporte del consejo sin decisión de admisión posterior no registra.
4. Arquitectura o FinOps sin presupuesto no transicionan a exploración.
5. Una alerta no se acepta como límite duro ni como decisión.
6. `graduated` no sustituye un estado de trabajo y no activa planificación fuera de la graduación compuesta.
7. Asignar PO conserva `ownerRef` y su historia.
8. Una escritura desde revisión obsoleta falla sin cambiar la activa.
9. Una referencia rota, mutable sin revisión o con integridad distinta bloquea el efecto que depende de ella.
10. Cortes después de `accepted`, `validated`, `prepared` y `committed` reanudan con el mismo resultado y nunca dejan dos planificaciones activas.
11. Repetir registro, actualización, transición o graduación con el mismo ID no duplica efectos.
12. Reutilizar el ID con otra intención se rechaza.
13. Dos graduaciones concurrentes sobre la misma revisión producen como máximo un commit.
14. Un timeout informa si la operación no fue aceptada, sigue pendiente o debe reconciliarse; nunca afirma éxito sin recibo terminal.
15. Un principal con permiso técnico pero sin autoridad aplicable, y uno con decisión válida pero sin permiso técnico, son rechazados por razones distintas sin efectos.
16. Una lectura autorizada de la revisión no revela referencias, recibos ni la revisión activa cuando esos componentes requieren permisos ausentes; cada uno se redacta o devuelve `not-found-or-hidden` sin filtrar su existencia.
17. Una actualización ordinaria que compite con una graduación y gana la revisión activa antes del commit provoca `revision-conflict`; la graduación no publica y solo puede continuar tras revalidación o nueva decisión cuando corresponda.

La demostración lógica de este documento no prueba una implementación. Cada adaptador deberá publicar la evidencia, alcance y límites de sus pruebas.

## Decisiones confirmadas para este diseño

- Se adopta el contrato semántico de comandos y consultas, no CRUD genérico ni event sourcing.
- Cellar asigna `initiativeId` dentro del namespace del Cellar; puede confirmar una reserva propia válida.
- Cellar controla la revisión activa y el puntero activo de planificación dentro de un mismo límite lógico de consistencia; el contenido de planificación puede residir fuera.
- La graduación registra el PO asignado por el responsable del portfolio y no exige una aceptación adicional en esta etapa.

## Decisiones y concreciones que permanecen abiertas

- Qué versión concreta del método y perfil de gobierno adopta cada instancia y cómo se aprueba su actualización.
- La identidad personal de la autoridad designada para aprobar versiones incompatibles del contrato público de Cellar.
- Qué primera instancia y adaptador se autorizan para una prueba ejecutable, con qué datos, recuperación y aislamiento.
- Qué tecnología, protocolo, formato, presupuestos de espera y política de retención concretos se adoptan al implementar.
- Qué objetivos concretos de pérdida y tiempo de recuperación adopta cada instancia.
- Cuándo una evidencia o referencia externa exige preservación propia además de identidad e integridad verificables.

Estas decisiones no impiden revisar la semántica. Sí impiden declarar un contrato ejecutable listo para operar una instancia real.

## Resultado de esta etapa y siguiente límite

El resultado de esta etapa es esta especificación documental revisable. El siguiente paso es su revisión humana; no se prepara ni conserva un plan en el alcance actual. Cualquier plan o ejecución posterior requiere una autorización humana nueva que identifique objeto, revisión y alcance, y no se infiere de la aprobación registrada aquí.
