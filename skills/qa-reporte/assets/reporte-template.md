# Reporte Ejecutivo de Calidad de Release: [PROYECTO / VERSIÓN]

## 1. Metadatos del Reporte

| Atributo | Detalle |
| :--- | :--- |
| **Proyecto** | [Nombre del Proyecto] |
| **Versión / Build Evaluada** | [Ej: v1.2.0 / Build #124] |
| **Fecha de Emisión** | [AAAA-MM-DD] |
| **Responsable de QA** | Senior QA Quality Intelligence Lead |
| **Corrida Técnica de Referencia** | [ID de corrida EXEC-YYYYMMDD] |
| **Ambiente Evaluado** | [Staging / QA / Pre-producción] |

---

## 2. Resumen Ejecutivo y Dictamen de Release

### 2.1. Dictamen Oficial de Calidad

> **VEREDICTO DE RELEASE:** `[APROBADO PARA RELEASE (GO) / BLOQUEADO (NO-GO) / APROBADO CON OBSERVACIONES]`  
> **Regla de Precedencia Aplicada:** [1 / 2 / 3]  
> **Justificación:** [Explicación basada en el cumplimiento estricto de criterios de salida].

### 2.2. Síntesis para Stakeholders
[Párrafo resumiendo la madurez de la versión, cobertura lograda y riesgos residuales asumidos].

---

## 3. Cuadro de Mando de Calidad (Quality Scorecard)

| Métrica Evaluada | Meta Planificada | Resultado Obtenido | Estado |
| :--- | :---: | :---: | :---: |
| **Ejecución de Pruebas de Severidad Alta** | 100% | [valor] = `(pruebas_alta_ejecutadas / pruebas_alta_pedidas) × 100` sin redondear; 0 si pedidas es 0 | [Cumple / No Cumple] |
| **Tasa Global de Aprobación (`pass_rate`)** | >= `pass_rate_min` | [valor] = `(passed / total_ejecutadas) × 100` sin redondear; 0 si el total es 0 | [Cumple / No Cumple] |
| **Defectos Críticos / Bloqueantes Abiertos** | 0 | [0] | [Cumple / No Cumple] |
| **Defectos de Severidad Alta Abiertos** | 0 | [0] | [Cumple / No Cumple] |
| **Tasa de Flakiness (`flakiness_rate`)** | < `flakiness_max` | [valor] = `(flaky / total_ejecutadas) × 100` sin redondear; 0 si el total es 0 | [Cumple / No Cumple] |

Cumple en `pass_rate` cuando el valor es >= `pass_rate_min`. Cumple en flakiness cuando el valor es < `flakiness_max`. En defectos, Cumple cuando la respuesta a «¿Existen abiertos?» es No: `defectos_criticos_cumple` y `defectos_altos_cumple` son `true` solo en ese caso. Sí (existen) = `false`. Estas celdas no eligen el dictamen.

### 3.1. Registro de umbrales

| Umbral | Valor efectivo | Origen | Registro |
| :--- | :---: | :---: | :--- |
| `pass_rate_min` | [valor del Plan] | `plan` / `no_declarado` | [Declarado en el Plan: <valor> / No declarado] |
| `flakiness_max` | [valor del Plan] | `plan` / `no_declarado` | [Declarado en el Plan: <valor> / No declarado] |

### 3.2. Conciliación de casos

N = M + X. M es la cantidad de reflejados y no incluye huérfanos. Pedidos salen de las entradas. Reflejados son los pedidos que también están escritos en esta sección. Huérfanos son los escritos aquí que no estaban pedidos. Si la entrada no trae `TC-XXX`, las cuatro listas quedan vacías, N es 0 y la etapa no cierra.

| N pedidos | M reflejados | X faltantes | Huérfanos |
| :---: | :---: | :---: | :---: |
| [N] | [M] | [X] | [H] |

- Pedidos: [`TC-XXX`]
- Reflejados: [`TC-XXX`]
- Faltantes: [`TC-XXX` o ninguno]
- Huérfanos: [`TC-XXX` o ninguno]

---

## 4. Clasificación y Estado de Defectos

| ID Defecto | Severidad | Descripción del Fallo | Módulo Afectado | Causa Probable | Workaround Temporal | Estado |
| :---: | :---: | :--- | :--- | :--- | :--- | :---: |
| `DEF-01` | `Crítica` / `Alta` / `Media` / `Baja` | [Descripción resumida] | [Módulo] | `Error funcional de backend` / `Defecto de UI` / `Flakiness/Sincronización` / `Ambiente` / `No declarado` | [Sí / No / No aplica] | `Abierto` / `Cerrado` |

---

## 5. Recomendaciones y Próximos Pasos

1. [Recomendación técnica u operativa inmediata].
2. [Pase a la Etapa 7: Retrospectiva y Lecciones Aprendidas].
