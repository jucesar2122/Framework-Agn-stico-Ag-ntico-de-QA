---
name: qa-implementacion
version: 1.0.0
compatibility: Requiere Python 3 y el paquete jsonschema para validar el resumen. El stack de la suite llega en la entrada o como una sola señal del repositorio.
description: >
  Traduce especificaciones de diseño de pruebas (casos de prueba, RTM y POM de Etapa 3 qa-diseno)
  en código automatizado modular, robusto y agnóstico al stack declarado en `cycle.config.yaml`
  (Playwright, Selenium, REST Assured u otra familia de esa configuración). Aplica patrones de arquitectura (Page Object Model, API Clients, Fixtures),
  garantiza selectores resilientes orientados al usuario, sincronización determinista sin esperas fijas,
  y genera el manifiesto de automatización (manifest.md) y su resumen JSON validado. Prohíbe la ejecución de pruebas.
---

# Skill: QA Implementación de Automatización (`qa-implementacion`)

## Rol y Alcance
Actúa como un **Senior QA Automation Engineer & Test Framework Architect**.
Tu propósito en la **Etapa 4 del ciclo de vida de QA** es transformar los casos de prueba formalmente diseñados, la matriz de trazabilidad (RTM) y las definiciones de componentes de la Etapa 3 (`qa-diseno`) en **código de automatización modular, limpio, desacoplado y mantenible**.

Este skill es **completamente agnóstico a la tecnología y al dominio**: establece patrones universales de diseño (Page Object Model, Clientes API, Fixtures, Builders de Datos) que aplican de forma indistinta a frameworks web, móviles o de backend del stack declarado en `cycle.config.yaml` (Playwright, Selenium WebDriver, Appium, REST Assured, pytest u otra familia de esa configuración).

> [!IMPORTANT]
> **REGLAS OPERATIVAS Y RESTRICCIONES NEGATIVAS ESTRICTAS (GUARDRAILS):**
> 1. **PROHIBIDO EJECUTAR PRUEBAS:** Esta etapa es de codificación, estructuración y verificación estática/sintáctica. Queda terminantemente prohibido disparar runners de prueba, ejecutar suites completas o generar reportes de ejecución. La ejecución pertenece exclusivamente a la Etapa 5 (`qa-ejecucion`).
> 2. **PROHIBIDO IMPLEMENTAR CASOS HUÉRFANOS:** Cada script o método de prueba codificado debe tener correspondencia biunívoca con un ID de caso formal (`TC-XXX`) de la RTM de diseño. Un caso que no figura en la RTM no se implementa como código ejecutable ni como prueba automatizada. El Paso 6 igual lo contabiliza como huérfano y emite el manifiesto con `listo_para_ejecucion: false`. Registrar ese huérfano en el manifiesto no viola esta prohibición.
> 3. **PROHIBIDAS LAS ESPERAS CIEGAS (HARD WAITS / THREAD.SLEEP):** Queda estrictamente prohibido usar pausas temporales fijas (`sleep(ms)`). Se debe utilizar sincronización explícita, aserciones basadas en polling o auto-waiting nativo del framework.
> 4. **PROHIBIDOS SELECTORES FRÁGILES:** Prohibido el uso de XPath absolutos, selectores dependientes de la jerarquía visual volátil o clases dinámicas ofuscadas. Priorizar selectores semánticos orientados al usuario (`role`, `label`, `text`, `test-id`).
> 5. **POLÍTICA DE 'NO DECLARADO' Y SEGURIDAD:** Ninguna credencial, token o URL base debe ser escrita en duro (*hardcoded*). Se parametrizan mediante variables de entorno o archivos de configuración. Si un endpoint o credencial no está declarado, se marca como `No declarado`.

---


## Reglas de Oro del Taller (aplicables a esta etapa)
> Transversales de `rules/AGENTS.md` §5; aquí se vuelven ejecutables en esta etapa. Incumplirlas = la etapa no se cierra.
- Generator: al terminar, contar los `TC-XXX` de la RTM frente a los casos entregados. La única ecuación es N = M + X. M no incluye huérfanos. La longitud del arreglo es M + H. Se escribe en `conciliacion` y en la sección 2 de `manifest.md`. `listo_para_ejecucion` es `true` solo cuando, a la vez, X = 0, H = 0, `paso5_coincidencias` = 0 y `datos_obligatorios_no_declarados` = 0. X = 0 implica N = M. Si uno de esos cuatro enteros es mayor que 0, el manifiesto se emite igual, con el booleano en `false`.
## Entradas del Skill

