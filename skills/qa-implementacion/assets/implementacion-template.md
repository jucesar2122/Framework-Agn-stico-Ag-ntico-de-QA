# Manifiesto de Implementación de Automatización: [PROYECTO / MÓDULO]

## 1. Metadatos de la Implementación

| Atributo | Detalle |
| :--- | :--- |
| **Proyecto** | [Nombre del Proyecto] |
| **Módulo Automatizado** | [Nombre del Módulo / Épica] |
| **Stack Tecnológico** | [Playwright + TypeScript / Selenium + Java / Cypress + JS / REST Assured] |
| **Origen del stack** | `entrada` / `repositorio` |
| **Fecha de Implementación** | [AAAA-MM-DD] |
| **Ingeniero QA Automation** | Senior QA Automation Architect |
| **Fuente de Diseño (RTM)** | [Ruta al documento de casos de prueba] |
| **Modo de Ejecución Objetivo** | [Paralelo / Headless / Multi-browser] |

El origen `entrada` significa que el stack vino de `cycle.config.yaml` o de la solicitud. El origen `repositorio` significa que el Paso 1 encontró una sola señal. No existe un tercer valor: si no hay entrada ni señal, la etapa se detiene y este manifiesto no se emite.

---

## 2. Cobertura de Trazabilidad RTM (Casos Implementados)

N, M, X y H son enteros. M cuenta solo los casos con cobertura en la RTM. Los huérfanos no entran en M. Siempre se cumple N = M + X, y la cantidad de filas de casos es M + H.

| N pedidos | M entregados | X faltantes | Huérfanos |
| :---: | :---: | :---: | :---: |
| [N] | [M] | [X] | [H] |

`porcentaje_cobertura_rtm` = redondeo half-up a 2 decimales de (M / N) × 100.

El cierre es `true` solo cuando X, H, las coincidencias del Paso 5 y los datos obligatorios en `No declarado` son 0 a la vez. X = 0 implica N = M. Si uno de esos cuatro enteros es mayor que 0, el manifiesto se emite igual, con `false` y el motivo en este orden: X, H, Paso 5, datos obligatorios.

| Cierre | Valor |
| :--- | :--- |
| **Coincidencias del Paso 5** | [entero] |
| **Datos de prueba obligatorios en No declarado** | [entero] |
| **Listo para ejecución** | `true` / `false` |
| **Motivo** | [texto si es false; se omite si es true] |

| ID Caso | Nombre del Caso | Archivo de Prueba (Spec) | Page Objects / Clients Usados | Estado |
| :---: | :--- | :--- | :--- | :---: |
| `TC-001` | [Nombre del caso] | `tests/e2e/[modulo].spec.ts` | `LoginPage`, `CatalogPage` | Implementado |

IDs pedidos no entregados (X): [`TC-XXX` o ninguno].
IDs entregados que no están en la RTM (huérfanos): [`TC-XXX` o ninguno].

---

## 3. Inventario de Componentes y Archivos Creados

### 3.1. Clases de Abstracción (Page Objects / Clientes API)
- `src/pages/[nombre].page.ts`: Encapsula componentes y acciones de [interfaz].
- `src/api/[nombre].client.ts`: Métodos de interacción con endpoints [API].

### 3.2. Suites de Pruebas (Test Specs)
- `tests/[categoria]/[nombre].spec.ts`: Implementa casos `TC-001` a `TC-00X`.

### 3.3. Fixtures y Soporte
- `src/fixtures/test.fixture.ts`: Inyección de dependencias y aislamiento de contexto. Si el repositorio ya usa `support/` y no tiene `fixtures/`, la ruta real es `support/`.

---

## 4. Validación Anti-Flakiness y Buenas Prácticas

- [ ] Sin pausas estáticas (`Thread.sleep`, `wait(ms)`, `sleep(`).
- [ ] Sin XPath absoluto (`/html/body`) ni clases dinámicas ofuscadas (`css-` + hash).
- [ ] Sin credenciales ni URLs base en duro.
- [ ] Selectores semánticos y resilientes (`getByRole`, `getByLabel`, `data-testid`).
- [ ] Pruebas independientes y ejecutables en paralelo.
- [ ] Datos parametrizados mediante variables de entorno y generadores sintéticos.
