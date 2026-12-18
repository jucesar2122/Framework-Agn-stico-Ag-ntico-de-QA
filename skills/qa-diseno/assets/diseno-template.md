# Plan de Pruebas y Especificación de Pruebas: [NOMBRE DEL PROYECTO / MÓDULO / ÉPICA]

## 1. Metadatos y Control del Documento
| Atributo | Detalle |
| :--- | :--- |
| **Identificador del Documento** | `TP-[COD_PROYECTO]-[MODULO]-V1.0` |
| **Nombre del Proyecto / Producto** | [Nombre del sistema] |
| **Módulo / Funcionalidad / Épica** | [Módulo o feature] |
| **Bases de Prueba (Test Basis)** | [User Stories / PRD / Swagger / `No declarado`] |
| **Informe de Gaps y Riesgos Previo** | [Referencia o `No declarado`] |
| **Reglas transversales (`rules/AGENTS.md`)** | [Cargadas / `No declarado`] |
| **Versión / Estado** | `APROBADO` / `RECHAZADO CON OBSERVACIONES` / `Borrador — Pendiente de Aprobación Humana` |
| **Fecha de Diseño** | [AAAA-MM-DD] |
| **Autor (QA Engineer)** | [Nombre] |

## 2. Alcance, Objetivos y Límites de la Prueba
### 2.1. Objetivo General de la Campaña
> [Objetivo conciso de calidad y mitigación de riesgos].

### 2.2. Alcance Incluido (In-Scope)
- [ ] **Flujos Principales (Happy Paths):** [Detalle]
- [ ] **Flujos Alternativos y Excepciones:** [Detalle]
- [ ] **Validaciones de Integridad y Datos:** [Detalle]
- [ ] **Niveles / Componentes Cubiertos:** [Detalle]

### 2.3. Exclusiones Explícitas (Out-of-Scope)
- [ ] **Funcionalidades / Flujos Excluidos:** [Detalle]
- [ ] **Tipos de Prueba Fuera de Alcance:** [Detalle]

### 2.4. Criterios de Entrada y Criterios de Salida (Entry & Exit Criteria)
| Criterio | Condiciones Requeridas |
| :--- | :--- |
| **Criterios de Entrada** | 1. Bases de prueba revisadas.<br>2. Casos de prueba trazados y aprobados.<br>3. Entorno de QA disponible y Smoke Test superado.<br>4. Datos de prueba aislados listos. |
| **Criterios de Salida** | 1. 100% de casos `Must` en estado `Passed`.<br>2. Mínimo 95% de casos `Should` en estado `Passed`.<br>3. 0 defectos Bloqueantes o Críticos abiertos.<br>4. 100% de trazabilidad en RTM. |

## 3. Estrategia y Técnicas Formales de Diseño de Pruebas (ISTQB)
### 3.1. Pirámide y Niveles de Prueba
| Nivel de Prueba | Tipo de Prueba | Objeto de Prueba | Enfoque de Validación |
| :--- | :--- | :--- | :--- |
| [Nivel] | [Tipo] | [Componente/Endpoint/UI] | [Validación] |

### 3.2. Técnicas de Diseño de Caja Negra Aplicadas
| Elemento / Campo / Regla | Técnica Formal ISTQB | Clases de Equivalencia / Fronteras / Reglas Diseñadas |
| :--- | :--- | :--- |
| [Elemento] | [EP + BVA / Decision Table / State Transition / Error Guessing] | **Válidas:** [...]<br>**Fronteras:** [...]<br>**Inválidas:** [...] |

## 4. Matriz de Trazabilidad de Requisitos y Cobertura (RTM)
| ID Caso | ID Req / CA | Título / Objetivo del Caso | Nivel | Técnica ISTQB | Tipo | Prioridad (MoSCoW) | Etiquetas | Automatizar (HITL) |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `TC-001` | `[REQ-01 / CA-01]` | [Título] | `[Nivel]` | `[Técnica]` | `Positivo` | `Must` | `@smoke @positive` | `Pendiente` |

`Automatizar (HITL)` queda en `Pendiente` hasta el gate. Pasa a `Sí` solo con decisión humana `APROBADO` y las condiciones del Paso 4. Pasa a `No` solo si la decisión es `RECHAZADO CON OBSERVACIONES`, el humano nombró ese `TC-XXX` y el motivo registrado es el de ese humano. Quien diseña no escribe `Sí` ni `No`.

## 5. Especificación de Casos de Prueba
### 5.1. Formato Estándar Estructurado
#### `[TC-001]`: [Título Descriptivo]
- **Objetivo:** [Qué se comprueba]
- **Precondiciones:** [Estado y datos previos]
- **Datos de Prueba:** [Valores concretos]
- **Mecanismo de Localización:** UI: `getByRole` / `getByLabel` / `getByPlaceholder` / `getByTestId` / CSS / XPath, con la referencia exacta. API: método, ruta y código de estado, o puntero JSON. Si la especificación no lo trae: `No declarado` y el motivo. Ese caso no se aprueba.
- **Pasos de Ejecución:**
  1. [Paso 1]
  2. [Paso 2]
