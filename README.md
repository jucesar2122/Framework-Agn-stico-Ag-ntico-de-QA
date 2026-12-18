# Framework Agnóstico Agéntico de QA

> **Estado:** Congelado y validado para evaluación (**21/12/2026**)  
> **Enfoque:** Agnóstico al stack y al dominio (configurado por proyecto vía `.agent/cycle.config.yaml`)

Este repositorio contiene un framework de orquestación y *skills* para ciclos de aseguramiento de calidad (QA) basados en agentes, diseñado bajo estándares **ISTQB / IEEE 829 / ISO 29119**, trazabilidad estricta y criterios de oráculo deterministas.

---

## 1. Principios de Diseño y Guardrails

* **Separación Framework vs. Proyecto:** Este repositorio almacena únicamente *skills*, agentes, reglas y esquemas reutilizables. La configuración específica del stack y los artefactos generados viven en el repositorio del proyecto activo (`docs/qa-cycle/`).
* **Agnosticismo real:** Sin referencias fijas a proyectos de ejemplo ni herramientas ancladas por defecto. El stack se resuelve exclusivamente desde `.agent/cycle.config.yaml` o señales del repositorio.
* **Política estricta de `"No declarado"`:** Ningún dato faltante (umbrales como `pass_rate_min` / `flakiness_max`, reglas de negocio, aprobadores o localizadores) se inventa ni se rellena con valores por defecto.
* **Criterio de oráculo y Anti-False Green:**
  * Cada valor esperado y aserción exige origen trazable a la especificación.
  * **Conflicto de oráculos:** Si dos fuentes válidas se contradicen, el flujo se detiene/pausa sin elegir una por inferencia.
  * **Reglas de *Healer*:** Un *exit code 0* con pruebas silenciadas (`test.skip`, `test.fixme`, `test.fail`) nunca cierra la etapa como verde. Todo parche distingue entre cambio de *localizador/sincronización* y cambio de *regla de negocio*, y se contrasta contra los casos vecinos.

---

## 2. Estado de Evaluación del Núcleo (SQAF)

Todos los riesgos **`HIGH`** fueron eliminados. Las tres *skills* del núcleo validan contra sus esquemas JSON (Draft-07) y sus resúmenes `assessment-summarizer.json` están en `OK`.

| Skill | Diseño | Ejecución | Overall | Riesgo | Dictamen |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`qa-diseno`** | 88 | 94 | 91 | `MEDIUM` | `APPROVED` |
| **`qa-implementacion`** | 77 | 87 | 82 | `MEDIUM` | `APPROVED WITH IMPROVEMENTS` |
| **`qa-reporte`** | 79 | 94 | 86 | `MEDIUM` | `APPROVED` |

### Detalle de dimensiones

| Skill | Intent | Instruction | QA | Eval |
| :--- | :---: | :---: | :---: | :---: |
| `qa-diseno` | 80 `MEDIUM` | 84 `MEDIUM` | 100 `LOW` | 94 `LOW` |
| `qa-implementacion` | 70 `MEDIUM` | 80 `MEDIUM` | 82 `MEDIUM` | 87 `MEDIUM` |
| `qa-reporte` | 76 `MEDIUM` | 80 `MEDIUM` | 82 `MEDIUM` | 94 `LOW` |

*Nota sobre `eval 4` de `qa-reporte`:* Regenerado bajo el contrato vigente (8/8 PASS, 0 errores de esquema), con `pass_rate_min` y `flakiness_max` en `origen: "no_declarado"` y sin valores por defecto inventados (`95` / `2`).  
*Nota sobre `qa-implementacion`:* Se limpiaron las menciones fijas a herramientas de ejemplo en `SKILL.md`, se normalizó `intent` a `PARTIAL` / `MEDIUM` y se añadieron notas operativas de causa y revisión de vecinos sin alterar la ecuación de conciliación (`N = M + X`) ni la regla binaria de `listo_para_ejecucion`.

---

## 3. Estructura Principal

* `rules/AGENTS.md` — Reglas globales de orquestación, compuertas (`qa-quality-gate`), conflicto de oráculos y reglas de oro (*Planner, Generator, Healer*).
* `skills/qa-diseno/` — Plan de pruebas, técnicas ISTQB, matriz RTM, gate humano (`Automatizar (HITL)`) y `assets/diseno-schema.json`.
* `skills/qa-implementacion/` — Traducción a código automatizado, verificación estática, manifiesto de conciliación y `assets/implementacion-schema.json`.
* `skills/qa-reporte/` — Consolidación de métricas, clasificación de defectos, dictamen determinista (*Go / No-Go*), custodia en Markdown y `assets/reporte-schema.json`.
* `agents/` — Definición de agentes del ciclo (incluyendo `qa-automation-engineer.md`).
* `framework-assessment/` — Evidencia vigente de evaluación (`assessment-summarizer.json` y reportes `skill-quality-report.md`).

---

## 4. Validación Rápida de Contratos

Para verificar localmente los esquemas del núcleo (requiere Python 3 y `jsonschema`):

```bash
python -c "import json,jsonschema; [jsonschema.Draft7Validator.check_schema(json.load(open(p,encoding='utf-8'))) for p in ['skills/qa-diseno/assets/diseno-schema.json','skills/qa-implementacion/assets/implementacion-schema.json','skills/qa-reporte/assets/reporte-schema.json']]; print('OK')"
```

---

## 5. Evolución Post-Evaluación (Roadmap)

Las siguientes prácticas se mantienen fuera del alcance congelado del 21/12 para no introducir ruido en los esquemas actuales:
* Mutación controlada de un bug de regla de negocio en rama descartable para validar sensibilidad de la suite.
* Extensión de reglas de conflicto de oráculos hacia etapas previas (`qa-analisis`) y auditorías de agentes autónomos.
