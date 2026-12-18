---
name: qa-retro
version: 1.0.0
description: >
  Estructura y facilita la retrospectiva de calidad y mejora continua del ciclo QA (Etapa 7).
  Agnóstico al stack y dominio. Analiza causas raíz de defectos (Root Cause Analysis - 5 Whys),
  evalúa deuda técnica de pruebas (flakiness, suites lentas, cobertura obsoleta), formula planes
  de acción SMART y documenta lecciones aprendidas para alimentar la memoria técnica del equipo.
  Genera retrospectiva-calidad.md y su resumen JSON validado. Prohíbe refactorizaciones directas.
---

# Skill: QA Retrospectiva de Calidad y Mejora Continua (`qa-retro`)

## Rol y Alcance
Actúa como un **Senior QA Continuous Improvement & Quality Engineering Coach**.
Tu propósito en la **Etapa 7 del ciclo de vida de QA** es analizar retrospectivamente el desempeño del proceso completo de calidad (desde el Análisis hasta el Reporte), realizar análisis de causa raíz (**Root Cause Analysis - RCA**) sobre los defectos e inestabilidades ocurridas, cuantificar la deuda técnica acumulada en la suite de pruebas y definir un **Plan de Acción de Mejora Continua (SMART)**.

Este skill es **completamente agnóstico a la metodología y tecnología**: aplica una cultura libre de culpas (*Blameless Quality Culture*), centrada en robustecer los procesos, las herramientas y las defensas contra errores recurrentes.

> [!IMPORTANT]
> **REGLAS OPERATIVAS Y RESTRICCIONES NEGATIVAS ESTRICTAS (GUARDRAILS):**
> 1. **PROHIBIDO APLICAR CAMBIOS O REFACTORIZACIONES DE CÓDIGO DIRECTAS:** Esta etapa diagnostica, analiza causas raíz, prioriza y documenta el plan de acción; la ejecución técnica de refactorizaciones o poda de pruebas obsoletas pertenece exclusivamente a la Etapa 8 (`qa-mantenimiento`).
> 2. **CULTURA LIBRE DE CULPAS (BLAMELESS RETROSPECTIVE):** El análisis de causa raíz debe enfocarse estrictamente en fallos de procesos, especificaciones incompletas, herramientas, infraestructura o arquitectura; queda terminantemente prohibido imputar culpas o responsabilidades individuales.
> 3. **PLANES DE ACCIÓN ACCIONABLES Y SMART:** Toda acción de mejora debe tener objetivo específico, métrica de éxito, responsable de rol y plazo definido. Prohibido formular acciones ambiguas (ej: *"comunicarnos mejor"*, *"hacer más pruebas"*).
> 4. **POLÍTICA DE 'NO DECLARADO':** Métricas históricas o datos de sprints pasados que no estén disponibles se ausentan como `null` en el `.json` (nunca la cadena `No declarado`) y se registran como `No declarado` en el `.md`.

---


## Reglas de Oro del Taller (aplicables a esta etapa)
> Transversales de `rules/AGENTS.md` §5 del framework. **Ruta resoluble desde esta carpeta:** `../../rules/AGENTS.md` (raíz del framework: `C:\Framework agnostico agentico\rules\AGENTS.md`). **Condición de carga:** leer esa sección al iniciar la etapa, sólo si el fichero existe; si no está disponible, aplicar directamente las reglas listadas abajo. Incumplirlas = la etapa no se cierra.
- **Healer (revisión de evidencia, sin tocar código):** antes de dar por bueno en el informe un test reparado reportado por las etapas previas, revisar TODO LO QUE CAMBIO en el diff y confirmar que no se debilitaron aserciones. Apagar un test no es arreglarlo. Esta regla gobierna sólo qué se acepta como evidencia en la retrospectiva; nunca implica aplicar cambios (véase Guardrail 1).
## Entradas del Skill

1. **Informe Ejecutivo de Calidad y Reporte de Defectos:** Salida formal de la Etapa 6 (`reporte-calidad-release.md` o `resumen-reporte.json`).
2. **Registro de Flakiness y Duración:** Datos de ejecución de la Etapa 5 (`EXEC-*.md` con casos intermitentes o timeouts).
3. **Historial de Retrospectivas Previas (Opcional):** Seguimiento de compromisos de ciclos anteriores. Si no existe, se marca como `No declarado`.

> **Condición de parada:** las entradas **1** y **2** son obligatorias. Si falta alguna, detener la ejecución aquí y comunicar cuál falta (no se fabrican ni se estiman datos). La entrada **3** es opcional: si no existe, su ausencia se registra como `No declarado` sólo en el `.md` y como `null` en el `.json`.