- **Resultado Esperado:** [Respuesta exacta y verificable]
- **Postcondiciones / Limpieza:** [Restauración de estado]

### 5.2. Formato BDD (Gherkin)
```gherkin
# language: es
@[modulo] @[nivel]
Característica: [Nombre de la Característica]
  Como [actor]
  Quiero [acción]
  Para [beneficio de negocio]

  Antecedentes:
    Dado [precondición global]

  @smoke @positive @must
  Escenario: TC-001 - [Título del escenario]
    Dado [contexto]
    Cuando [acción]
    Entonces [resultado esperado]
```

## 6. Gestión de Datos de Prueba (TDM) y Criterios de Suspensión/Reanudación
### 6.1. Estrategia de Datos de Prueba
| Categoría de Dato | Propósito | Provisión | Ciclo de Vida / Limpieza |
| :--- | :--- | :--- | :--- |
| **Estáticos / Maestros** | [Propósito] | [Semillas / Catálogo] | Solo lectura |
| **Transaccionales Dinámicos** | [Propósito] | Sintético (`TEST_QA_[UUID]`) | Eliminación / Teardown tras ejecución |
| **Límite / Malformados** | [Propósito] | Payloads / Strings de prueba | Sin persistencia |

### 6.2. Suspensión y Reanudación
- **Suspensión:** Caída de entorno (disponibilidad < 95%), defecto bloqueante en componente crítico (> 30% casos bloqueados), corrupción de datos o versión desplegada desalineada.
- **Reanudación:** Confirmación formal de fix, Smoke Test de sanidad aprobado y datos de prueba restablecidos.

## 7. Criterios de Calidad, Métricas y Registro de Aprobaciones (Sign-Off)
| Dimensión de Calidad | Umbral Requerido |
| :--- | :--- |
| **Cobertura de Requisitos (RTM)** | 100% de criterios de aceptación cubiertos |
| **Éxito Casos `Must`** | 100% `PASSED` |
| **Éxito Casos `Should`** | >= 95% `PASSED` |
| **Defectos Críticos / Bloqueantes** | 0 abiertos |
| **Estabilidad (Flakiness)** | < 2% |

### Gate Humano de Aprobación (Human in the Loop)
**Presentado por:** [Nombre del QA Engineer] el [AAAA-MM-DD]. Este dato no es una decisión del gate.

**Decisión del gate HITL (único conjunto permitido en la columna Decisión):** `APROBADO` | `RECHAZADO CON OBSERVACIONES` | `Pendiente`

**Estado del diseño:** `APROBADO` | `RECHAZADO CON OBSERVACIONES` | `Borrador — Pendiente de Aprobación Humana` (este último cuando la decisión es `Pendiente`)

| Rol que decide | Nombre | Decisión | Fecha |
| :--- | :--- | :--- | :--- |
| **QA Lead / Product Owner** | [Nombre] | `Pendiente` | [AAAA-MM-DD] |

**Casos referenciados:** [`TC-XXX`, ...] — los mismos `TC-XXX` que la RTM y que `ids_rtm`. Esta lista sigue igual a la RTM aunque la decisión no sea `APROBADO`.

**Escenarios aprobados para automatizar (HITL):** [`TC-XXX`, ...] — solo los que pasaron de `Pendiente` a `Sí`. Si la decisión no es `APROBADO`, esta lista queda vacía y la de casos referenciados conserva los `TC-XXX` de la RTM.

**Localizaciones no declaradas:** [`TC-XXX` o ninguno]. Es la lista `localizaciones_no_declaradas`. Si tiene algún `TC-XXX`, la decisión no es `APROBADO` y la etapa no cierra.

**Reglas transversales en el Sign-Off:** [Cargadas / `No declarado`]. El `No declarado` de `rules/AGENTS.md` se anota aquí y en la sección 1. No se copia al Mecanismo de Localización.

> **Condición de parada:** solo la decisión `APROBADO` con aprobador y fecha cierra la etapa. `RECHAZADO CON OBSERVACIONES` deja el estado en `RECHAZADO CON OBSERVACIONES` y no transfiere `TC-XXX` a escenarios aprobados. La columna `Automatizar (HITL)` vale `No` solo en el `TC-XXX` que el humano nombró, con su motivo; el resto queda en `Pendiente`. `Pendiente` deja el estado en `Borrador — Pendiente de Aprobación Humana` y todas las celdas en `Pendiente`. En ambos bloqueos se emite `resumen-diseno.json` y no se pasa a Implementación hasta un nuevo `APROBADO`.