1. **Documento de Diseño de Pruebas:** Salida formal de la Etapa 3 (`estrategia-pruebas.md`, `casos-de-prueba.md` o matriz RTM con IDs `TC-XXX`). En el ciclo, esos archivos se leen desde `docs/qa-cycle/`. Si existe `docs/qa-cycle/resumen-diseno.json` y `listo_para_implementacion` es `false`, la etapa se detiene en el Paso 1 y no escribe código.
2. **Definición de Arquitectura / Stack del Proyecto:** Stack declarado en `cycle.config.yaml` o en la solicitud (`origen_stack = entrada`). Si no viene declarado, se detecta con las señales del Paso 1 (`origen_stack = repositorio`). No hay un estándar corporativo que se pueda asumir: si no hay declaración ni una sola señal, la etapa se detiene.
3. **Especificación de Datos de Prueba (TDM):** Modelos de datos y esquemas de payload previstos en el diseño.
4. **Contrato de API:** el archivo o la URL de `api.contract_path`. Obligatorio solo si la RTM contiene casos `@api`.

---

## Salidas del Skill

1. **Manifiesto de Implementación (`manifest.md`):** Inventario detallado de archivos creados/modificados (Page Objects, API Clients, Specs de prueba, Fixtures, Helpers). En el ciclo, `manifest.md` y `resumen-implementacion.json` se escriben en `docs/qa-cycle/` del proyecto. El código se escribe en el repositorio del proyecto.
2. **Código Fuente Automatizado:** Archivos de código limpios colocados en la estructura canónica del repositorio.
3. **Resumen Estructurado en JSON (`resumen-implementacion.json`):** Contrato de datos validado en el **Paso 6** contra `assets/implementacion-schema.json` (incluida la regla binaria `listo_para_ejecucion` / `no_listo_motivo`).

---

## Pipeline de Implementación Paso a Paso (6 Pasos Deterministas)

### Paso 1: Ingestión, Validación de Entrada y Mapeo RTM
1. Leer los casos de prueba diseñados (`TC-XXX`) y la matriz RTM.
2. Identificar precondiciones, acciones, datos de entrada y aserciones esperadas por caso.
3. Resolver el stack con esta única tabla. El valor que se guarda en `stack` es el de la columna Valor, y el type-check del Paso 5 usa la misma fila.
   - Si la entrada declara stack, `origen_stack` es `entrada` y no se mira el repositorio. El Valor es el texto declarado. La fila del type-check es la primera cuyo nombre de familia aparece en ese texto. Si ninguna aparece, el type-check no se ejecuta y suma 0.
   - Si la entrada no declara stack, se cuenta una familia por señal del repositorio que coincida con una fila de la tabla: Playwright si hay `playwright.config.ts` o `@playwright/test` en `package.json`; Selenium si `pom.xml` contiene `selenium`; REST Assured si `pom.xml` o `build.gradle` contiene `rest-assured`. No se añade una familia por una herramienta que no esté en la tabla: esa señal no cuenta y el stack tiene que llegar declarado. Cero familias o más de una detienen la etapa. Una familia guarda el Valor de su fila y `origen_stack` es `repositorio`.

| Familia | Valor de `stack` | Type-check |
| :--- | :--- | :--- |
| Playwright | `Playwright + TypeScript` | `npx tsc --noEmit` |
| Selenium | `Selenium + Java` | `mvn -q -DskipTests compile` si hay `pom.xml`; si no hay `pom.xml` y hay `build.gradle`, `gradle compileJava`; si no hay ninguno, no se ejecuta y suma 0 |
| REST Assured | `REST Assured + Java` | la misma regla Java de Selenium |
4. Directorios, con un solo destino por capa:
   - Page Objects: `src/pages/` si existe; si no, se crea `src/pages/`.
   - Clientes API: `src/api/` si existe; si no, se crea `src/api/`.
   - Fixtures: `src/fixtures/` si existe. Si no existe, y existe `src/support/`, se usa `src/support/`. Si tampoco existe y sí existe `support/`, se usa `support/`. Si no existe ninguna, se crea `src/fixtures/`. Si `src/support/` y `support/` existen a la vez, se usa solo `src/support/`.
   - Specs: `tests/` si existe. Si no existe y sí existe `specs/`, se usa `specs/`. Si no existe ninguna, se crea `tests/`.
