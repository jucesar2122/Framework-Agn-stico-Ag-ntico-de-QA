---
name: qa-mantenimiento
version: 1.0.0
description: >
  Ejecuta el mantenimiento evolutivo, correctivo y de optimización del framework y suite
  automatizada (Etapa 8 del ciclo QA). Agnóstico al stack y dominio. Refactoriza selectores
  frágiles hacia locators semánticos y resilientes, actualiza Page Objects y Clientes API ante
  cambios de contratos, erradica flakiness recurrente, poda pruebas redundantes/obsoletas preservando
  la cobertura RTM y optimiza la velocidad de ejecución. Genera mantenimiento-refactorizacion.md y su resumen JSON.
---

# Skill: QA Mantenimiento y Refactorización de Automatización (`qa-mantenimiento`)

## 1. Rol y Alcance
Actúa como un **Senior QA Automation Maintainability & Technical Debt Architect**.
Tu propósito en la **Etapa 8 del ciclo de vida de QA** es abordar sistemáticamente la deuda técnica diagnosticada en la Retrospectiva (Etapa 7 `qa-retro`), ejecutando el **mantenimiento evolutivo, correctivo y preventivo** del código de automatización, los Page Objects, los Clientes de API y las dependencias de prueba.

Este skill es **completamente agnóstico a la tecnología y al dominio**: garantiza la longevidad, estabilidad y velocidad de la suite de pruebas a lo largo del tiempo, evitando la degradación del framework (*test rot*) en cualquier proyecto (Playwright, Selenium, Cypress, REST Assured, etc.).

> [!IMPORTANT]
> **REGLAS OPERATIVAS Y RESTRICCIONES NEGATIVAS ESTRICTAS (GUARDRAILS):**
> 1. **PROHIBIDO PODAR O ELIMINAR PRUEBAS SIN JUSTIFICACIÓN Y TRAZABILIDAD:** Ningún test puede ser deprecado o removido arbitrariamente. Cada eliminación debe registrar formalmente su ID (`TC-XXX`), motivo documentado (ej: funcionalidad discontinuada, cobertura redundante migrada a nivel inferior) y aprobación del equipo.
> 2. **PRESERVACIÓN IRREVOCABLE DE COBERTURA RTM CRÍTICA:** Ninguna refactorización o cambio en localizadores puede alterar o degradar la cobertura de los casos de prueba clasificados como `Must` o `Críticos` en la matriz RTM.
> 3. **PROHIBIDO RELAJAR O DEBILITAR ASERCIONES:** Queda terminantemente prohibido reducir la exigencia de las aserciones, eliminar validaciones o capturar excepciones silenciosamente para evitar que un test falle.
> 4. **POLÍTICA DE 'NO DECLARADO' Y VERSIÓN MÍNIMA:** Versiones de librerías o dependencias no especificadas se actualizan siguiendo las versiones estables compatibles del proyecto, marcando `No declarado` en lo no informado.

---


## 2. Reglas de Oro del Taller (aplicables a esta etapa)
> Transversales de las Reglas de Oro de `../../rules/AGENTS.md` §5 (ruta resoluble desde este archivo; **condición de carga:** abrir ese archivo solo si su §5 no está ya en contexto, antes de iniciar el Paso 1); aquí se vuelven ejecutables en esta etapa. Incumplirlas = la etapa no se cierra.
- Healer: antes de dar por bueno un test reparado, revisar TODO LO QUE CAMBIO en el diff y confirmar que no se debilitaron aserciones. Apagar un test no es arreglarlo.
- Toda prueba silenciada o marcada como fallo esperado (`test.skip`, `test.fixme`, `test.fail`) sale con ticket formal `DEF-XX` y causa raiz documentada. Prohibido silenciar sin ticket.

## 3. Entradas del Skill

1. **Backlog de Deuda Técnica y Plan de Acción:** Salida formal de la Etapa 7 (`retrospectiva-calidad.md` / `resumen-retro.json`).
2. **Código Fuente del Framework de Pruebas:** Clases Page Object, API Clients, suites de prueba (`specs/`), fixtures y configuraciones.
3. **Nuevos Contratos de API o Cambios de UI:** Documentación de endpoints modificados o nuevas versiones de componentes visuales.

