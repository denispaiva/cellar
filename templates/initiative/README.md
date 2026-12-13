# {{display_name}}

Plantilla documental para idea o proyecto. Resolver los marcadores al instanciar y retirar las instrucciones de plantilla. Los campos son contexto documental; no crean un roadmap o contrato ejecutable.

## Identidad

| Campo | Valor | Significado |
|---|---|---|
| `initiativeId` | `{{initiative_id}}` | Identidad estable; independiente de movimientos o nombres visibles |
| `displayName` | Título de este documento | Nombre visible; cambiarlo no modifica la identidad |
| `kind` | `{{initiative_kind}}` | `idea` o `project` |
| `cellarId` | `{{cellar_id}}` | Portfolio propietario |
| `ownerRef` | `{{owner_ref}}` | Referencia al responsable del propósito y las decisiones; su historia se conserva al graduar |
| `productOwnerRef` | `{{product_owner_ref}}` | PO asignado al graduar; declarar pendiente mientras sea idea si todavía no existe |
| `lifecycleState` | `{{lifecycle_state}}` | Estado del ciclo de iniciativa; no es el estado del trabajo planificado |
| `revisionRef` | `{{revision_ref}}` | Revisión activa de este contexto; no prescribe un formato de persistencia |
| `codeRef` | `{{code_ref}}` | Ubicación canónica del código; indicar si aún no existe o no aplica |

## Procedencia

| Campo | Referencia canónica |
|---|---|
| `captureRef` | `{{capture_ref}}` |
| `submissionRef` | `{{submission_ref}}` |
| `ideaDocumentRef` | `{{idea_document_ref}}` |
| `councilReportRef` | `{{council_report_ref}}` |
| `admissionDecisionRef` | `{{admission_decision_ref}}` |

Estas referencias preservan las fuentes de captura, preparación, asesoría y admisión; no copian su contenido como otra versión editable.

## Misión

{{mission}}

## Visión

{{vision}}

## Destinatarios, alcance y objetivos

{{audience_scope_and_goals}}

## Contexto de entrada

{{current_context}}

Describir la situación actual, la pregunta o resultado buscado y las dependencias necesarias para esta iniciativa. Enlazar contexto ajeno solo cuando sea pertinente.

## Preparación y evolución

| Campo | Referencia canónica |
|---|---|
| `referenceArchitectureRef` | `{{reference_architecture_ref}}` |
| `finopsRef` | `{{finops_ref}}` |
| `budgetDecisionRef` | `{{budget_decision_ref}}` |
| `workStatusRef` | `{{work_status_ref}}` |
| `explorationRef` | `{{exploration_ref}}` |
| `definitionRef` | `{{definition_ref}}` |

Una arquitectura, una estimación o un presupuesto no cambian por sí solos el ciclo de vida. El estado de trabajo pertenece a su planificación y se referencia sin copiarlo aquí.

## Fuentes de trabajo

| Campo | Referencia canónica |
|---|---|
| `planningRef` | `{{planning_ref}}` |
| `backlogRef` | `{{backlog_ref}}` |
| `decisionRefs` | `{{decisions_ref}}` |
| `evidenceRefs` | `{{evidence_ref}}` |
| `handoffRef` | `{{handoff_ref}}` |
| `governanceRef` | `{{governance_ref}}` |

Las referencias pueden apuntar a fuentes existentes o almacenamientos declarados. Si algo está pendiente o no aplica, indicarlo en vez de crear archivos vacíos o una segunda fuente editable. Un cambio de estado o graduación conserva identidad y relaciones históricas.

## Preparación del contexto

Revisar también la plantilla de `AGENTS.md` y resolver sus referencias según el destino. Declarar las verificaciones apropiadas al proyecto; no copiar comandos de otro producto por similitud de estructura.