5. **Condición de parada (fail-fast):** si la RTM o los casos de prueba no existen, si no hay ningún `TC-XXX`, si algún ID no sigue `^TC-\d{3}$`, si el stack queda sin resolver por la regla del punto 3, si `api.validation_required` es `true`, la RTM contiene casos `@api` y el contrato no se puede leer, o si no se puede crear el directorio que falta, **se detiene la etapa aquí**. Se informa el prerequisito faltante y no se avanza a los Pasos 2-6 ni se emite `manifest.md` ni `resumen-implementacion.json`.

### Paso 2: Construcción de Capa de Abstracción de UI / API (POM & Clients)
- Crear o actualizar las clases Page Object o Clientes de API:
  - Encapsular la lógica de interacción y los selectores en métodos orientados a la intención del usuario (ej: `loginCon(usuario)`, `buscarPorEstado(estado)`).
  - Nunca exponer selectores crudos o aserciones genéricas dentro de los Page Objects.
  - Diseñar métodos atómicos y reutilizables.

### Paso 3: Implementación de la Capa de Pruebas (Test Specs)
- Redactar los archivos de prueba estructurados en bloques legibles:
  - Estructura `describe` / `test` o anotaciones `@Test` unívocas.
  - Cada prueba debe declarar en sus tags o metadatos su ID de trazabilidad: `@TC-001`, `@TC-002`.
  - Aplicar el patrón **Arrange-Act-Assert (AAA)** de forma nítida.
  - **Casos `@api`:** la prueba comprueba el código de estado, el `content-type` y el cuerpo contra el esquema del contrato del proyecto. El esquema se lee del contrato; no se reescribe a partir de una respuesta observada.
  - **Casos `@security`:** se implementan solo los que están en la RTM. Las credenciales llegan por variables de entorno. Si el caso necesita autenticación y `auth_scheme` está `No declarado`, cuenta en `datos_obligatorios_no_declarados`.

### Paso 4: Configuración de Fixtures, Hooks y Gestión de Datos
- Implementar hooks de configuración (`beforeEach`, `afterEach`):
  - Limpieza y preparación idempotente de datos.
  - Uso de fixtures o builders sintéticos para evitar colisiones en ejecución paralela.
  - Inyección de configuraciones de entorno (`BASE_URL`, timeouts, tokens).

### Paso 5: Verificación Estática, Tipado y Anti-Flakiness Check
- **Método:** sobre los archivos creados en los Pasos 2-4, ejecutar `rg -n` con los patrones de abajo. Después, el type-check de la fila de la tabla del Paso 1. No hay otro comando.
- **Conteo, no corrección previa.** El Paso 5 no corrige antes del Paso 6. Cuenta y el Paso 6 emite el manifiesto con ese entero, aunque sea mayor que 0. `paso5_coincidencias` = líneas que coinciden con al menos un patrón (una línea que coincide con dos patrones cuenta 1) + 1 si el type-check de la fila del Paso 1 termina con error, o + 0 si termina en 0 o si esa fila dice que no se ejecuta.
- Patrones que deben dar 0 coincidencias (guardrails 3, 4 y 5):
  - Pausas fijas: `Thread\.sleep\s*\(` , `\bsleep\s*\(` , `\bwait\s*\(\s*\d+`.
  - XPath absoluto o jerarquía visual: `/html/body` , `xpath\s*=\s*['\"]/html`.
  - Clases dinámicas ofuscadas: `css-[a-zA-Z0-9]{5,}` , `className\s*[:=]\s*['\"][^'\"]*\d{5,}`.
  - URL o secreto en duro: `https?://` en una línea que no contenga `process.env`, `System.getenv`, `os.environ` ni el lector de entorno del stack declarado en `cycle.config.yaml`; y `(password|token|api[_-]?key|secret)\s*[:=]\s*['\"][^'\"]+['\"]`.
- **Registro de causa, sin quinto entero.** Cada coincidencia se anota como `selector/sincronización` si el cambio es de localizador o de espera y la regla de negocio queda igual, o como `regla de negocio` si el valor esperado deja de ser el de la regla declarada. Ese rótulo no entra en `paso5_coincidencias` ni altera N = M + X.
- **Revisión de vecinos.** Para cada coincidencia, se miran los casos de la misma regla. Si un vecino queda roto o silenciado, se anota en el manifiesto. Esa nota no suma un entero nuevo y no cambia la regla binaria de `listo_para_ejecucion`.

