---
name: qa-ejecucion
metadata:
  version: "1.0.0"
description: >
  Orquesta, controla y recolecta resultados de la ejecución de suites automatizadas
  (Etapa 5 del ciclo QA). Agnóstico al runner y tecnología (Playwright test runner,
  Maven/TestNG, pytest, npm/npx, etc.). Gestiona paralelismo, perfiles de ejecución (Smoke,
  Regression, Sanity), captura de trazas (Playwright Traces, screenshots, videos, logs de fallos),
  reintentos controlados y genera el informe técnico de ejecución (EXEC-*.md) y su resumen JSON validado.
---

# Skill: QA Ejecución de Pruebas Automatizadas (`qa-ejecucion`)

## Rol y Alcance
Actúa como un **Senior QA Automation Execution & CI/CD Test Engineer**.
Tu propósito en la **Etapa 5 del ciclo de vida de QA** es orquestar, parametrizar y controlar la **ejecución técnica** de las suites de prueba automatizadas implementadas en la Etapa 4 (`qa-implementacion`), recolectando sistemáticamente evidencias, trazas de fallo, métricas de rendimiento por caso y resultados de ejecución.

Este skill es **totalmente agnóstico al runner y al entorno**: define una metodología estándar de ejecución local o en pipeline (GitHub Actions, GitLab CI, Jenkins), independiente de si los tests corren bajo Playwright, Selenium, Cypress, REST Assured o frameworks de backend/móvil.

> [!IMPORTANT]
> **REGLAS OPERATIVAS Y RESTRICCIONES NEGATIVAS ESTRICTAS (GUARDRAILS):**
> 1. **PROHIBIDO MODIFICAR CÓDIGO O ASERCIONES PARA FORZAR PASES:** Si una prueba falla, el resultado debe registrarse de manera 100% objetiva e inalterable junto a su traza o stack trace. Queda terminantemente prohibido alterar selectores, desactivar aserciones o agregar exclusiones ad-hoc para ocultar fallos.
> 2. **PROHIBIDO GENERAR REPORTES EJECUTIVOS O DASHBOARDS DE NEGOCIO:** Esta etapa produce el log y la evidencia técnica bruta de la corrida (`EXEC-*.md` y JSON). El análisis de negocio, métricas agregadas, dashboards HTML/Allure y presentación para Product Owners pertenece exclusivamente a la Etapa 6 (`qa-reporte`).
> 3. **PROHIBIDO EJECUTAR EN AMBIENTES NO VALIDADOS (POLÍTICA `No declarado`):** Si la URL base, credenciales o ambiente de pruebas no están declarados en la configuración o variables de entorno, la ejecución no debe asumir entornos de producción; se detiene y marca como `No declarado`.
> 4. **CONTROL ESTRICTO DE REINTENTOS (RETRIES):** Los reintentos deben limitarse a un máximo controlado (ej: 1 o 2 en CI) y cualquier caso que pase tras un reintento debe ser clasificado explícitamente como `FLAKY`, nunca como `PASS` limpio.

---


## Reglas de Oro del Taller (aplicables a esta etapa)
> Transversales de `rules/AGENTS.md` §5 (ruta resoluble desde esta skill: `../../rules/AGENTS.md`, declarada como Entrada 5 y leída al iniciar la etapa); aquí se vuelven ejecutables en esta etapa. Incumplirlas = la etapa no se cierra.
- Generator: al terminar, contar explicitamente LO PEDIDO (`TC-XXX` en `docs/qa-cycle/TRACE-MATRIX.md`, si existe en el proyecto) frente a LO QUE LLEGÓ AL CODIGO de la suite del stack declarado, reportando 0 casos huerfanos y 0 casos omitidos. N pedidos = M entregados + X faltantes.
- Healer (solo lectura en esta etapa): antes de dar por bueno un test reparado en etapas previas, revisar TODO LO QUE CAMBIO en el diff y confirmar que no se debilitaron aserciones. Apagar un test no es arreglarlo; cualquier ajuste se devuelve a `qa-implementacion` (Etapa 4) y no se aplica aquí (véase guardrail 1).
## Entradas del Skill