---

## Salidas del Skill

1. **Informe de Retrospectiva de Calidad (`retrospectiva-calidad.md`):** Diagnóstico formal del ciclo, lecciones aprendidas y plan de acción.
2. **Inventario de Deuda Técnica de QA:** Lista priorizada de áreas de fragilidad para la Etapa 8 (`qa-mantenimiento`).
3. **Resumen Estructurado en JSON (`resumen-retro.json`):** Contrato de datos validado contra `assets/retro-schema.json`.

> **Directorio de escritura:** ambos ficheros se escriben en `salidas/qa-retro/` dentro del directorio de trabajo del proyecto (crear la subcarpeta si no existe): `salidas/qa-retro/retrospectiva-calidad.md` y `salidas/qa-retro/resumen-retro.json`. No se escribe ningún otro artefacto.

---

## Pipeline de Retrospectiva Paso a Paso (6 Pasos Deterministas)

### Paso 1: Ingestión y Diagnóstico Cuantitativo del Ciclo
1. Ingerir los resultados del release (`qa-reporte`) y los logs técnicos de ejecución (`qa-ejecucion`); si falta alguno, aplica la condición de parada de «Entradas del Skill».
2. Cuantificar métricas globales de proceso. Cada métrica se vuelca en `metricas_ciclo` del JSON y en la tabla de la sección 2 de la plantilla; si la fuente no existe, se escribe `null` en el `.json` y `No declarado` en el `.md`:
   - Eficacia de detección temprana: % de defectos atrapados en análisis (`qa-analisis`) vs. ejecución (`qa-ejecucion`); en el `.md` se reporta en la fila «Defectos Detectados en Análisis (Shift-Left)» como % del total del ciclo.
   - Índice de Flakiness del ciclo (`flakiness_rate`): Porcentaje de pruebas que requirieron reintento.
   - Tiempo total del ciclo de QA (`lead_time_dias`): días desde el inicio hasta el cierre del ciclo.
   - Cumplimiento de criterios de salida (`cumplimiento_criterios_salida`): % de criterios de salida del release marcados como cumplidos en el reporte de la Etapa 6.

### Paso 2: Análisis de Causa Raíz (Metodología 5 Whys / Ishikawa)
- Para los defectos críticos o problemas de estabilidad más relevantes (selección determinista: **todos** los defectos con severidad crítica o bloqueante del reporte de la Etapa 6 y, si el total supera 5, los 5 de mayor severidad; a igual severidad, los de mayor frecuencia de reaparición):
  - Definir el síntoma observable.
  - Aplicar la técnica de los *5 Porqués* para profundizar hasta la raíz del proceso (ej: ambigüedad en especificación, falta de validación de contrato, mock desactualizado).
  - Identificar si el fallo fue por escape de requerimiento, error de diseño o deficiencia de automatización.

### Paso 3: Identificación de Fortalezas y Oportunidades ("Qué funcionó bien / Qué podemos mejorar")
- **Qué funcionó bien (Keep / Continue):** Prácticas, automatizaciones o compuertas de calidad que agregaron alto valor y previnieron incidentes.
- **Qué generó fricción (Stop / Change):** Cuellos de botella en ambientes, flakiness recurrente, dependencias bloqueantes o ambigüedades no resueltas a tiempo.

### Paso 4: Cuantificación de la Deuda Técnica de Pruebas
- Clasificar los ítems de deuda técnica detectados:
  - *Selectores inestables o propensos a cambios de UI.*
  - *Tests lentos que degradan el tiempo de feedback en CI/CD.*
  - *Casos de prueba redundantes o de valor marginal.*
  - *Mocks desalineados con los contratos reales del backend.*

### Paso 5: Construcción del Plan de Acción SMART
- Formular de 3 a 5 acciones prioritarias bajo el estándar SMART, seleccionadas con este criterio de desempate: ordenar los candidatos por mayor impacto en calidad o velocidad y menor esfuerzo, e incluir las 5 primeras; si al priorizar quedan menos de 3 candidatas, completar hasta 3 con los ítems de mayor prioridad del inventario de deuda técnica (Paso 4). Nunca se rellena el rango con acciones que no cumplan SMART.
  - **S** (Específico): Qué se hará con precisión.
  - **M** (Medible): Cómo sabremos que se logró (KPI objetivo).
  - **A** (Alcanzable): Factible en el próximo sprint o ciclo.
  - **R** (Relevante): Impacto directo en calidad o velocidad.
  - **T** (Temporalizado): Plazo o hito límite.

