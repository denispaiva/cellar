# FinOps de Rutas frescas

**Caso completamente ficticio; no representa costos, consumo, presupuesto ni autorización real.** Los importes usan unidades monetarias sintéticas para comprobar separaciones documentales y no son precios de mercado.

## Base y revisiones

| Campo | Valor | Significado |
|---|---|---|
| `initiativeRef` | `synthetic-cellar-001 + synthetic-initiative-001`, revisión `initiative-r1` | Idea aceptada sobre la que se preparó la estimación |
| `admissionDecisionRef` | `admission-decision-001` | Decisión de ingreso; no autoriza este presupuesto |
| `referenceArchitectureRef` | `reference-architecture-r1` | Modelo ficticio propuesto por Brix |
| `scenarioRef` | `scenario-manual-r1` y `scenario-prototype-r1` | Alternativas comparadas |
| `estimateRevision` | `finops-r1` | Revisión de esta estimación |
| `period` | `synthetic-period-001` | Período ilustrativo sin correspondencia calendario real |
| `currency` | `UMS` | Unidad monetaria sintética; no es una divisa ni requiere conversión |
| `ownerRef` | `synthetic-role-portfolio-owner` | Responsable ficticio de mantener la estimación |
| `analysisAuthorizationRef` | No aplica: la redacción documental no consume servicios ni fondos | No se infiere una autorización de análisis real |

## Objetivo y alcance que se pide autorizar

Se solicita comparar una observación manual ficticia con un prototipo limitado para decidir si la estimación de sombra aporta aprendizaje. La unidad de valor es una pregunta asesina respondida con procedencia y límites explícitos. Quedan excluidos despliegue, operación, datos reales, compromisos de proveedor y fases posteriores.

## Componentes, actividades y factores de consumo

| `costItemId` | Escenario y actividad | Fase y `costPool` | Unidad, cantidad y tarifa | Fórmula | Fuente, fecha e incertidumbre |
|---|---|---|---|---|---|
| `synthetic-cost-001` | Observación manual | Exploración; atención humana | 8 horas ficticias × 1 UMS | `8 × 1 = 8 UMS` | Supuesto creado el 2026-12-12; no es una tarifa laboral real |
| `synthetic-cost-002` | Preparación del prototipo | Exploración; atención humana | 6 horas ficticias × 1 UMS | `6 × 1 = 6 UMS` | Supuesto del caso; incertidumbre alta |
| `synthetic-cost-003` | Cálculo del prototipo | Exploración; servicio técnico | 10 unidades ficticias × 1 UMS | `10 × 1 = 10 UMS` | No corresponde a un proveedor o tarifa real |
| `synthetic-cost-004` | Datos del prototipo | Exploración; servicio externo | 8 unidades ficticias × 1 UMS | `8 × 1 = 8 UMS` | Disponibilidad y precio reales desconocidos |

No se asigna tarifa monetaria real a la atención humana. Las UMS solo permiten comprobar fórmulas y cobertura.

## Escenarios y supuestos

| Escenario | Alcance | Estimación sintética | Supuesto decisivo |
|---|---|---:|---|
| `scenario-manual-r1` | Observación manual acotada | 8 UMS | Puede responder la primera pregunta sin prototipo |
| `scenario-prototype-r1` | Preparación, cálculo y datos ficticios | 24 UMS | La automatización agrega aprendizaje suficiente para justificar el costo adicional |

Los escenarios no son proyecciones reales. Cambiar arquitectura, alcance, unidades o supuestos obliga a otra revisión.

## Compromisos, consumo y asignaciones

No existen contratos, suscripciones, créditos, promociones ni consumo real. Las cuatro líneas son costos variables o de actividad inventados para el ejemplo; no se asignan desde una fuente compartida ni se contabilizan en otra iniciativa.

## Presupuesto, proyección y gasto real

| Dimensión | Valor | Estado y fuente |
|---|---:|---|
| Presupuesto propuesto | 10 UMS | `scenario-manual-r1` más margen sintético de 2 UMS |
| Presupuesto aprobado | Máximo 10 UMS | `budget-decision-001`, solo para la exploración ficticia y `synthetic-period-001` |
| Proyección | 8 UMS | Estimación de `scenario-manual-r1`; no es gasto |
| Gasto real | no incurrido ni conciliado | No existe ledger, factura o fuente de billing porque el caso no opera |

La alternativa de 24 UMS no fue autorizada. La admisión previa de la idea tampoco autoriza consumo.

## Límites, alertas y recuperación

`budget-decision-001` documenta un máximo ficticio de 10 UMS y exige pausar antes de ampliar alcance. Una alerta documental al 75 % facilita revisión, pero **no es un límite duro** ni demuestra bloqueo técnico. No existe compromiso que cancelar; si una operación real se diseñara después, debería definir autoridad, idempotencia, conciliación y salida.

## Revisión y decisión humana

`budget-decision-001` fue emitida en el caso por `synthetic-role-portfolio-owner` sobre `reference-architecture-r1`, `scenario-manual-r1` y `finops-r1`. Autoriza como máximo 10 UMS durante `synthetic-period-001` para exploración y no autoriza el prototipo, otra fase, dinero real ni una ampliación automática.

## Pendientes y próxima revisión

Antes de cualquier uso real faltarían fuentes de precios, moneda, período, arquitectura aprobada, cantidades, autoridad financiera, mecanismo de límite y fuente de gasto. Cualquier cambio material exige revisar la estimación y obtener una decisión nueva; este ejemplo no transfiere su presupuesto a otra revisión.