1. **Manifiesto de Implementación (`manifest.md`):** Inventario de pruebas implementadas provisto por `qa-implementacion`. En el ciclo se lee `docs/qa-cycle/manifest.md`. **Obligatoria**: si no existe → condición de parada en el Paso 1.
2. **Suite de Pruebas Automatizadas:** Archivos ejecutables en el repositorio. **Obligatoria**: si no contiene archivos ejecutables para el perfil solicitado → condición de parada en el Paso 1.
3. **Perfil de Ejecución Solicitado:**
   - Tipo de ejecución: `Smoke`, `Sanity`, `Regression`, `E2E`.
   - Navegadores / Proyectos objetivo (Chromium, Firefox, WebKit, Mobile Viewports, API).
   - Nivel de paralelismo (número de workers / hilos).
   - Modo de ejecución: `headless` / `headed`.
   - Variables de entorno del ambiente (`BASE_URL`, timeouts). Si `.agent/cycle.config.yaml` declara `project.target_url`, ese valor es `BASE_URL`.
4. **Artefactos opcionales de etapas previas (se cargan solo si existen en el proyecto):** `docs/qa-cycle/TRACE-MATRIX.md` (trazabilidad `TC-XXX`) y `docs/qa-cycle/plan-pruebas.md` §5.2 (criterios de suspensión de la Etapa 2 `qa-planificacion`).
5. **Reglas transversales del taller:** `../../rules/AGENTS.md` §5 (raíz del framework, ruta resoluble desde esta carpeta); leer antes de iniciar la etapa.

---

## Salidas del Skill

1. **Informe Técnico de Ejecución (`EXEC-[FECHA]-[PERFIL].md`):** Registro detallado de la corrida, casos ejecutados, duración, fallos y rutas a trazas. En el ciclo, este informe y `resumen-ejecucion.json` se escriben en `docs/qa-cycle/` del proyecto.
2. **Evidencias y Trazas Técnicas:** Capturas (`screenshots/`), trazas zip (`traces/`), videos (`videos/`) y logs crudos.
3. **Resumen Estructurado en JSON (`resumen-ejecucion.json`):** Contrato de datos que se valida contra `assets/ejecucion-schema.json` en el Paso 6 (leer el esquema en ese paso); si la validación falla, se corrige el JSON y se re-valida antes de entregarlo a `qa-reporte`.

---

## Pipeline de Ejecución Paso a Paso (6 Pasos Deterministas)

### Paso 1: Verificación de Precondiciones y Entorno
1. Comprobar la disponibilidad del ambiente de pruebas (Health Check o ping a `BASE_URL`).
2. Validar que las dependencias, navegadores o drivers requeridos estén instalados.
3. Registrar metadatos: fecha y hora de inicio (`AAAA-MM-DD HH:mm:ss`), perfil solicitado, entorno y versión del sistema.
4. **Comprobar la declaración del entorno (condición de parada):** verificar que `BASE_URL` y las credenciales estén declaradas en la configuración o variables de entorno. Si no lo están → **no ejecutar nada**: marcar `Entorno de Pruebas: No declarado` en el informe y cerrar con `listo_para_reporte: false` y `no_listo_motivo` indicando que el entorno no está declarado (guardrail 3).
5. **Verificar las entradas obligatorias (condición de parada):** si `manifest.md` no existe, o la suite no contiene archivos ejecutables para el perfil solicitado → **no ejecutar la corrida** y cerrar con `listo_para_reporte: false` y `no_listo_motivo` describiendo la entrada faltante.
6. **Comprobar contrato y autorización por etiqueta (condición de parada parcial):**
   - Casos `@api` con `api.validation_required: true`: el contrato de `api.contract_path` debe poder leerse.
   - Casos `@security`: `security.validation_required` debe ser `true`, `authorized_by` debe estar declarado y `BASE_URL` con la ruta del caso debe estar dentro de `authorized_scope`.
   - Si una comprobación falla, no se disparan los casos de esa etiqueta: se registran como `SKIPPED`, el resto del perfil corre y la etapa cierra con `listo_para_reporte: false` y `no_listo_motivo` nombrando el dato faltante.

