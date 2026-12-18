# Skill Quality Assessment Report

---

## Assessment Summary

| Property | Value |
|----------|-------|
| Skill | qa-reporte |
| Framework | Skill Quality Assurance Framework |
| Assessment Date | 2026-12-16T21:54:12Z |
| Trace | trz-20261216-agnostico-v11 |
| Workflow Health | PASS |
| Overall Recommendation | APPROVED |

# Overall Scores

| Dimension | Score |
|-----------|------:|
| Design Quality | 79 |
| Execution Quality | 94 |
| Overall Quality | 86 |
| Risk Level | MEDIUM |

Design Quality es el promedio redondeado de intent, instruction y QA. Overall Quality es el promedio redondeado de diseño y ejecución. El riesgo general es el más alto de los cuatro revisores. Un riesgo HIGH deja la recomendación en REQUIRES REVISION como máximo. Las notas salen de `scripts/calculator.py`.

# Skill Classification

| Property | Value |
|----------|-------|
| Domain | QA agnostico |
| Capability | qa-reporte |

# Reviewer Summary

| Reviewer | Status | Score | Risk |
|----------|--------|------:|------|
| Intent Reviewer | PARTIAL | 76 | MEDIUM |
| Instruction Reviewer | PARTIAL | 80 | MEDIUM |
| QA Reviewer | PARTIAL | 82 | MEDIUM |
| Eval Results Reviewer | PASS | 94 | LOW |

# Executive Findings

## Strengths

- La corrida v11 releyó el texto vigente y los outputs de `qa-reporte-workspace/iteration-1`.
- Tasa de aserciones releída: 33/33.

## Weaknesses

- La recomendación sale de la calculadora oficial con las notas de los revisores, sin ajustarlas.

## Risks

- Riesgo general MEDIUM. Recomendación APPROVED.

# Reviewer Findings

## Intent Review

### Findings

- **INFO** (verifiability): Hay una sola conducta cuando el Plan no trae pass_rate_min o flakiness_max: no se detiene el Paso 1, no se escriben 95 ni 2, origen queda no_declarado, registro es exactamente No declarado y valor no se escribe. El guardrail 4, las entradas y el Paso 1 dicen lo mismo. La Regla 1 no usa esos umbrales.
- **INFO** (completeness): estado se copia del registro o del catálogo. El catálogo es Abierto y Cerrado. Si el registro no trae uno de esos dos literales, el defecto no entra en defectos y campos_faltantes incluye estado. Solo Abierto cuenta como abierto.
- **WARNING** (completeness): No queda fijado qué elemento de la ejecución se convierte en un DEF-NN. El Paso 2 normaliza cada defecto y clasifica los fallos, y la entrada 3 es un catálogo opcional. No se dice si cada fallo genera un defecto ni cómo se fusiona el catálogo.
- **WARNING** (completeness): La description promete análisis de cobertura y clasificación por severidad/tipo. En el cuerpo no hay métrica de cobertura. La clasificación operativa es severidad y causa. El dictamen tiene tres valores, entre ellos APROBADO CON OBSERVACIONES.
- **WARNING** (clarity): El Paso 1 exige Total = Passed + Failed + Flaky + Skipped. Las fórmulas usan total_ejecutadas, passed y flaky. El texto no iguala Total con total_ejecutadas ni dice si Skipped entra en el denominador.
- **WARNING** (verifiability): La entrada de ejecución es el glob EXEC-*.md o resumen-ejecucion.json, sin regla de agregación si hay varios EXEC y sin precedencia si el Markdown y el JSON traen cifras distintas. Los criterios del Plan se atribuyen a qa-planificacion sin nombre de archivo ni claves.
- **WARNING** (verifiability): TC-XXX no tiene patrón de reconocimiento. DEF-NN sí lo tiene (^DEF-\d{2}$). Con la forma en X no se puede decidir de manera unívoca qué tokens cuentan como caso pedido.
- **WARNING** (verifiability): Si faltan los enteros de severidad Alta y el texto dice que se ejecutó o no el 100 %, el Paso 3 escribe 1 y 1, o 1 y 0. Esas frases no son literales. Se fabrican conteos que no estaban en el registro.

### Recommendations

- Fijar la unidad de DEF-NN: un defecto por fallo, solo los IDs del catálogo, o una regla de fusión explícita.
- Igualar por escrito Total y total_ejecutadas, y declarar si Skipped entra en el denominador.
- Definir archivo y claves de pass_rate_min y flakiness_max, la agregación de varios EXEC-*.md y el patrón de TC-XXX.

## Instruction Review

### Findings

- **INFO** (INSTRUCTION_CONSISTENCY): La parada del Paso 1 queda limitada a la paridad rota o al archivo de ejecución ausente. Un Plan presente sin pass_rate_min o flakiness_max no es esa parada y no se rellena con 95 ni con 2. El eval 4 espera ese contrato.
- **WARNING** (EXECUTION_DETERMINISM): La causa usa el primer criterio de la lista. Las cuatro reglas de impacto no tienen ese orden. Pérdida de datos en un flujo secundario cumple a la vez Bloqueante / Crítico y Mayor / Alto. Si el flujo secundario tiene workaround, ninguna regla asigna severidad y el esquema igual exige el enum.
- **WARNING** (CONTRACT_MISMATCH): Las reglas de oro y el Paso 6 exigen al menos un TC-XXX para listo_para_retro true. La description del esquema no lo exige: pide dictamen de una regla, scorecard, estado, N = M + X, X = 0, huérfanos = 0 y campos_faltantes vacío. Con listas vacías y campos vacíos el esquema acepta true y la skill exige false.
- **WARNING** (EVAL_ORACLE): El eval 5 ahora exige el motivo con métricas, ausencia de TC-XXX y datos incompletos de severidad Alta, y campos_faltantes con los dos nombres. No exige porcentaje_alta 0, ni ejecucion_alta_cumple false, ni el veredicto. Un JSON con otro veredicto cumple las aserciones escritas.
- **LOW** (OUTPUT_CONTRACT): proyecto, version y fecha son obligatorios y ningún paso indica el campo de entrada del que salen. fecha solo valida con el patrón de calendario, así que No declarado no entra en ese campo.

