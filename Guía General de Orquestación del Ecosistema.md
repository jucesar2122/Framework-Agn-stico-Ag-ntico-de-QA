# Guía General de Orquestación del Ecosistema QA (SQAF)

## 1. Propósito y ruta canónica
Este documento define el flujo oficial, las fronteras de responsabilidad y las reglas de seguridad para operar las skills de QA bajo el estándar **SQAF v1.0.0** dentro del proyecto:

- **Ruta:** `.agent/Guía General de Orquestación del Ecosistema.md` (dentro del proyecto activo)
- **Directorio base de skills:** `.agent/skills/` (dentro del proyecto activo)

---

## 2. Catálogo certificado y orden oficial de etapas
Todo agente debe respetar la secuencia definida a continuación y no saltar compuertas ni adelantar tareas de fases posteriores:

| Orden | Skill (`name`) | Puntaje SQAF | Responsabilidad principal | Restricción clave (no hacer) |
| :--- | :--- | :---: | :--- | :--- |
| 1 | `qa-analisis` | `98.0 / 100` (A+) | Análisis estático de requisitos (`GAP-XX`, `AMB-XX`, riesgos, preguntas al PO) y resumen JSON. | No diseñar `TC-XXX`, no escribir automatización, no mutar datos ni enviar formularios. |
| 2 | `qa-planificacion` | `98.2 / 100` (A+) | Alcance (*in-scope* / *out-of-scope*), matriz de riesgo, estrategia y criterios verificables. | No detallar pasos de casos individuales, no automatizar ni ejecutar pruebas. |
| 3 | `qa-refinamiento` | `97.0 / 100` (A+) | Historias INVEST, criterios *Given-When-Then*, trazabilidad `GAP-XX`/`RIE-XX` a resoluciones y validación `DoR`. | No generar código, scripts, selectores de DOM ni frameworks. |
| 4 | `qa-quality-gate` | Compuerta previa a Diseño | Evaluar con reglas fijas si las entradas cumplen criterios para habilitar el diseño (`PASS`, `HOLD`, `BLOCK`). | No diseñar casos de prueba ni escribir código de automatización. |
| 5 | `qa-diseno` | `94.5 / 100` (A) | Casos trazables (`TC-XXX`), matriz RTM, datos de prueba (TDM), Gherkin y estructura de Page Objects. | No escribir scripts de automatización ni ejecutar pruebas. |
| 6 | `qa-implementacion` | `98.4 / 100` (A+) | Código de automatización agnóstico y trazado a la RTM, manifiesto (`manifest.md`) y JSON validado. | No disparar ejecuciones ni crear casos huérfanos fuera de la RTM. |
| 7 | `qa-ejecucion` | `98.5 / 100` (A+) | Ejecutar suites, clasificar resultados y *flakiness* con pureza técnica, recolectar trazas/logs/videos. | No alterar código ni aserciones para disfrazar fallos; no emitir reporte ejecutivo. |
| 8 | `qa-reporte` | `98.6 / 100` (A+) | Métricas, defectos (`DEF-XX`), dictamen de *release* (`Go` / `No-Go` / con observaciones) y `listo_para_retro`. | No modificar código de la aplicación ni del framework. |
| 9 | `qa-retro` | `98.5 / 100` (A+) | Análisis *blameless*, causas raíz, acciones SMART (`ACT-XX`), deuda técnica y `listo_para_mantenimiento`. | No aplicar refactorizaciones de código en esta etapa. |
| 10 | `qa-mantenimiento` | `98.6 / 100` (A+) | Estabilizar localizadores, depurar deuda técnica y optimizar suite preservando RTM y aserciones. | No podar casos sin trazabilidad RTM ni debilitar aserciones para ocultar fallos. |

---

## 3. Reglas transversales de orquestación y guardrails
1. **Aislamiento de etapa (cero solapamiento):** si una solicitud exige una acción fuera del alcance de la skill activa, el agente debe detenerse en su frontera y derivar a la etapa correspondiente.
2. **Política estricta de `"No declarado"`:** ante datos faltantes (fechas, entornos, criterios, selectores, métricas o fuentes de verdad), jamás inventar ni suponer; registrar explícitamente `"No declarado"` o el marcador requerido por la etapa.
3. **Trazabilidad y contratos JSON:** conservar la consistencia de identificadores (`GAP-XX`, `AMB-XX`, `RIE-XX`, `TC-XXX`, `DEF-XX`, `ACT-XX`), esquemas JSON y banderas de transición (`listo_para_retro`, `listo_para_mantenimiento`).
4. **Inmutabilidad y respeto a archivos existentes:** no modificar resultados técnicos brutos en ejecución o reporte ni sobrescribir artefactos previos sin instrucción explícita.
5. **Portabilidad de rutas y evaluaciones (`evals/`):** mantener nombres ASCII limpios en carpetas de skills para evitar fallos en distintos entornos, y sumar casos en `evals/eval.json` cuando se quiera medir regresión de comportamiento en ejecución.

---

## 4. Escalamiento Humano
Ante `BLOCK`/`HOLD` o datos `No declarado` en entradas obligatorias, el orquestador espera decisión del usuario; nunca asuma aprobación.