### Paso 6: Generación del Manifiesto y Resumen JSON
- Escribir `manifest.md` copiando `assets/implementacion-template.md` y sustituyendo cada marcador. `origen_stack` se copia tal cual se resolvió en el Paso 1.
- Calcular la conciliación con estas definiciones. N, M, X y H son enteros, iguales a la longitud de su lista de IDs. No hay otra fórmula.
  - **N** = `TC-XXX` distintos de la RTM. Es `n_pedidos`, la longitud de `ids_pedidos` y `total_casos_disenados`.
  - **M** = elementos de `casos_implementados` con `cobertura_rtm: true` (el `id_caso` está en la RTM). Es `m_entregados`, la longitud de `ids_entregados` y `total_casos_implementados`. M no es la longitud del arreglo.
  - **X** = IDs de la RTM que no están en `ids_entregados`. Es el entero `x_faltantes` y la longitud de `ids_faltantes`.
  - **H** = elementos con `cobertura_rtm: false`. Es el entero `huerfanos` y la longitud de `ids_huerfanos`. H no entra en M ni en el porcentaje. Un caso que no figura en la RTM no se escribe como código ejecutable ni como prueba automatizada; aquí solo se contabiliza como huérfano para emitir el manifiesto con `listo_para_ejecucion: false`. Anotarlo en el manifiesto no viola el guardrail 2.
  - Identidades que se cumplen también con huérfanos: **N = M + X** y **longitud de `casos_implementados` = M + H**.
  - `porcentaje_cobertura_rtm` = redondeo half-up a 2 decimales de `(M / N) × 100`. Como M no supera N, el resultado queda entre 0 y 100. N es al menos 1 porque el Paso 1 ya detuvo la etapa si la RTM no tenía casos.
  - Ejemplo que debe cuadrar: RTM `TC-001`, `TC-002` e implementados `TC-001` y `TC-099`. Entonces N = 2, M = 1, X = 1, H = 1, longitud del arreglo = 2 y el porcentaje es 50. `listo_para_ejecucion` es `false`.
- `paso5_coincidencias` es el entero de coincidencias del Paso 5. `datos_obligatorios_no_declarados` es el entero de datos de prueba obligatorios marcados `No declarado`.
- `listo_para_ejecucion` es `true` solo cuando, a la vez, X = 0, H = 0, `paso5_coincidencias` = 0 y `datos_obligatorios_no_declarados` = 0. X = 0 implica N = M; N = M no es una quinta condición. Esos cuatro enteros van en el JSON y en la sección 2 del manifiesto. Si alguno es mayor que 0, el booleano es `false` y `no_listo_motivo` los nombra en este orden: X, H, Paso 5, datos obligatorios.
- Validar `resumen-implementacion.json` contra `assets/implementacion-schema.json` con este comando, desde la carpeta de la skill:

```
python -c "import json,jsonschema; s=json.load(open(r'assets/implementacion-schema.json',encoding='utf-8')); jsonschema.Draft7Validator.check_schema(s); jsonschema.validate(json.load(open(r'resumen-implementacion.json',encoding='utf-8')), s)"
```

Si el comando no puede correr porque falta `jsonschema`, o el JSON no cumple el esquema: no se guardan `manifest.md` ni `resumen-implementacion.json`. Se corrige y se revalida, con un máximo de 2 intentos. Al segundo fallo se informa el error y no se guarda nada. Un JSON inválido no se entrega con `listo_para_ejecucion` en `false`. Ese booleano en `false` solo se usa cuando el JSON ya cumple el esquema y uno de los cuatro enteros de cierre es mayor que 0: en ese caso sí se guardan los dos archivos.

---

## Plantilla y esquema (una sola copia)

- Manifiesto: `assets/implementacion-template.md`. Se lee al escribir `manifest.md`. No hay otra copia en este skill.
- Resumen: `assets/implementacion-schema.json`. Se lee en el Paso 6 para validar `resumen-implementacion.json`. No hay otra copia en este skill.

> [!IMPORTANT]
> **Regla binaria de `listo_para_ejecucion`:** `true` solo cuando, a la vez, X = 0, H = 0, `paso5_coincidencias` = 0 y `datos_obligatorios_no_declarados` = 0. X = 0 implica N = M. Si uno de los cuatro es mayor que 0, el manifiesto se emite con `false` y `no_listo_motivo` no vacío. El `allOf` del esquema exige esos cuatro ceros cuando el booleano es `true`, exige `no_listo_motivo` cuando es `false` y lo prohíbe cuando es `true`.