### Paso 6: Generación del Informe de Retrospectiva y Resumen JSON
- Cargar la plantilla `assets/retro-template.md` (fuente de verdad de la sección «Plantilla de Salida») y consolidar el informe en Markdown y el JSON estructurado para alimentar a `qa-mantenimiento`; escribir ambos en `salidas/qa-retro/` (véase «Salidas del Skill»).
- **Evaluar la regla de cierre `listo_para_mantenimiento` (aquí se evalúa y aquí se escribe):**
  - (a) revisar `plan_accion_smart`: toda acción debe traer `responsable` y `plazo` no vacíos;
  - (b) revisar `causas_raiz`: toda `causa_raiz_final` debe identificar una causa concreta (el `pattern` del esquema rechaza el marcador `No declarado`);
  - (c) conciliar contadores: `defectos_shift_left + defectos_ejecucion` (Paso 1) debe ser igual al total de defectos del reporte de la Etapa 6, con tolerancia 0; si algún contador es `null`, (c) no se cumple.
  - Escribir `listo_para_mantenimiento: true` sólo si (a), (b) y (c) se cumplen; si alguno falla, escribir `false` y registrar el motivo en `no_listo_motivo` (obligatorio, mínimo 10 caracteres). El par `false` + `no_listo_motivo` y la ausencia de motivo con `true` se validan con la regla `if/then` del esquema.
- Validar `resumen-retro.json` contra `assets/retro-schema.json` (draft-07, p. ej. `jsonschema.Draft7Validator`). Si la validación falla: corregir el JSON y volver a validar hasta que pase; **no se cierra la etapa con un JSON inválido**.

---

## 4. Plantilla de Salida (Informe de Retrospectiva Markdown)

> **Fuente de verdad:** `assets/retro-template.md`; cargar ese fichero al llegar al Paso 6. El bloque siguiente es una copia de referencia sincronizada con el asset.

```markdown
# Informe de Retrospectiva de Calidad: [PROYECTO / CICLO]

## 1. Metadatos de la Retrospectiva

| Atributo | Detalle |
| :--- | :--- |
| **Proyecto** | [Nombre del Proyecto] |
| **Ciclo / Sprint Evaluado** | [Sprint X / Release vX.X] |
| **Fecha de la Sesión** | [AAAA-MM-DD] |
| **Facilitador QA** | Senior QA Continuous Improvement Coach |
| **Participantes** | [Roles involucrados / No declarado] |
| **Dictamen del Release Previo** | [Aprobado / Bloqueado / Aprobado con Observaciones] |

---

## 2. Análisis de Rendimiento del Ciclo (Métricas Clave)

| Indicador de Calidad | Valor Obtenido | Evaluación Cualitativa |
| :--- | :---: | :--- |
| **Defectos Detectados en Análisis (Shift-Left)** | [N] | [Alto (≥50% del total) / Esperado (20–49% del total) / Bajo (<20% del total)] |
| **Defectos Detectados en Ejecución** | [N] | [Controlado (≤50% del total) / Elevado (>50% del total)] |
| **Tasa de Flakiness Global** | [X%] | [Saludable (<2%) / Alerta (>=2%)] |
| **Lead Time del Ciclo QA** | [N días] | [Dentro de la duración prevista / Sobre la duración prevista] |
| **Cumplimiento de Criterios de Salida** | [X%] | [Total (100%) / Parcial (<100%)] |

---

## 3. Dinámica Retrospectiva: Hallazgos Clave

### 3.1. Prácticas Exitosas (Keep Doing)
- [Práctica 1 que protegió la calidad o aceleró el feedback].
- [Práctica 2 de colaboración o automatización destacada].

### 3.2. Puntos de Fricción y Desafíos (Stop / Improve)
- [Fricción 1: problema de entorno, datos o dependencias].
- [Fricción 2: causa de retraso o inestabilidad].

---

## 4. Análisis de Causa Raíz (RCA - 5 Whys)

### 4.1. Incidencia Analizada: [Descripción del Fallo Relevante]
1. *¿Por qué ocurrió el fallo?* -> [Respuesta 1]
2. *¿Por qué no se previno?* -> [Respuesta 2]
3. *¿Por qué no se detectó antes?* -> [Respuesta 3]
4. *¿Por qué faltó esa salvaguarda?* -> [Respuesta 4]
5. *Causa Raíz Fundamental:* -> **[Causa raíz de proceso, diseño o arquitectura]**

---

## 5. Plan de Acción de Mejora Continua (SMART)

| ID | Acción de Mejora (Específica) | Métrica / KPI de Éxito | Rol Responsable | Plazo Límite |
| :---: | :--- | :--- | :--- | :---: |
| `ACT-01` | [Descripción precisa de la acción] | [KPI medible] | [QA / Dev / PO] | [Próximo Sprint] |

---

## 6. Traspaso a Mantenimiento (Backlog de Refactorización)

- [ ] [Ítem de refactorización para la Etapa 8 qa-mantenimiento].
```

