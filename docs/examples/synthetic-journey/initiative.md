# Rutas frescas

**Caso completamente ficticio; no representa una iniciativa, evidencia o autorización real.** Este documento instancia sin ampliaciones la plantilla general vigente en la línea base `b33adcc`; sus ausencias se evaluarán antes de modificarla.

## Identidad

| Campo | Valor | Significado |
|---|---|---|
| `initiativeId` | `synthetic-initiative-001` | Identidad estable; es la misma asignada al admitir la propuesta |
| `kind` | `project` | Resultado de `graduation-decision-001` |
| `cellarId` | `synthetic-cellar-001` | Portfolio ficticio propietario |
| `owner` | `synthetic-role-portfolio-owner` | Responsable del propósito y las decisiones previas conservado en la historia |
| `status` | `graduated` | Estado del ciclo según la plantilla de base |
| `codeRef` | No existe | El caso no crea ni presupone un repositorio de código |

## Misión

Hacer comparables opciones peatonales ficticias según sombra estimada y procedencia conocida, comunicando sus límites.

## Visión

Que una persona del escenario pueda elegir una ruta entendiendo la incertidumbre de los datos, sin confundir una estimación con una garantía.

## Destinatarios, alcance y objetivos

El caso considera peatones y custodios de información ficticios. El alcance del proyecto graduado es preparar una validación documental de un prototipo limitado; no cubre rutas reales, seguridad personal, operación, despliegue ni adquisición de servicios. Su objetivo observable es comparar la alternativa manual y un prototipo en el escenario sintético.

## Contexto de entrada

La propuesta ingresó como «Mapa de sombra peatonal» mediante `admission-decision-001` y conservó `synthetic-initiative-001`. `graduation-decision-001` evaluó `initiative-r3`, asignó `synthetic-role-product-owner` y autorizó publicar `initiative-r4` con el nombre visible «Rutas frescas». El renombre, el cambio de tipo y la ubicación de este archivo no alteran su identidad.

La planificación ficticia está en `planning-r1` con estado de trabajo `planned`. Ese estado no reemplaza el antecedente de ciclo `graduated`. El corte y la reanudación se describen en el [registro del caso](./README.md#interrupción-y-reanudación); no constituyen recuperación ejecutable.

## Fuentes de trabajo

| Tema | Referencia canónica |
|---|---|
| Roadmap y planificación | `planning-r1`, localizado por el [registro del recorrido](./README.md#recorrido) |
| Backlog | No aplica todavía; no se crea un archivo vacío |
| Arquitectura y dependencias | [`finops.md#base-y-revisiones`](./finops.md#base-y-revisiones), que referencia `reference-architecture-r1` |
| Decisiones | [`README.md#registros-propios-de-este-caso`](./README.md#registros-propios-de-este-caso) |
| Evidencia | `gate-evidence-001` en [`README.md#registros-propios-de-este-caso`](./README.md#registros-propios-de-este-caso) |
| Continuidad entre sesiones | [`README.md#interrupción-y-reanudación`](./README.md#interrupción-y-reanudación) |
| Gobierno y autoridad adoptados | [`cellar.md`](./cellar.md); no hay perfil ejecutable adoptado |

Las referencias identifican sus fuentes; este documento no copia sus decisiones, evidencia, estimaciones ni estado de trabajo.

## Preparación del contexto

La entrada de agentes de una instancia futura deberá resolver su propia plantilla y verificaciones. Este caso no copia comandos, permisos o supuestos de otro producto.