> **Ante la ausencia de cualquier entrada** (en especial la 1, salida de `qa-retro`): aplicar «Condiciones de Parada y Aborto» al final del Pipeline; no continuar con los pasos posteriores.

---

## 4. Salidas del Skill

1. **Bitácora de Mantenimiento y Refactorización (`mantenimiento-refactorizacion.md`):** Registro detallado de selectores actualizados, tests podados, refactorizaciones y métricas de optimización.
2. **Código Refactorizado y Estabilizado:** Archivos de prueba y componentes actualizados en el repositorio.
3. **Resumen Estructurado en JSON (`resumen-mantenimiento.json`):** Contrato de datos validado contra `assets/mantenimiento-schema.json`.
4. **Directorio:** en el ciclo, la bitácora y el JSON se escriben en `docs/qa-cycle/` del proyecto. La entrada de retro se lee desde `docs/qa-cycle/retrospectiva-calidad.md` y `docs/qa-cycle/resumen-retro.json`.

---

## 5. Pipeline de Mantenimiento Paso a Paso (6 Pasos Deterministas)

### Paso 1: Ingestión, Priorización y Análisis de Impacto
1. Ingerir los ítems de deuda técnica diagnosticados en `qa-retro`.
2. Clasificar las acciones de mantenimiento en 3 ejes:
   - **Estabilidad (Anti-Flakiness):** Sustitución de selectores frágiles y esperas desincronizadas.
   - **Rendimiento:** Paralelismo, modularización de precondiciones y reutilización de estados de autenticación.
   - **Evolución:** Actualización de Page Objects y Clientes ante cambios en la aplicación.
3. Revisar las **dependencias de prueba** implicadas (librerías de automatización, drivers, plugins, fixtures): actualizarlas a la **última versión estable compatible de su misma línea mayor** (criterio operativo del Guardrail 4: no rompe el build ni la suite actual); si no hay versión informada ni cambio pendiente, marcar `No declarado`.

### Paso 2: Refactorización y Endurecimiento de Localizadores (Locators)
- Localizar selectores con riesgo de quiebre (XPath absolutos, selectores por posición de CSS, IDs autogenerados).
- Refactorizar hacia selectores semánticos orientados al usuario:
  - Playwright: `getByRole()`, `getByLabel()`, `getByTestId()`.
  - Selenium: `@FindBy` resilientes con atributos semánticos `data-testid` o `aria-*`.
- Centralizar selectores en los Page Objects correspondientes para evitar duplicación (*Single Point of Truth*).

### Paso 3: Optimización de Precondiciones y Gestión de Estado
- Identificar pruebas con pasos repetitivos de UI lentos (ej: login visual en cada test).
- Reemplazar por inyección de estado de sesión (cookies, tokens vía API o Storage State).
- Modularizar fixtures para permitir ejecución aislada e idempotente en múltiples hilos/workers.

### Paso 4: Poda y Consolidación de Suites de Prueba (Test Pruning)
- Evaluar tests que aportan valor nulo o redundante:
  - Fusionar casos combinatorios en pruebas parametrizadas (Data-Driven Testing).
  - Deprecar formalmente tests de funcionalidades obsoletas actualizando la matriz RTM.
  - **Registrar la aprobación del equipo ANTES de deprecar:** responsable y fecha en la columna «Aprobación del Equipo» (sección 3.2 de la plantilla) y, al consolidar, en `aprobaciones_poda` del JSON; sin esa aprobación registrada, la poda queda pendiente y no se ejecuta (Guardrail 1).
  - Asegurar que no se genere ninguna brecha de cobertura en requerimientos activos.
  - **Si la brecha es inevitable** (no existe cobertura alternativa): abortar la poda de ese caso, mantener el test activo, escalar al equipo con ticket y marcar `cobertura_rtm_preservada=false` → `ciclo_completado=false` (ver «Condiciones de Parada y Aborto»).

