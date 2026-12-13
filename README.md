# Cellar · producto

Proyecto de primer nivel de VCX, par de Blends. Primera curación documental: 2026-10-30, bajo el acuerdo VCX-D020 del [registro](https://github.com/denispaiva/vcx/blob/main/docs/decisions/README.md).

## Misión

Ofrecer una estructura y mecanismos portables para organizar y custodiar ideas, proyectos, configuración, decisiones, estado y evidencia de un portfolio, y para conducir sus proyectos después de graduar bajo el método que define Blends.

## Visión

Que cada equipo pueda crear y conservar un portfolio propio, legible y recuperable con independencia del orquestador, y conducir sus proyectos con sus Product Owners (PO), preservando la identidad y el contexto de sus iniciativas.

## Destinatarios y alcance

Se dirige a propietarios y custodios de portfolios, equipos y consumidores autorizados de sus datos. El producto define organización, referencias, configuración y mecanismos de acceso y recuperación, y cómo se conduce un proyecto bajo el método adoptado; cada instancia conserva los datos concretos del portfolio y conduce sus proyectos. Custodia y conducción son dos responsabilidades distinguidas, no dos módulos ni servicios; su separación ejecutable no tiene necesidad demostrada. La [frontera con el método](https://github.com/denispaiva/vcx/blob/main/docs/architecture/responsibility-matrix.md#1-método-y-conducción) es la fuente de ese reparto, derivado de VCX-D029.

**Entradas previstas:** identidad, configuración, perfiles adoptados, iniciativas, decisiones y declaraciones de almacenamiento.

**Resultados previstos:** un portfolio organizado y accesible por interfaces explícitas, con estado y evidencia recuperables desde sus fuentes declaradas, y proyectos conducidos bajo el método adoptado.

Cellar conduce los proyectos bajo el método de Blends sin redefinir sus reglas, y no concentra las interfaces internas de Brix. Una instancia no exige copiar todo el código, bases operativas o credenciales dentro de una carpeta. El alcance ejecutable del producto y sus interfaces deben detallarse antes de implementarlos.

## Plantillas documentales

- [Plantilla de ideas](templates/idea/README.md): propuesta enriquecida para revisión humana y consejo, anterior a su aceptación en el portfolio.
- [Plantilla FinOps](templates/finops/README.md): documento posterior al ingreso, construido desde un modelo de arquitectura de referencia de Brix, con supuestos, escenarios y decisión de presupuesto.
- [Plantilla de Cellar](templates/cellar/README.md): identidad, custodia, configuración, iniciativas y recuperación.
- [Plantilla de iniciativa](templates/initiative/README.md): contexto propio para una idea o proyecto.
- [Plantilla de instrucciones locales](templates/initiative/AGENTS.md): entrada de contexto para participantes y agentes.

Uso manual: copiar solo la plantilla requerida al destino que se haya acordado, resolver todos los marcadores `{{...}}` y comprobar las referencias desde su nueva ubicación. No copiar por defecto el portfolio o los datos de otro equipo. No existe todavía un generador, wizard o exportador implementado en esta estructura.

## Estado y contexto

El [modelo mínimo de iniciativa](docs/initiative-model.md) precisa la información del [primer recorrido Cellar–Blends](https://github.com/denispaiva/vcx/blob/main/docs/superpowers/specs/2026-10-30-cellar-blends-first-journey-design.md). Sigue siendo una propuesta para revisar. El [recorrido sintético](docs/examples/synthetic-journey/README.md) comprobó la representación de sus 28 campos conceptuales y motivó la alineación de la plantilla general; no demuestra contratos, permisos, aislamiento o recuperación ejecutables.

La propuesta de idea usa su plantilla específica durante el [ingreso](https://github.com/denispaiva/blends/blob/main/docs/idea-intake.md). El registro en Cellar ocurre después de revisar el reporte del consejo y recibir la confirmación humana; un borrador aún no aceptado no figura como iniciativa activa, aunque se custodie, y puede prepararse sin haber elegido todavía la instancia de destino.

Esta carpeta contiene la definición del producto y las plantillas; [`solera`](https://github.com/denispaiva/solera) es la instancia de este workspace, en su propio repositorio privado desde el 2026-11-09 (VCX-D063); VCX-D009 y VCX-D053 fijan su nombre, propietario y ubicación.

Para trabajar: leer este documento y [AGENTS.md](AGENTS.md). Consultar [interoperabilidad](https://github.com/denispaiva/vcx/blob/main/docs/architecture/interoperability.md), [matriz](https://github.com/denispaiva/vcx/blob/main/docs/architecture/responsibility-matrix.md) y [decisiones](https://github.com/denispaiva/vcx/blob/main/docs/decisions/README.md) según la tarea.

## Fuentes de trabajo y dependencias

| Tema | Fuente canónica y situación |
|---|---|
| Identidad, ciclo y referencias de iniciativas | [Modelo mínimo](docs/initiative-model.md), propuesto; todavía no es un esquema ejecutable |
| Material utilizable hoy | Plantillas manuales enlazadas arriba y [caso sintético](docs/examples/synthetic-journey/README.md); su cobertura es documental, no un esquema ejecutable |
| Interfaces y responsabilidades | [Interoperabilidad](https://github.com/denispaiva/vcx/blob/main/docs/architecture/interoperability.md) y [matriz](https://github.com/denispaiva/vcx/blob/main/docs/architecture/responsibility-matrix.md), propuestas compartidas |
| Autoridad y asuntos abiertos | [Decisiones](https://github.com/denispaiva/vcx/blob/main/docs/decisions/README.md); no hay todavía una instancia propietaria de su seguimiento |
| Trabajo documental de esta etapa | [Plan de curación](https://github.com/denispaiva/vcx/blob/main/docs/superpowers/plans/2026-10-30-blends-cellar-curation.md); su evidencia se conserva en el [reporte](https://github.com/denispaiva/vcx/blob/main/docs/superpowers/reports/2026-10-30-blends-cellar-curation.md) |
| Validación del modelo mínimo | [Diseño](docs/superpowers/specs/2026-12-12-synthetic-journey-design.md), [plan](docs/superpowers/plans/2026-12-12-synthetic-journey.md) y [matriz de cobertura](docs/examples/synthetic-journey/coverage.md) locales |

Blends será consumidor de la información de Cellar para coordinar el tramo de idea; no es un requisito para leer y conservar su contexto documental. Brix recibe entradas explícitas y produce instrumentos o resultados que la instancia puede custodiar. Cellar no redefine el método de Blends ni absorbe las capacidades internas de Brix. La independencia ejecutable y el aislamiento entre instancias siguen sin demostrarse.

La autoridad sobre propósito y decisiones concretas debe asignarse explícitamente cuando se organice su seguimiento: el responsable del portfolio en las ideas y el PO del proyecto desde la graduación, conservando ambas asignaciones. La ubicación de primer nivel no resuelve esa asignación ni crea un roadmap. Tampoco se han elegido backend, formato persistente o versión ejecutable del producto.

## Resultado actual y próximo paso propuesto

El [caso sintético](docs/examples/synthetic-journey/README.md) representa identidad estable, procedencia, revisiones, decisiones y referencias de ingreso y graduación, separando ciclo de vida y estado de trabajo. La [matriz](docs/examples/synthetic-journey/coverage.md) conserva las brechas de la línea base, su cobertura final y los límites de lo demostrado.

El próximo paso propuesto es diseñar contratos independientes del almacenamiento para registrar, leer y actualizar por identidad y revisión, transicionar con autoridad, resolver referencias y reanudar una graduación interrumpida. Ese alcance requiere diseño y aprobación posteriores: este resultado no selecciona backend, protocolo, formato persistente o versión ejecutable. El código de cada proyecto vive en su propio repositorio, según VCX-D029; las decisiones sobre primera instancia y propiedad canónica se mantienen en el registro compartido, sin listas de estado paralelas.

## Licencia

MIT. Ver [LICENSE](LICENSE).
