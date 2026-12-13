# Cellar · producto

Proyecto de primer nivel de VCX, par de Blends. Primera curación documental: 2026-10-30, bajo el acuerdo VCX-D020 del [registro](https://github.com/denispaiva/vcx/blob/main/docs/decisions/README.md).

## Razón de ser

Cellar existe para que la identidad, autoridad, procedencia y continuidad de un portfolio no dependan de un orquestador, una ruta o un almacenamiento concreto. Esa independencia orienta el producto; todavía no está demostrada por mecanismos ejecutables.

## Misión

Ofrecer una estructura y mecanismos portables para organizar y custodiar ideas, proyectos, configuración, decisiones, estado y evidencia de un portfolio, y para conducir sus proyectos después de graduar bajo el método que define Blends.

## Visión

Que cada equipo pueda crear y conservar un portfolio propio, legible y recuperable con independencia del orquestador, y conducir sus proyectos con sus Product Owners (PO), preservando la identidad y el contexto de sus iniciativas.

## Destinatarios y alcance

Se dirige a propietarios y custodios de portfolios, equipos y consumidores autorizados de sus datos. El producto define organización, referencias, configuración y mecanismos de acceso y recuperación, y cómo se conduce un proyecto bajo el método adoptado; cada instancia conserva los datos concretos del portfolio y conduce sus proyectos. Custodia y conducción son dos responsabilidades distinguidas, no dos módulos ni servicios; su separación ejecutable no tiene necesidad demostrada. La [frontera con el método](https://github.com/denispaiva/vcx/blob/main/docs/architecture/responsibility-matrix.md#1-método-y-conducción) es la fuente de ese reparto, derivado de VCX-D029.

**Entradas previstas:** identidad, configuración, perfiles adoptados, iniciativas, decisiones y declaraciones de almacenamiento.

**Resultados previstos:** un portfolio organizado y accesible por interfaces explícitas, con estado y evidencia recuperables desde sus fuentes declaradas, y proyectos conducidos bajo el método adoptado.

Cellar conduce los proyectos bajo el método de Blends sin redefinir sus reglas, y no concentra las interfaces internas de Brix. Una instancia no exige copiar todo el código, bases operativas o credenciales dentro de una carpeta. El alcance ejecutable del producto y sus interfaces deben detallarse antes de implementarlos.

## Promesas observables y límites

La [especificación semántica aprobada](docs/superpowers/specs/2026-12-13-storage-independent-contracts-design.md) es la fuente de estas promesas. Esta tabla resume resultados del producto y el estado de su evidencia; no copia las precondiciones, errores o garantías detalladas del contrato.

| Promesa | Resultado observable | Evidencia actual | Límite actual |
|---|---|---|---|
| Identidad compuesta estable | Renombrar, mover o graduar conserva `cellarId + initiativeId` | [Modelo mínimo](docs/initiative-model.md) y [caso sintético](docs/examples/synthetic-journey/README.md) | Evidencia documental; no existe control ejecutable hasta demostrar `E1` |
| Lectura y actualización por revisión | Una lectura identifica la revisión solicitada y una actualización obsoleta no reemplaza la activa | Especificación aprobada y contraejemplo CE-08 de la [cobertura](docs/examples/synthetic-journey/coverage.md) | Comportamiento diseñado; no existe control ejecutable hasta demostrar `E1` |
| Transiciones con autoridad | Cada transición aplicable conserva autoridad, decisión, evidencia y revisión evaluada | Modelo, registros sintéticos y especificación aprobada | No demuestra autenticación, permisos ni enforcement hasta `E1` |
| Referencias verificables | Una referencia permite identificar destino, procedencia y revisión o integridad suficiente para su uso | Modelo, CE-09 y especificación aprobada | No existe resolver ejecutable ni verificación automática hasta `E1` |
| Graduación reanudable | Una interrupción no duplica la iniciativa ni deja dos planificaciones activas | Relato sintético, CE-10 y especificación aprobada | No demuestra atomicidad o recuperación ejecutable hasta `E1` |

## Plantillas documentales

- [Plantilla de ideas](templates/idea/README.md): propuesta enriquecida para revisión humana y consejo, anterior a su aceptación en el portfolio.
- [Plantilla FinOps](templates/finops/README.md): documento posterior al ingreso, construido desde un modelo de arquitectura de referencia de Brix, con supuestos, escenarios y decisión de presupuesto.
- [Plantilla de Cellar](templates/cellar/README.md): identidad, custodia, configuración, iniciativas y recuperación.
- [Plantilla de iniciativa](templates/initiative/README.md): contexto propio para una idea o proyecto.
- [Plantilla de instrucciones locales](templates/initiative/AGENTS.md): entrada de contexto para participantes y agentes.

Uso manual: copiar solo la plantilla requerida al destino que se haya acordado, resolver todos los marcadores `{{...}}` y comprobar las referencias desde su nueva ubicación. No copiar por defecto el portfolio o los datos de otro equipo. No existe todavía un generador, wizard o exportador implementado en esta estructura.

## Estado actual y aspiración

### Estado actual comprobado

- Este repositorio contiene la definición del producto y plantillas de uso manual; no existe generador, wizard o exportador.
- El [modelo mínimo de iniciativa](docs/initiative-model.md) precisa la información conceptual del [primer recorrido Cellar–Blends](https://github.com/denispaiva/vcx/blob/main/docs/superpowers/specs/2026-10-30-cellar-blends-first-journey-design.md).
- El [recorrido sintético](docs/examples/synthetic-journey/README.md) comprobó la representación documental de sus 28 campos conceptuales y motivó la alineación de la plantilla general.
- La [especificación de contratos](docs/superpowers/specs/2026-12-13-storage-independent-contracts-design.md) fija semántica aprobada, todavía no ejecutable.
- El [diseño de evidencia de conformidad](docs/storage-independent-conformance.md) define qué podría sustentar futuras afirmaciones; no implementa pruebas ni adaptadores.
- [VCX-D089](https://github.com/denispaiva/vcx/blob/973de21dc1c3a32b6549b975e59d3d641b195ef5/docs/decisions/README.md) resolvió documentalmente el gobierno conceptual de custodia, competencias y contrato público; no implementó sus mecanismos.

La propuesta de idea usa su plantilla específica durante el [ingreso](https://github.com/denispaiva/blends/blob/main/docs/idea-intake.md). El registro en Cellar ocurre después de revisar el reporte del consejo y recibir la confirmación humana; un borrador aún no aceptado no figura como iniciativa activa, aunque se custodie, y puede prepararse sin haber elegido todavía la instancia de destino.

Esta carpeta contiene la definición del producto y las plantillas; [`solera`](https://github.com/denispaiva/solera) es la instancia de este workspace, en su propio repositorio privado desde el 2026-11-09 (VCX-D063); VCX-D009 y VCX-D053 fijan su nombre, propietario y ubicación.

### Aspiración no demostrada

Cellar aspira a ofrecer acceso y recuperación portables, aislamiento y permisos efectivos, recuperación ante fallos y adaptadores conformes sin atar la semántica a un almacenamiento. Ninguna de esas propiedades está demostrada hoy. El nivel `E1` exige evidencia completa de un adaptador autorizado; sustentar portabilidad en `E2` exige al menos dos adaptadores independientes y limita la afirmación a las condiciones probadas.

Para trabajar: leer este documento y [AGENTS.md](AGENTS.md). Consultar [interoperabilidad](https://github.com/denispaiva/vcx/blob/main/docs/architecture/interoperability.md), [matriz](https://github.com/denispaiva/vcx/blob/main/docs/architecture/responsibility-matrix.md) y [decisiones](https://github.com/denispaiva/vcx/blob/main/docs/decisions/README.md) según la tarea.

## Fuentes de trabajo y dependencias

| Tema | Fuente canónica y situación |
|---|---|
| Identidad, ciclo y referencias de iniciativas | [Modelo mínimo](docs/initiative-model.md), propuesto; todavía no es un esquema ejecutable |
| Semántica de operaciones de portfolio | [Especificación de contratos](docs/superpowers/specs/2026-12-13-storage-independent-contracts-design.md), aprobada como diseño documental; no ejecutable |
| Evidencia de conformidad y portabilidad | [Diseño de evidencia](docs/storage-independent-conformance.md), propuesto y no implementado |
| Material utilizable hoy | Plantillas manuales enlazadas arriba y [caso sintético](docs/examples/synthetic-journey/README.md); su cobertura es documental, no un esquema ejecutable |
| Interfaces y responsabilidades | [Interoperabilidad](https://github.com/denispaiva/vcx/blob/main/docs/architecture/interoperability.md) y [matriz](https://github.com/denispaiva/vcx/blob/main/docs/architecture/responsibility-matrix.md), propuestas compartidas |
| Gobierno conceptual de custodia, competencias y contrato público | [VCX-D089 en la revisión `973de21dc1c3a32b6549b975e59d3d641b195ef5`](https://github.com/denispaiva/vcx/blob/973de21dc1c3a32b6549b975e59d3d641b195ef5/docs/decisions/README.md); la decisión no implementa controles ni elige una instancia |
| Autoridad y asuntos abiertos restantes | [Decisiones](https://github.com/denispaiva/vcx/blob/main/docs/decisions/README.md); no hay todavía una instancia propietaria de su seguimiento |
| Trabajo documental de esta etapa | [Plan de curación](https://github.com/denispaiva/vcx/blob/main/docs/superpowers/plans/2026-10-30-blends-cellar-curation.md); su evidencia se conserva en el [reporte](https://github.com/denispaiva/vcx/blob/main/docs/superpowers/reports/2026-10-30-blends-cellar-curation.md) |
| Validación del modelo mínimo | [Diseño](docs/superpowers/specs/2026-12-12-synthetic-journey-design.md), [plan](docs/superpowers/plans/2026-12-12-synthetic-journey.md) y [matriz de cobertura](docs/examples/synthetic-journey/coverage.md) locales |

Blends será consumidor de la información de Cellar para coordinar el tramo de idea; no es un requisito para leer y conservar su contexto documental. Brix recibe entradas explícitas y produce instrumentos o resultados que la instancia puede custodiar. Cellar no redefine el método de Blends ni absorbe las capacidades internas de Brix. La independencia ejecutable y el aislamiento entre instancias siguen sin demostrarse.

La autoridad sobre propósito y decisiones concretas debe asignarse explícitamente cuando se organice su seguimiento: el responsable del portfolio en las ideas y el PO del proyecto desde la graduación, conservando ambas asignaciones. La ubicación de primer nivel no resuelve esa asignación ni crea un roadmap. Tampoco se han elegido backend, formato persistente o versión ejecutable del producto.

## Resultado actual y próximo paso propuesto

El [caso sintético](docs/examples/synthetic-journey/README.md) representa identidad estable, procedencia, revisiones, decisiones y referencias de ingreso y graduación, separando ciclo de vida y estado de trabajo. La [matriz](docs/examples/synthetic-journey/coverage.md) conserva las brechas de la línea base, su cobertura final y los límites de lo demostrado. La especificación semántica posterior establece el comportamiento esperado sin elegir almacenamiento o transporte.

El próximo paso documental es revisar conjuntamente esta definición, la especificación y el diseño de evidencia. H-01, H-02 y H-03 están resueltos documentalmente por VCX-D089, sin controles ejecutables; H-04, T-01 y T-02 permanecen pendientes y bloquean cualquier plan ejecutable. No se han elegido backend, protocolo, esquema, CLI, proveedor, primera instancia ni adaptador. El código de cada proyecto vive en su propio repositorio, según VCX-D029; las decisiones sobre primera instancia y propiedad canónica se mantienen en el registro compartido, sin listas de estado paralelas.

## Licencia

MIT. Ver [LICENSE](LICENSE).