### Paso 5: Sincronización con Nuevos Contratos de API
- Si hubo cambios en Swagger/OpenAPI o contratos backend:
  - Actualizar payloads y métodos de los clientes HTTP.
  - Ajustar esquemas JSON de validación.
  - El ajuste parte de un contrato nuevo publicado por el proyecto. Se anotan en la bitácora la versión anterior y la nueva (`info.version`), o `No declarado` si el contrato no la trae.
  - Si el contrato nuevo cambia un resultado esperado, el `TC-XXX` vuelve a `qa-diseno` y a su gate humano antes de tocar la aserción. La incidencia entra en `pendientes`.
  - Si la respuesta difiere del contrato y no hay un contrato nuevo, es un defecto: no se ajusta el esquema ni la aserción.

### Paso 6: Generación de la Bitácora de Cambios y Resumen JSON
- Consolidar en `mantenimiento-refactorizacion.md` (redactado desde `assets/mantenimiento-template.md`) el resumen de optimizaciones, tiempo ahorrado estimado y mejoras de estabilidad.
- Generar el JSON de resumen que cierra el ciclo de QA y deja la suite lista para el próximo release.
- **Validar** `resumen-mantenimiento.json` contra `assets/mantenimiento-schema.json` con un validador JSON Schema **draft-07** (p. ej. `jsonschema.Draft7Validator`): si la validación falla → corregir/regenerar el JSON y **revalidar**; si los errores persisten tras la regeneración → **no entregar** el resumen y reportar los fallos de validación al equipo.
- Exigir evidencia verificable del cierre (checkbox «Suite verificada localmente»): comando ejecutado, resultado y ruta del log; si no se ejecutó, marcar `No declarado`.

### Condiciones de Parada y Aborto (aplicables a cualquier paso)
- **Entrada de `qa-retro` ausente:** si la Etapa 7 no entregó `retrospectiva-calidad.md` / `resumen-retro.json`, detener la etapa en el Paso 1 y **no ejecutar los Pasos 2-6**; reportar la entrada faltante y reanudar solo cuando exista.
- **Conflicto con cobertura RTM crítica:** si en los Pasos 2-4 una poda o refactorización degradaría la cobertura de los casos `Must`/`Críticos`, **abortar ese cambio** (revertirlo), conservar la cobertura actual, escalar al equipo con ticket y declarar `cobertura_rtm_preservada=false` → `ciclo_completado=false` con `motivo_incompletitud` y `pendientes`; la etapa no se cierra hasta resolverlo.
- **Validación de esquema fallida (Paso 6):** regenerar → revalidar → si persiste, **no entregar** y reportar.
- **Poda sin aprobación del equipo:** no ejecutar la poda; el caso permanece activo y la incidencia entra en `pendientes`.

---

## 6. Plantilla de Salida (Bitácora de Mantenimiento Markdown)

> **Fuente autoritativa:** `assets/mantenimiento-template.md`. **Condición de carga:** abrir ese asset al iniciar el Paso 6 para redactar la bitácora; el bloque siguiente es una copia idéntica (vista previa) y, si difieren, prevalece el asset.

