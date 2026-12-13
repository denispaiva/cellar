# Álamo

**Caso completamente ficticio; no representa una instancia ni una autorización real.** Este documento instancia la plantilla de Cellar solo para validar su cobertura. Sus referencias de almacenamiento, acceso y recuperación son declaraciones documentales, no mecanismos implementados.

Revisión documental del caso: `cellar-r1`.

| Campo | Valor | Significado |
|---|---|---|
| `cellarId` | `synthetic-cellar-001` | Identidad estable de esta instancia ficticia |
| `owner` | `synthetic-role-portfolio-owner` | Responsable ficticio del propósito y las decisiones del portfolio |
| `custodian` | `synthetic-role-custodian` | Responsable ficticio de mantener este caso documental |
| `purpose` | Validar el recorrido documental de una iniciativa sin operar un portfolio real | Propósito y límite del portfolio |
| `team` | `synthetic-role-portfolio-owner`, `synthetic-role-custodian` y, desde la graduación, `synthetic-role-product-owner` | Participantes ficticios; sus alcances se describen en el [recorrido](./README.md#recorrido) |
| `initiativeIndexRef` | [`README.md#índice-de-iniciativas`](./README.md#índice-de-iniciativas) | Fuente que identifica y localiza las iniciativas sin copiar su estado |
| `adoptedVersionsRef` | [`README.md#línea-base-y-procedencia`](./README.md#línea-base-y-procedencia) | Revisiones utilizadas y su estado de adopción |
| `policyProfileRef` | Pendiente; el caso no adopta un perfil de gobierno ejecutable | No se inventa una versión ni una política particular |
| `configurationRef` | No aplica a esta validación documental | No existe configuración activa derivada de la plantilla |
| `portfolioDecisionsRef` | [`README.md#registros-propios-de-este-caso`](./README.md#registros-propios-de-este-caso) | Fuente de decisiones sintéticas transversales |
| `storageRefs` | Revisión Git de estos documentos y referencias externas fijadas en la procedencia | Declaración conceptual; no describe una instancia desplegada |
| `recoveryRef` | Pendiente de contrato ejecutable; la historia Git solo permite reproducir este ejemplo | No se afirma respaldo o restauración implementados |
| `accessPolicyRef` | Autoridad documental descrita por rol en este caso; permisos ejecutables no implementados | No sustituye verificación de acceso en un almacenamiento real |

## Iniciativas y memoria

La iniciativa ficticia se localiza mediante el índice y conserva su contexto activo en [`initiative.md`](./initiative.md). La propuesta previa, la estimación y la matriz viven en fuentes separadas porque tienen identidad y propósito propios; no duplican el estado activo de la iniciativa.

## Comprobación de preparación

Los marcadores de la plantilla fueron resueltos y las referencias previstas están declaradas. Este Cellar no está listo para uso operativo: carece deliberadamente de almacenamiento, permisos y recuperación ejecutables, y las versiones externas fijadas para validar no se presentan como adoptadas.