### Recommendations

- Ordenar las cuatro reglas de impacto como primer criterio, de mayor a menor, y fijar una sola severidad cuando el flujo secundario tiene workaround.
- Hacer que el esquema rechace listo_para_retro true cuando no hay ningún TC-XXX.
- En el eval 5, afirmar porcentaje_alta 0, ejecucion_alta_cumple false y el veredicto que fija el Paso 4.

## QA Review

### Findings

- **INFO** (HALLUCINATION_PREVENTION): El caso del eval 4 tiene una sola conducta en el texto vigente. El Plan sin números no detiene la etapa y no aplica 95 ni 2. El dictamen BLOQUEADO (NO-GO) sale de la Regla 1 por el defecto Crítico abierto, que no usa esos umbrales. Guardrail 4, entradas, Paso 1, Paso 4 y eval 4 ya no exigen resultados opuestos.
- **WARNING** (EVALUATION_METHODOLOGY): El Paso 3 fija porcentaje_alta 0 y ejecucion_alta_cumple false cuando faltan los enteros de Alta y no hay frase. El eval 5 no afirma esos dos valores ni el veredicto. Un resumen puede dejar el gate de Alta en true, cumplir las aserciones escritas y aprobar el eval.
- **WARNING** (OUTPUT_CONTRACT): La skill deja listo_para_retro en false cuando no hay ningún TC-XXX. El esquema no rechaza listo_para_retro true con las cuatro listas vacías si campos_faltantes está vacío. Su descripción de ese booleano no menciona TC-XXX.
- **INFO** (CONTEXT): La etapa reporta calidad, no modifica código y no hace la retrospectiva. Las fórmulas, los tres veredictos y los enums de severidad, causa y estado dicen lo mismo en la skill y en el esquema para el catálogo Abierto y Cerrado.

### Recommendations

- Añadir en el eval 5 aserciones de porcentaje_alta 0 y ejecucion_alta_cumple false.
- Hacer que el esquema rechace listo_para_retro true cuando no hay ningún TC-XXX.

## Eval Results Review

### Findings

- **INFO** (EXECUTION_SUCCESS): Los cinco evals emiten reporte-calidad-release.md y resumen-reporte.json. Los cinco JSON validan contra assets/reporte-schema.json. Las 33 comprobaciones releídas contra eval.json quedan en PASS. El eval 4 ya no escribe 95 ni 2: origen no_declarado, registro No declarado y sin valor. El puntaje 94 reescala éxito 100, aserciones 100, calidad 90 y eficiencia 70 sobre 80.
- **INFO** (ASSERTION_COMPLIANCE): La tasa es 1.0, igual al umbral 1.00. El fallo del eval 4 de la v10 no se sostiene. El eval 5 sigue cumpliendo el motivo de métricas, ausencia de TC-XXX y datos incompletos de severidad Alta.
- **WARNING** (OUTPUT_QUALITY): El eval 4 deja pass_rate_cumple y flakiness_cumple en false porque el Plan no declara esos umbrales. La comparación no se da por cumplida ni por fallida. listo_para_retro queda en false y campos_faltantes nombra los dos umbrales. El Markdown de la sección 3.1 ya no muestra valor.
- **INFO** (EVIDENCE_COVERAGE): No hay corrida without_skill ni repetición por eval. No se calcula delta ni stability_score.

### Recommendations

- Conservar el eval 4 sin valor en los umbrales no declarados.
- No imputar un delta contra without_skill: esa corrida no existe.

# Validation Summary

| Validation | Status |
|------------|--------|
| Assessment Schema | PASS |
| Required Artifacts | PASS |
| Reviewer Completion | PASS |
| Repair Attempts | 0 |

Missing Artifacts:

- Ninguno de los cuatro revisores. No hay corrida without_skill.

Validation Errors:

- Ninguno en la agregación.

# Resource Consumption

| Component | Input Tokens | Output Tokens | Total Tokens | Time (s) |
|-----------|-------------:|--------------:|-------------:|---------:|
| Intent Reviewer | 0 | 0 | 0 | 0 |
| Instruction Reviewer | 0 | 0 | 0 | 0 |
| QA Reviewer | 0 | 0 | 0 | 0 |
| Eval Results Reviewer | 0 | 0 | 0 | 0 |
| Assessment Aggregator | 0 | 0 | 0 | 0 |
| Framework Total | 0 | 0 | 0 | 0 |

# Final Recommendation

**Decision**

- APPROVED

# Assessment Artifacts

| Artifact | Location |
|----------|----------|
| Intent | framework-assessment/qa-reporte-assessment/intent-review.json |
| Instruction | framework-assessment/qa-reporte-assessment/instruction-review.json |
| QA | framework-assessment/qa-reporte-assessment/qa-review.json |
| Eval | framework-assessment/qa-reporte-assessment/eval-review.json |
| Summary | framework-assessment/qa-reporte-assessment/assessment-summarizer.json |
| Skill Quality Report | framework-assessment/qa-reporte-assessment/skill-quality-report.md |