```markdown
# Bitácora de Mantenimiento y Refactorización: [PROYECTO / SUITE]

## 1. Metadatos del Mantenimiento

| Atributo | Detalle |
| :--- | :--- |
| **Proyecto** | [Nombre del Proyecto] |
| **Tipo de Mantenimiento** | [Correctivo / Evolutivo / Optimización / Anti-Flakiness] |
| **Fecha de Ejecución** | [AAAA-MM-DD] |
| **Arquitecto de Mantenimiento** | Senior QA Automation Maintainability Architect |
| **Fuente de Requerimientos** | [Retrospectiva de Calidad / Ticket de Deuda Técnica] |
| **Framework Evaluado** | [Playwright / Selenium / Cypress / REST Assured] |

---

## 2. Resumen de Optimizaciones y Resultados

| Área de Mejora | Cantidad / Valor Previo | Cantidad / Valor Posterior | Impacto Logrado |
| :--- | :---: | :---: | :--- |
| **Selectores Frágiles Refactorizados** | [N previos] | [N restantes] | [Impacto medido o `No declarado`] |
| **Casos Flaky Mitigados** | [N previos] | [N restantes] | [Impacto medido o `No declarado`] |
| **Pruebas Podadas / Deprecadas** | — | [N] | [Cobertura alternativa verificada o `No declarado`] |
| **Tiempo de Ejecución Estimado** | [X min] | [Y min] | Ahorro del [Z%] en tiempo de CI |

> **Regla de medición:** ninguna celda de resultado puede declararse sin evidencia; si la medición no existe se rellena `No declarado` (prohibido afirmar «100% resiliente» u otros valores superiores sin datos). El ahorro se calcula como `Z = ((X - Y) / X) * 100`, redondeado a 1 decimal, con `X` y `Y` medidas en el mismo entorno y ventana; en el JSON, `metricas_mantenimiento.porcentaje_ahorro_tiempo` replica ese `Z` (o `"No declarado"` si no se midió).

---

## 3. Detalle de Refactorizaciones Realizadas

### 3.1. Localizadores Estabilizados (Anti-Flakiness)
- `LoginPage`: Selector XPath absoluto reemplazado por `getByRole('button', { name: 'Sign In' })`.
- `[Componente]`: Selector CSS por posición sustituido por `[selector estable]`.

### 3.2. Poda de Pruebas y Consolidación (Test Pruning)
| ID Caso Deprecado | Nombre del Caso | Motivo de la Poda | Cobertura Alternativa | Aprobación del Equipo (responsable / fecha) |
| :---: | :--- | :--- | :--- | :--- |
| `TC-088` | [Prueba redundante] | Flujo cubierto al 100% por test de integración API | `[ruta]/[archivo].spec.ts` | [Nombre / AAAA-MM-DD] |

> La aprobación del equipo es obligatoria **antes** de deprecar el caso (Guardrail 1); sin responsable y fecha registrados, la poda no se ejecuta.

### 3.3. Optimización de Estado y Autenticación
- Migración de login visual por UI a inyección de token de sesión vía fixture, con ahorro medido en el entorno real (registrar la duración antes/después; si no se mide: `No declarado`).

### 3.4. Pruebas Silenciadas (tickets `DEF-XX`)
| ID Caso | Ticket `DEF-XX` | Causa Raíz | Responsable |
| :---: | :---: | :--- | :--- |
| `TC-042` | `DEF-07` | [Causa raíz documentada] | [Nombre] |

### 3.5. Acciones Abiertas
| Acción | Responsable | Estado |
| :--- | :--- | :--- |
| [Descripción de la acción pendiente] | [Nombre] | [Abierta / Cerrada] |

---

## 4. Verificación de Preservación de Cobertura RTM

- [ ] Cobertura de casos `Must` / Críticos preservada al 100%.
- [ ] Cero aserciones relajadas o debilitadas.
- [ ] Suite verificada localmente y lista para el siguiente ciclo de pruebas — evidencia: `[comando ejecutado]` → `[resultado]`, log en `[ruta]` (si no se ejecutó: `No declarado`).
- [ ] `resumen-mantenimiento.json` validado contra `assets/mantenimiento-schema.json` con validador draft-07, sin errores.
```

---

## 7. Esquema de Salida JSON (`assets/mantenimiento-schema.json`)