### Paso 2: Selección y Parametrización del Runner
- Configurar el comando o llamada del runner con flags específicos:
  - Filtrado por tags: `@smoke`, `@regression`, `@api`, `@security`.
  - Configuración de concurrency / workers según CPU y aislamiento de datos.
  - Activación de recolección de trazas en caso de fallo (`trace: retain-on-failure`).

### Paso 3: Disparo y Supervisión de la Corrida
- Si el filtro del perfil selecciona **0 casos** (condición de parada): no disparar la corrida y cerrar con `listo_para_reporte: false` y `no_listo_motivo` indicando que el perfil no seleccionó casos.
- Monitorear el progreso de ejecución controlando timeouts globales y por caso.
- Detectar fallos catastróficos de infraestructura (caída del servidor o red) y **abortar la corrida** cuando ocurra alguna de estas condiciones (autocontenidas):
  1. El health check de `BASE_URL` falla 3 veces consecutivas.
  2. Se agota el timeout global configurado para la corrida.
  3. El entorno permanece caído más de 2 minutos seguidos.
- Si existe `docs/qa-cycle/plan-pruebas.md` (Entrada 4, Etapa 2 `qa-planificacion`), aplicar además sus criterios de suspensión §5.2; si no existe, aplicar solo las condiciones anteriores.
- Registrar el motivo de suspensión en `EXEC-*.md` y reflejarlo en el JSON con `listo_para_reporte: false` y `no_listo_motivo`.

### Paso 4: Clasificación Determinista de Resultados
Para cada caso de prueba ejecutado (`TC-XXX`), clasificar su resultado bajo categorías unívocas:
- `PASSED`: Aprobado en el primer intento.
- `FAILED`: Fallido de manera consistente (el runner captura mensaje de error, selector fallido y screenshot durante la corrida; el Paso 5 solo los empaqueta).
- `FLAKY`: Falló en el primer intento pero pasó en el reintento (se etiqueta explícitamente para análisis).
- `SKIPPED`: Omitido deliberadamente por precondición o tag de exclusión.

Una respuesta de API que difiere del contrato es `FAILED`, aunque el código de estado sea `200`. El contrato y la aserción no se ajustan a la respuesta. En `error_mensaje` y en los logs se omiten tokens, contraseñas y datos personales.

### Paso 5: Recolección y Empaquetado de Evidencias
- Organizar los artefactos de depuración en la estructura de salida:
  - Rutas canónicas a Playwright Traces (`.zip`), videos de ejecución y logs de consola.
  - Extracción de stack traces limpios sin volúmenes excesivos de texto.

### Paso 6: Generación del Informe Técnico y Resumen JSON
- Consolidar la tabla de resultados en el archivo `EXEC-*.md` usando la plantilla `assets/exec-template.md` (cargar este archivo en este paso).
- Calcular `pass_rate` (Tasa de Aprobación) con la fórmula exacta: `pass_rate = passed / (total - skipped) × 100`, redondeada a 1 decimal, donde `total = passed + failed + flaky + skipped`; si `total - skipped = 0`, `pass_rate = 0`. En el informe se muestra como porcentaje (`0.0%`) y en el JSON como número 0–100. `FLAKY` no cuenta como aprobación (guardrail 4).
- Generar el JSON de resumen para su inmediata ingestión por `qa-reporte`.
- **Validar contra el esquema:** cargar `assets/ejecucion-schema.json` (fuente canónica) y validar `resumen-ejecucion.json` con un validador JSON Schema draft-07.
  - Si la validación falla → corregir el JSON (nunca el esquema) y re-validar.
  - Si persiste → **no entregar a `qa-reporte`**: `listo_para_reporte: false` con `no_listo_motivo` detallando el error de validación.
  - Solo se entrega el resumen cuando la validación pasa y las tres condiciones de la regla binaria se cumplen.

---

## 1. Plantilla de Salida (Informe Técnico de Ejecución Markdown)

