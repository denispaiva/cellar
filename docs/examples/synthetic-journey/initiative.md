# Rutas frescas

**Caso completamente ficticio; no representa una iniciativa, evidencia o autorización real.** Este documento reinstancia la plantilla general después de medir sus brechas en la línea base `b33adcc`; la comparación se conserva en [`coverage.md`](./coverage.md).

## Identidad

| Campo | Valor | Significado |
|---|---|---|
| `initiativeId` | `synthetic-initiative-001` | Identidad estable; es la misma asignada al admitir la propuesta |
| `displayName` | Título de este documento | Nombre visible «Rutas frescas»; cambiarlo no modifica la identidad |
| `kind` | `project` | Resultado de `graduation-decision-001` |
| `cellarId` | `synthetic-cellar-001` | Portfolio ficticio propietario |
| `ownerRef` | `synthetic-role-portfolio-owner` | Responsable del propósito y las decisiones previas conservado en la historia |
| `productOwnerRef` | `synthetic-role-product-owner` | PO asignado por `graduation-decision-001`; coexiste con `ownerRef` |
| `lifecycleState` | `graduated` | Estado del ciclo; no es el estado del trabajo planificado |
| `revisionRef` | `initiative-r4` | Revisión activa del contexto sintético |
| `codeRef` | No existe | El caso no crea ni presupone un repositorio de código |

## Procedencia

| Campo | Referencia canónica |
|---|---|
| `captureRef` | `capture-r1`, conservada en [`proposal.md#explicación-original`](./proposal.md#explicación-original) |
| `submissionRef` | `synthetic-submission-001` en [`proposal.md`](./proposal.md) |
| `ideaDocumentRef` | [`proposal.md`](./proposal.md), revisión `proposal-r1` |
| `councilReportRef` | `council-report-001` en [`README.md#registros-propios-de-este-caso`](./README.md#registros-propios-de-este-caso) |
| `admissionDecisionRef` | `admission-decision-001` en [`README.md#registros-propios-de-este-caso`](./README.md#registros-propios-de-este-caso) |

Estas referencias conservan captura, preparación, asesoría y admisión sin copiar su contenido como otra fuente editable.

## Misión

Hacer comparables opciones peatonales ficticias según sombra estimada y procedencia conocida, comunicando sus límites.

## Visión

Que una persona del escenario pueda elegir una ruta entendiendo la incertidumbre de los datos, sin confundir una estimación con una garantía.

## Destinatarios, alcance y objetivos

El caso considera peatones y custodios de información ficticios. El alcance del proyecto graduado es preparar una validación documental de un prototipo limitado; no cubre rutas reales, seguridad personal, operación, despliegue ni adquisición de servicios. Su objetivo observable es comparar la alternativa manual y un prototipo en el escenario sintético.

## Contexto de entrada

La propuesta ingresó como «Mapa de sombra peatonal» mediante `admission-decision-001` y conservó `synthetic-initiative-001`. `graduation-decision-001` evaluó `initiative-r3`, asignó `synthetic-role-product-owner` y autorizó publicar `initiative-r4` con el nombre visible «Rutas frescas». El renombre, el cambio de tipo y la ubicación de este archivo no alteran su identidad.

La planificación ficticia está en `planning-r1` con estado de trabajo `planned`. Ese estado no reemplaza el antecedente de ciclo `graduated`. El corte y la reanudación se describen en el [registro del caso](./README.md#interrupción-y-reanudación); no constituyen recuperación ejecutable.

## Preparación y evolución

| Campo | Referencia canónica |
|---|---|
| `referenceArchitectureRef` | `reference-architecture-r1` en [`finops.md#base-y-revisiones`](./finops.md#base-y-revisiones) |
| `finopsRef` | [`finops.md`](./finops.md), revisión `finops-r1` |
| `budgetDecisionRef` | `budget-decision-001` en [`README.md#registros-propios-de-este-caso`](./README.md#registros-propios-de-este-caso) |
| `workStatusRef` | `planning-r1`, estado `planned`, localizado por [`README.md#recorrido`](./README.md#recorrido) |
| `explorationRef` | `exploration-record-001`, localizado por [`README.md#recorrido`](./README.md#recorrido) |
| `definitionRef` | `definition-r1`, localizado por [`README.md#recorrido`](./README.md#recorrido) |

Arquitectura, estimación y presupuesto no cambian por sí solos el ciclo. `workStatusRef` referencia el estado de planificación sin copiarlo como otro estado editable.

## Fuentes de trabajo

| Campo | Referencia canónica |
|---|---|
| `planningRef` | `planning-r1`, localizado por el [registro del recorrido](./README.md#recorrido) |
| `backlogRef` | No aplica todavía; no se crea un archivo vacío |
| `decisionRefs` | [`README.md#registros-propios-de-este-caso`](./README.md#registros-propios-de-este-caso) |
| `evidenceRefs` | `gate-evidence-001` en [`README.md#registros-propios-de-este-caso`](./README.md#registros-propios-de-este-caso) |
| `handoffRef` | [`README.md#interrupción-y-reanudación`](./README.md#interrupción-y-reanudación) |
| `governanceRef` | [`cellar.md`](./cellar.md); no hay perfil ejecutable adoptado |

Las referencias identifican sus fuentes; este documento no copia sus decisiones, evidencia, estimaciones ni estado de trabajo.

## Preparación del contexto

La entrada de agentes de una instancia futura deberá resolver su propia plantilla y verificaciones. Este caso no copia comandos, permisos o supuestos de otro producto.