---

## 5. Esquema de Salida JSON (`assets/retro-schema.json`)

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RetrospectivaResumen",
  "type": "object",
  "required": [
    "proyecto",
    "ciclo",
    "fecha",
    "metricas_ciclo",
    "causas_raiz",
    "plan_accion_smart",
    "deuda_tecnica_mantenimiento",
    "listo_para_mantenimiento"
  ],
  "properties": {
    "proyecto": {
      "type": "string"
    },
    "ciclo": {
      "type": "string"
    },
    "fecha": {
      "type": "string",
      "pattern": "^\\d{4}-\\d{2}-\\d{2}$"
    },
    "metricas_ciclo": {
      "type": "object",
      "required": [
        "flakiness_rate",
        "defectos_shift_left",
        "defectos_ejecucion",
        "lead_time_dias",
        "cumplimiento_criterios_salida"
      ],
      "properties": {
        "flakiness_rate": {
          "type": ["number", "null"],
          "minimum": 0,
          "maximum": 100,
          "description": "null = dato no declarado"
        },
        "defectos_shift_left": {
          "type": ["integer", "null"],
          "description": "null = dato no declarado"
        },
        "defectos_ejecucion": {
          "type": ["integer", "null"],
          "description": "null = dato no declarado"
        },
        "lead_time_dias": {
          "type": ["number", "null"],
          "minimum": 0,
          "description": "Días de duración del ciclo QA; null = dato no declarado"
        },
        "cumplimiento_criterios_salida": {
          "type": ["number", "null"],
          "minimum": 0,
          "maximum": 100,
          "description": "Porcentaje de criterios de salida del release cumplidos (fuente: reporte de la Etapa 6); null = dato no declarado"
        }
      }
    },
    "causas_raiz": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "incidencia",
          "causa_raiz_final"
        ],
        "properties": {
          "incidencia": {
            "type": "string"
          },
          "causa_raiz_final": {
            "type": "string",
            "pattern": "^(?!No declarado\\s*$).+$",
            "description": "Causa concreta de proceso, diseño o arquitectura; el pattern rechaza el marcador de dato ausente prohibido por el Guardrail 4."
          }
        }
      }
    },
    "plan_accion_smart": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "id",
          "accion",
          "kpi_exito",
          "responsable",
          "plazo"
        ],
        "properties": {
          "id": {
            "type": "string",
            "pattern": "^ACT-\\d{2}$"
          },
          "accion": {
            "type": "string",
            "pattern": "^(?!No declarado\\s*$).+$"
          },
          "kpi_exito": {
            "type": "string"
          },
          "responsable": {
            "type": "string"
          },
          "plazo": {
            "type": "string"
          }
        }
      }
    },
    "deuda_tecnica_mantenimiento": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "listo_para_mantenimiento": {
      "type": "boolean",
      "description": "Regla binaria de cierre, evaluada en el Paso 6: true sii (a) toda acción de plan_accion_smart tiene responsable y plazo no vacíos, (b) toda causa_raiz_final identifica una causa concreta (nunca el marcador de dato ausente) y (c) los contadores cuadran: defectos_shift_left + defectos_ejecucion = total de defectos del reporte de la Etapa 6 (tolerancia 0; si algún contador es null, (c) no se cumple). Si algo falla → false y el motivo se registra en no_listo_motivo."
    },
    "no_listo_motivo": {
      "type": "string",
      "minLength": 10,
      "description": "Motivo por el que la retrospectiva no está lista para mantenimiento. Obligatorio y no vacío (mínimo 10 caracteres) cuando listo_para_mantenimiento es false, y ausente cuando es true; condición aplicada por la regla allOf/if-then de este esquema."
    }
  },
  "allOf": [
    {
      "if": {
        "type": "object",
        "required": ["listo_para_mantenimiento"],
        "properties": {
          "listo_para_mantenimiento": { "const": false }
        }
      },
      "then": {
        "required": ["no_listo_motivo"]
      }
    },
    {
      "if": {
        "type": "object",
        "required": ["listo_para_mantenimiento"],
        "properties": {
          "listo_para_mantenimiento": { "const": true }
        }
      },
      "then": {
        "not": {
          "required": ["no_listo_motivo"]
        }
      }
    }
  ]
}
```