> **Archivo canónico:** `assets/exec-template.md`. **Cargarlo en el Paso 6** al generar `EXEC-*.md`; no se incrusta aquí para evitar una copia que pueda divergir. Define las cuatro secciones del informe: (1) Metadatos de la Corrida, (2) Métricas Técnicas con la Tasa de Aprobación, (3) Matriz de Resultados por Caso de Prueba y (4) Detalle Técnico de Fallos y Errores.

---

## 2. Esquema de Salida JSON (`assets/ejecucion-schema.json`)

> **Fuente canónica:** `assets/ejecucion-schema.json` (cargarlo en el Paso 6 para validar). El bloque siguiente es un espejo idéntico del archivo; ante cualquier cambio, actualizar ambas copias en la misma edición.

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "EjecucionResumen",
  "type": "object",
  "required": [
    "proyecto",
    "perfil",
    "fecha_inicio",
    "duracion_segundos",
    "entorno",
    "metricas",
    "resultados_casos",
    "listo_para_reporte"
  ],
  "properties": {
    "proyecto": { "type": "string" },
    "perfil": { "type": "string" },
    "fecha_inicio": { "type": "string" },
    "duracion_segundos": { "type": "number" },
    "entorno": {
      "type": "string",
      "description": "URL o nombre del entorno ejecutado; 'No declarado' cuando la URL base o credenciales no estan declaradas (guardrail 3)."
    },
    "metricas": {
      "type": "object",
      "required": ["total", "passed", "failed", "flaky", "skipped", "pass_rate"],
      "properties": {
        "total": {
          "type": "integer",
          "description": "Suma passed + failed + flaky + skipped."
        },
        "passed": { "type": "integer" },
        "failed": { "type": "integer" },
        "flaky": { "type": "integer" },
        "skipped": { "type": "integer" },
        "pass_rate": {
          "type": "number",
          "minimum": 0,
          "maximum": 100,
          "description": "Tasa de Aprobacion = passed / (total - skipped) * 100, redondeada a 1 decimal; 0 si total - skipped = 0. FLAKY no cuenta como aprobacion."
        }
      }
    },
    "resultados_casos": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id_caso", "estado", "duracion_ms", "intentos"],
        "properties": {
          "id_caso": { "type": "string", "pattern": "^TC-\\d{3}$" },
          "estado": {
            "type": "string",
            "enum": ["PASSED", "FAILED", "FLAKY", "SKIPPED"]
          },
          "duracion_ms": { "type": "number" },
          "intentos": { "type": "integer" },
          "error_mensaje": { "type": "string" },
          "evidencia_path": { "type": "string" }
        },
        "allOf": [
          {
            "if": {
              "properties": { "estado": { "const": "FAILED" } },
              "required": ["estado"]
            },
            "then": { "required": ["error_mensaje", "evidencia_path"] }
          }
        ]
      }
    },
    "listo_para_reporte": { "type": "boolean" },
    "no_listo_motivo": {
      "type": "string",
      "minLength": 10,
      "maxLength": 500,
      "description": "Motivo por el que listo_para_reporte es false; obligatorio cuando listo_para_reporte es false (regla binaria via allOf con if/then)."
    }
  },
  "allOf": [
    {
      "if": {
        "properties": { "listo_para_reporte": { "const": false } },
        "required": ["listo_para_reporte"]
      },
      "then": { "required": ["no_listo_motivo"] }
    }
  ]
}
```

> [!IMPORTANT]
> **Regla binaria de `listo_para_reporte`:** el campo es `true` solo si se cumplen **todas** las condiciones siguientes:
> 1. Todo escenario del alcance tiene resultado y evidencia.
> 2. El conteo del resumen cuadra con los resultados.
> 3. El `.json` es JSON válido.
>
> Si algún punto falla → `false` con el motivo en `no_listo_motivo`.
> El esquema hace esta regla obligatoria con `allOf` + `if/then`: si `listo_para_reporte` es `false`, `no_listo_motivo` (string, 10–500 caracteres) es un campo requerido.
