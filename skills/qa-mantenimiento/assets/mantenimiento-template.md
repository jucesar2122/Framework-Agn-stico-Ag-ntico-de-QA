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
