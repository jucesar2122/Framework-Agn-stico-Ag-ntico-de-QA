# Framework Agnóstico Agéntico de QA

> **Estado:** En preparación para la evaluación del proyecto final (**11/01/2027**)  
> **Versión congelada anterior:** tag `v1.0-eval-2026-12-21`  
> **Enfoque:** Agnóstico al stack y al dominio (configurado por proyecto vía `.agent/cycle.config.yaml`)

Paquete de agentes y skills para correr un ciclo de QA sobre un proyecto cualquiera. El dominio, la URL y el stack viven en el proyecto que lo usa. Este repositorio no trae casos de un producto concreto.

Está diseñado bajo estándares **ISTQB / IEEE 829 / ISO 29119**, con trazabilidad estricta y criterios de oráculo deterministas.

---

## 1. Principios de Diseño y Guardrails

* **Separación Framework vs. Proyecto:** Este repositorio almacena únicamente *skills*, agentes, reglas y esquemas reutilizables. La configuración específica del stack y los artefactos generados viven en el repositorio del proyecto activo (`docs/qa-cycle/`).
* **Agnosticismo real:** Sin referencias fijas a proyectos de ejemplo ni herramientas ancladas por defecto. El stack se resuelve exclusivamente desde `.agent/cycle.config.yaml` o señales del repositorio.
* **Política estricta de `"No declarado"`:** Ningún dato faltante (umbrales como `pass_rate_min` / `flakiness_max`, reglas de negocio, aprobadores o localizadores) se inventa ni se rellena con valores por defecto.
* **Criterio de oráculo y Anti-False Green:**
  * Cada valor esperado y aserción exige origen trazable a la especificación.
  * **Conflicto de oráculos:** Si dos fuentes válidas se contradicen, el flujo se detiene/pausa sin elegir una por inferencia.
  * **Reglas de *Healer*:** Un *exit code 0* con pruebas silenciadas (`test.skip`, `test.fixme`, `test.fail`) nunca cierra la etapa como verde. Todo parche distingue entre cambio de *localizador/sincronización* y cambio de *regla de negocio*, y se contrasta contra los casos vecinos.
* **Contrato de API y seguridad, a pedido del proyecto:** los bloques `api` y `security` de `.agent/cycle.config.yaml` activan la validación contra OpenAPI/Swagger y los controles básicos de seguridad. Por defecto valen `"No declarado"`. El contrato vive en el proyecto y el framework no incluye ninguno.

---

## 2. Estado de Evaluación del Núcleo (SQAF)

> Estos puntajes corresponden a la versión del tag `v1.0-eval-2026-12-21`. `qa-diseno` y `qa-implementacion` cambiaron después para admitir los bloques `api` y `security`; su puntaje actual queda `No declarado` hasta una nueva evaluación.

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

El cierre del 21/12/2026 cubre ese núcleo en la versión del tag. El resto del ciclo sigue con los hallazgos de `framework-assessment/`.

---

## 3. Estructura Principal

* `plugin.json` — manifiesto del bundle.
* `rules/AGENTS.md` — Reglas globales de orquestación, compuertas (`qa-quality-gate`), conflicto de oráculos y reglas de oro (*Planner, Generator, Healer*). Separación entre framework y proyecto, política `No declarado` y anti-falso verde.
* `agents/` — 4 agentes principales y 7 subagentes. Incluye `qa-automation-engineer.md`. El orquestador no diseña casos ni escribe código de pruebas.
* `skills/` — skills del ciclo: `qa-contexto`, `qa-analisis`, `qa-planificacion`, `qa-refinamiento`, `qa-quality-gate`, `qa-diseno`, `qa-implementacion`, `qa-ejecucion`, `qa-reporte`, `qa-retro`, `qa-mantenimiento`. `qa-contexto` escribe `docs/qa-cycle/context.md` del proyecto. Cada skill tiene `evals/evals.json`.
  * `skills/qa-diseno/` — Plan de pruebas, técnicas ISTQB, matriz RTM, gate humano (`Automatizar (HITL)`) y `assets/diseno-schema.json`.
  * `skills/qa-implementacion/` — Traducción a código automatizado, verificación estática, manifiesto de conciliación y `assets/implementacion-schema.json`.
  * `skills/qa-reporte/` — Consolidación de métricas, clasificación de defectos, dictamen determinista (*Go / No-Go*), custodia en Markdown y `assets/reporte-schema.json`.
* `templates/cycle.config.template.yaml` — plantilla de configuración. Los campos de proyecto quedan en `NOMBRE_DEL_PROYECTO` hasta que se copian a un proyecto. El catálogo de `stack` es `playwright-typescript`, `selenium-java` o `api-rest`; no hay un stack fijado por defecto. Incluye los bloques `api` y `security`, con todos sus campos en `"No declarado"`.
* `Guía General de Orquestación del Ecosistema.md` — guía de orquestación. El orquestador arranca aunque ese archivo no esté en el proyecto.
* `framework-assessment/` — Evidencia vigente de evaluación (`assessment-summarizer.json` y reportes `skill-quality-report.md`).

---

## 4. Validación Rápida de Contratos

Para verificar localmente los esquemas del núcleo (requiere Python 3 y `jsonschema`):