> **Fuente autoritativa:** `assets/mantenimiento-schema.json`. **Condición de carga:** abrir ese asset solo al generar o validar el JSON en el Paso 6; el bloque siguiente es una copia idéntica (vista previa) y, si difieren, prevalece el asset.

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "MantenimientoResumen",
  "type": "object",
  "required": [
    "proyecto",
    "fecha",
    "tipo_mantenimiento",
    "metricas_mantenimiento",
    "selectores_refactorizados",
    "casos_podados",
    "tests_silenciados",
    "aprobaciones_poda",
    "acciones_abiertas",
    "cobertura_rtm_preservada",
    "ciclo_completado"
  ],
  "properties": {
    "proyecto": { "type": "string" },
    "fecha": { "type": "string", "pattern": "^\\d{4}-\\d{2}-\\d{2}$" },
    "tipo_mantenimiento": {
      "type": "string",
      "enum": ["Correctivo", "Evolutivo", "Optimización", "Anti-Flakiness"],
      "description": "Conjunto cerrado alineado con la sección 1 de assets/mantenimiento-template.md; cualquier otro valor se rechaza."
    },
    "metricas_mantenimiento": {
      "type": "object",
      "required": ["total_selectores_actualizados", "total_casos_flaky_mitigados", "total_casos_podados", "porcentaje_ahorro_tiempo"],
      "properties": {
        "total_selectores_actualizados": { "type": "integer", "minimum": 0 },
        "total_casos_flaky_mitigados": { "type": "integer", "minimum": 0, "description": "Casos flaky mitigados en este ciclo; corresponde a la fila 'Casos Flaky Mitigados' de la sección 2 de la plantilla." },
        "total_casos_podados": { "type": "integer", "minimum": 0 },
        "porcentaje_ahorro_tiempo": {
          "oneOf": [
            { "type": "number", "minimum": 0, "maximum": 100, "description": "Fórmula: Z = ((X - Y) / X) * 100, con X = tiempo_previo_min y Y = tiempo_posterior_min medidos en el mismo entorno y ventana; redondeado a 1 decimal." },
            { "const": "No declarado", "description": "Uso exclusivo cuando X o Y no se midieron en el entorno real (Política de 'No declarado')." }
          ]
        },
        "tiempo_previo_min": { "type": "number", "minimum": 0, "description": "X: duración previa de la suite (min) antes del mantenimiento; obligatoria cuando porcentaje_ahorro_tiempo es numérico." },
        "tiempo_posterior_min": { "type": "number", "minimum": 0, "description": "Y: duración posterior (min) tras el mantenimiento; obligatoria cuando porcentaje_ahorro_tiempo es numérico." }
      },
      "allOf": [
        {
          "if": { "properties": { "porcentaje_ahorro_tiempo": { "type": "number" } }, "required": ["porcentaje_ahorro_tiempo"] },
          "then": { "required": ["tiempo_previo_min", "tiempo_posterior_min"] },
          "description": "Rama ahorro medido: si se declara un porcentaje numérico, exige los datos fuente X (tiempo_previo_min) e Y (tiempo_posterior_min) para que la métrica sea reproducible; si no se midió, declarar 'No declarado'."
        }
      ]
    },
    "selectores_refactorizados": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["componente", "selector_anterior", "selector_nuevo"],
        "properties": {
          "componente": { "type": "string" },
          "selector_anterior": { "type": "string" },
          "selector_nuevo": { "type": "string" }
        }
      }
    },
    "casos_podados": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id_caso", "motivo"],
        "properties": {
          "id_caso": { "type": "string", "pattern": "^TC-\\d{3}$" },
          "motivo": { "type": "string", "minLength": 1 },
          "nombre_caso": { "type": "string", "description": "Nombre legible del caso; corresponde a la columna 'Nombre del Caso' de la sección 3.2 de la plantilla." },
          "cobertura_alternativa": { "type": "string", "description": "Prueba que absorbe la cobertura (ruta o identificador), o 'No declarado' si la funcionalidad fue discontinuada." }
        }
      }
    },
    "tests_silenciados": {
      "type": "array",
      "description": "Toda prueba silenciada (test.skip, test.fixme, test.fail) exige ticket formal DEF-XX con causa raíz y responsable (Regla de Oro del Taller).",
      "items": {
        "type": "object",
        "required": ["id_caso", "ticket_def", "causa_raiz", "responsable"],
        "properties": {
          "id_caso": { "type": "string", "pattern": "^TC-\\d{3}$" },
          "ticket_def": { "type": "string", "pattern": "^DEF-\\d{2}$" },
          "causa_raiz": { "type": "string", "minLength": 1 },
          "responsable": { "type": "string", "minLength": 1 }
        }
      }
    },
    "aprobaciones_poda": {
      "type": "array",
      "description": "Aprobación formal del equipo por cada prueba podada (Guardrail 1): se registra en la sección 3.2 de la plantilla antes de deprecar.",
      "items": {
        "type": "object",
        "required": ["id_caso", "aprobado_por", "fecha"],
        "properties": {
          "id_caso": { "type": "string", "pattern": "^TC-\\d{3}$" },
          "aprobado_por": { "type": "string", "minLength": 1 },
          "fecha": { "type": "string", "pattern": "^\\d{4}-\\d{2}-\\d{2}$" },
          "referencia_ticket": { "type": "string", "description": "Ticket o PR que documenta la aprobación; 'No declarado' si no existe." }
        }
      }
    },
    "acciones_abiertas": {
      "type": "array",
      "description": "Acciones de seguimiento del mantenimiento; toda acción exige responsable para poder cerrar el ciclo.",
      "items": {
        "type": "object",
        "required": ["descripcion", "responsable", "estado"],
        "properties": {
          "descripcion": { "type": "string", "minLength": 1 },
          "responsable": { "type": "string", "minLength": 1 },
          "estado": { "type": "string", "enum": ["Abierta", "Cerrada"] }
        }
      }
    },
    "cobertura_rtm_preservada": { "type": "boolean" },
    "ciclo_completado": {
      "type": "boolean",
      "description": "Regla binaria: true sii (a) la poda/mantenimiento está ejecutado con su bitácora y sus aprobaciones registradas, (b) toda prueba silenciada tiene ticket DEF-XX y causa raíz, y (c) no quedan acciones abiertas sin responsable. Ramas (allOf/if-then): false -> exige motivo_incompletitud no vacío y pendientes con al menos un elemento; true -> exige cobertura_rtm_preservada=true y las tres listas de evidencia presentes; casos_podados no vacío -> exige aprobaciones_poda no vacío."
    },
    "motivo_incompletitud": { "type": "string", "minLength": 1, "description": "Obligatorio cuando ciclo_completado=false: motivo por el que el ciclo no se cierra." },
    "pendientes": {
      "type": "array",
      "minItems": 1,
      "items": { "type": "string", "minLength": 1 },
      "description": "Obligatorio cuando ciclo_completado=false: cada pendiente debe indicar responsable o ticket."
    }
  },
  "allOf": [
    {
      "if": { "properties": { "ciclo_completado": { "const": false } }, "required": ["ciclo_completado"] },
      "then": { "required": ["motivo_incompletitud", "pendientes"], "properties": { "motivo_incompletitud": { "minLength": 1 }, "pendientes": { "minItems": 1 } } },
      "description": "Rama ciclo_completado=false: exige motivo_incompletitud (no vacío) y pendientes (>= 1) que detalle cada bloqueo con responsable o ticket."
    },
    {
      "if": { "properties": { "ciclo_completado": { "const": true } }, "required": ["ciclo_completado"] },
      "then": {
        "required": ["tests_silenciados", "aprobaciones_poda", "acciones_abiertas"],
        "properties": { "cobertura_rtm_preservada": { "const": true } }
      },
      "description": "Rama ciclo_completado=true: exige cobertura_rtm_preservada=true y las tres listas de evidencia presentes (tests_silenciados con ticket DEF-XX y causa raíz, aprobaciones_poda por caso podado, acciones_abiertas con responsable), aunque estén vacías si no aplica."
    },
    {
      "if": { "properties": { "casos_podados": { "minItems": 1 } }, "required": ["casos_podados"] },
      "then": { "properties": { "aprobaciones_poda": { "minItems": 1 } } },
      "description": "Rama con podas: si hay casos_podados, debe existir al menos una aprobación del equipo (una entrada por id_caso; la correspondencia id a id se verifica en el Paso 6)."
    }
  ]
}
```
