# Skill Quality Assessment Report

## Assessment Summary

| Property | Value |
|----------|-------|
| Skill | qa-reporte |
| Framework | Skill Quality Assurance Framework |
| Assessment Date | 2026-12-19T01:14:24Z |
| Trace | trz-20261219-agnostico-v12 |
| Workflow Health | PASS |
| Overall Recommendation | APPROVED |

# Overall Scores

| Dimension | Score |
|-----------|------:|
| Design Quality | 79 |
| Execution Quality | 96 |
| Overall Quality | 88 |
| Risk Level | MEDIUM |

Las notas salen de `scripts/calculator.py`. El riesgo general es el mas alto de los cuatro revisores.

# Reviewer Summary

| Reviewer | Status | Score | Risk |
|----------|--------|------:|------|
| Intent Reviewer | PARTIAL | 76 | MEDIUM |
| Instruction Reviewer | PARTIAL | 80 | MEDIUM |
| QA Reviewer | PARTIAL | 82 | MEDIUM |
| Eval Results Reviewer | PASS | 96 | LOW |

# Executive Findings

La corrida v12 archivo el cierre anterior en `20261219T011214Z` y reejecuto los evals vigentes. Aserciones en PASS: 49 de 49. No hubo corrida without_skill.

# Reviewer Findings

## Intent Review

- **INFO** (RELEASE_RULES): El dictamen sale de una sola regla, en orden. El piso 90 de la Regla 1 no usa pass_rate_min. Un umbral No declarado no se rellena con 95 ni con 2.

## Instruction Review

- **WARNING** (SEVERITY_OVERLAP): Perdida de datos en un flujo secundario puede leerse a la vez como Bloqueante / Critico y como Mayor / Alto. La causa si tiene un primer criterio; la severidad no.
- **INFO** (ORACLE_CONFLICT): El conflicto de oraculos se escribe en descripcion, con las dos fuentes, sin cambiar severidad ni causa. Si no hay defecto clasificable, la frase va a no_listo_motivo.

## QA Review

- **INFO** (OUTPUT_CONTRACT): causa sigue el enum cerrado. La linea de custodia vive en el Markdown de la seccion 2.2 y el esquema rechaza un campo nuevo.

## Eval Results Review

- **INFO** (ASSERTION_COMPLIANCE): Los 7 evals y las 49 aserciones quedaron en PASS. Cada JSON emitido valido contra su esquema. El eval que debe detenerse no emite el resumen.
- **INFO** (UNMEASURED_DIMENSIONS): No hay corrida without_skill ni medidor de tokens. Estabilidad y valor quedan fuera del denominador. La eficiencia queda en 70 porque no hay delta contra una corrida base: no es un conteo de tokens.