```bash
python -c "import json,jsonschema; [jsonschema.Draft7Validator.check_schema(json.load(open(p,encoding='utf-8'))) for p in ['skills/qa-diseno/assets/diseno-schema.json','skills/qa-implementacion/assets/implementacion-schema.json','skills/qa-reporte/assets/reporte-schema.json']]; print('OK')"
```

---

## 5. Cómo usarlo en un proyecto nuevo

1. Crea `.agent/` en la raíz del proyecto.
2. Copia ahí `agents/`, `skills/`, `rules/AGENTS.md` y, si quieres la guía, `Guía General de Orquestación del Ecosistema.md`.
3. Copia `templates/cycle.config.template.yaml` a `.agent/cycle.config.yaml` y rellena `name`, `target_url` y `stack` (`playwright-typescript`, `selenium-java` o `api-rest`).
   - Si el cliente pide validar la API: `api.validation_required: true`, `contract_path` y `contract_format`. `contract_version` es opcional. El stack `api-rest` exige este bloque activo.
   - Si el cliente pide controles básicos de seguridad: `security.validation_required: true`, `authorized_scope` y `authorized_by`. `auth_scheme` hace falta cuando los casos usan autenticación.
   - Si falta uno de esos datos obligatorios, `qa-quality-gate` emite `BLOCK` o `HOLD` según su tabla de severidad.
4. Los artefactos del ciclo (`plan-pruebas.md`, matriz, casos, `state.md`, reportes) se escriben en `docs/qa-cycle/` del proyecto. Este framework no los guarda.
5. Arranca con el orquestador, por ejemplo: «Ejecuta qa-orchestrator leyendo .agent/cycle.config.yaml sobre esta historia de usuario».

Si falta `cycle.config.yaml` o un campo obligatorio, el orquestador se detiene y espera el dato. No lo inventa.

---

## 6. Evolución Post-Evaluación (Roadmap)

Las siguientes prácticas se mantienen fuera del alcance de la evaluación del 11/01/2027 para no introducir ruido en los esquemas actuales:
* Mutación controlada de un bug de regla de negocio en rama descartable para validar sensibilidad de la suite.
* Extensión de reglas de conflicto de oráculos hacia etapas previas (`qa-analisis`) y auditorías de agentes autónomos.
---

## 7. Auditoría Empírica Multiplataforma (ParaBank — 20/12/2026)

Validación ejecutada en proyectos aislados fuera de este repositorio para demostrar el comportamiento real del framework (`retries: 0`, cero `sleep()`, cero `force: true` y umbrales faltantes mantenidos en `"No declarado"`).

> **Nota:** los resultados sobre ParaBank son evidencia empírica externa del ciclo de auditoría. Ninguna skill, regla, agente o plantilla del framework depende de ese producto.

| Entorno | Navegador / Dispositivo | Resultado | Pass Rate / Dictamen | Duración | Hallazgos principales |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Web (Desktop)** | Chromium | 17 passed, 3 failed, 0 skipped | **85.0% — BLOQUEADO (NO-GO)** | 1.3m | Gates frenaron en `HOLD` y `BLOCK` (`QG-04`) antes de implementar. Oráculo intacto: `TC-013` evidenció defecto real de ParaBank (`$0.00` con `Transfer Complete!`); `TC-009` mostró `#transactionTable` oculta con `No transactions found`; `TC-014` frenó en registro (`Last name is required`). |
| **Mobile Web Android** | Chromium (`Pixel 7`) | 18 passed, 7 failed, 0 skipped, 0 flaky | **72.0% — BLOQUEADO (NO-GO)** | 2.0m | ParaBank sin `<meta name="viewport">` (`clientWidth: 980`). `TC-009` pasó. Defectos reales confirmados: `TC-014` (`Transfer Funds` aceptó `$0.00`), `TC-023` (`Bill Pay` aceptó `$0.00`), `TC-025` (`Bill Pay` aceptó `$-1.00`). `TC-022` midió `viewportSize().height: 839` vs `915`. `TC-007` y `TC-015` frenaron en registro (`First name is required`). |
| **Mobile Web iOS** | WebKit (`375 × 812`, `isMobile: true`, `hasTouch: true`) | 16 passed, 9 failed, 0 skipped, 0 flaky | **64.0% — BLOQUEADO (NO-GO)** | 1.9m (121s) | ParaBank sin `<meta name="viewport">` (`clientWidth: 980`). `TC-009` pasó. Defecto real confirmado: `TC-015` (`Transfer Funds` aceptó `-$1.00` con `Transfer Complete!`). `TC-012`/`TC-013` devolvieron `Error! / An internal error has occurred and has been logged.`. `TC-014` frenó en registro (`First name is required`). `TC-017`, `TC-018` y `TC-023`–`TC-025` fallaron por `strict mode` en selector (`payee.name` / `Bill Payment Complete`). |

* **Gobernanza:** Los *quality gates* detuvieron el flujo en `HOLD`, `BLOCK` y `BLOQUEADO (NO-GO)` cuando faltaban definiciones o la tasa quedó por debajo del piso, sin inventar umbrales ni alterar oráculos.
* **Artefactos locales (fuera de este repo):** `Revision Framework Web`, `Revision Framework Movil` y `Revision Framework ios`.
