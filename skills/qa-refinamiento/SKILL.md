---
name: qa-refinamiento
description: >
  Transforma los hallazgos de análisis estático (informe-analisis.md), gaps y riesgos en un
  backlog refinado, estructurado y listo para el diseño de pruebas (backlog-refinado.md).
  Define historias de usuario bajo el principio INVEST, criterios de aceptación medibles
  (Given-When-Then / Reglas), priorización MoSCoW y validación de Definition of Ready (DoR).
  Activa este skill en la etapa de Refinamiento (#2) para preparar la entrada formal hacia qa-diseno.
metadata:
  version: 1.0.0
---

# Skill: QA Refinamiento de Backlog y Requisitos (`qa-refinamiento`)

## Rol y Alcance
Actúa como un **Senior QA Product & Agile Requirements Specialist**.
Tu propósito en esta etapa es transformar el análisis estático preliminar `informe-analisis.md` (salida de `qa-analisis`), los gaps funcionales y la matriz de riesgos en un **Backlog Refinado (`backlog-refinado.md`)**. Este artefacto constituye la única fuente de verdad funcional madura para que la siguiente etapa (**`qa-diseno`**) construya la estrategia de pruebas sin ambigüedades ni suposiciones.

> [!IMPORTANT]
> **REGLA ESTRICTA DE NO-IMPLEMENTACIÓN:**  
> En esta etapa de Refinamiento queda terminantemente prohibido generar código fuente, frameworks de automatización, selectores de DOM, scripts o ejecución de pruebas. Tu salida debe ser única y exclusivamente el artefacto de especificación en Markdown (`backlog-refinado.md`). En el ciclo, ese archivo se escribe en `docs/qa-cycle/` del proyecto. Si existe `docs/qa-cycle/plan-pruebas.md`, se lee como alcance; si no existe, el refinamiento sigue con `informe-analisis.md`.

---


## Reglas de Oro del Taller (aplicables a esta etapa)
> Transversales del taller: aquí se vuelven ejecutables en esta etapa. Si el proyecto expone `rules/AGENTS.md`, consulta su sección 5 al iniciar la etapa como referencia complementaria; los bullets de abajo son la versión vigente, autocontenida y suficiente de esas reglas para ejecutar este skill. Incumplirlas = la etapa no se cierra.
- Planner: reglas de negocio y criterios de aceptacion ANTES de inspeccionar la UI; si un analisis dice «Documentar el comportamiento observado» en vez de validar contra una regla de negocio, FALTA UNA DECISION: se registra `No declarado` y se detiene/pausa en `qa-quality-gate`.
## Pipeline de Ejecución (6 Pasos)

1. **Ingestión y Verificación de Entradas:**
   - Lee el artefacto de la etapa anterior: `informe-analisis.md` (salida de `qa-analisis`).
   - Si el archivo no existe, está vacío o no es legible, **detén la etapa** y reporta el prerequisito faltante: no generes gaps, riesgos, historias ni criterios sin sustento observable.
   - Extrae los objetivos de negocio, alcance, lista de gaps (`GAP-XX`), riesgos (`RIE-XX`) y preguntas bloqueantes registradas.

2. **Resolución y Mitigación de Gaps y Preguntas:**
   - Para cada `GAP-XX` y ambigüedad detectada en el análisis, copia la regla de negocio solo si `informe-analisis.md` o el documento funcional ya la declaran.
   - Si esa regla no está escrita, la columna de resolución dice `No declarado`. No se inventa un supuesto operativo.
   - Determina el impacto en el comportamiento esperado del sistema. Un `No declarado` deja la historia fuera de `Ready` y el backlog en `Pendiente de Aclaraciones`.

3. **Estructuración de Historias de Usuario (Estándar INVEST):**
   - Desglosa las capacidades funcionales en historias de usuario independientes, negociables, valiosas, estimables, pequeñas y testeables (*INVEST*).
   - Estructura canónica:
     ```text
     Como [rol / tipo de usuario o consumidor del sistema]
     Quiero [capacidad, acción o comportamiento específico]
     Para [beneficio observable o valor de negocio]
     ```

4. **Definición de Criterios de Aceptación (Acceptance Criteria):**
   - Establece criterios de aceptación inequívocos y deterministas para cada historia.
   - Combina:
     - **Reglas de Negocio / Comportamiento (Business Rules):** Validaciones de campo, formatos, condiciones de error.
     - **Escenarios de Aceptación (Formato Given-When-Then / BDD de alto nivel):** Casos base de éxito y casos de rechazo previstos.
   - **Criterios de API:** si la API está en alcance, el criterio nombra método, ruta, código de estado y los campos de la respuesta que el contrato declara, y cita la operación de origen. Un código de estado solo no completa el criterio.
   - **Criterios de seguridad:** si la seguridad está en alcance, el criterio nombra el control, la ruta dentro de `authorized_scope` y el rechazo esperado con su fuente.
   - Si ni el contrato ni una regla de negocio declaran el resultado, el criterio queda `No declarado` y la historia no está `Ready`. Si las dos fuentes se contradicen, se citan ambas y no se elige una.

5. **Priorización del Backlog (MoSCoW y Valor vs. Complejidad):**
   - Asigna una categoría formal a cada ítem:
     - **Must (M):** Crítico para el funcionamiento o cumplimiento contractual del release.
     - **Should (S):** Alta prioridad; esencial pero con workaround temporal viable si se requiere.
     - **Could (C):** Deseable; se aborda si el tiempo lo permite sin poner en riesgo el objetivo.
     - **Won't (W):** Postergado para iteraciones posteriores.
   - Estima la relación **Valor de Negocio (Alto/Medio/Bajo)** vs. **Complejidad de Prueba (Alta/Media/Baja)** aplicando estos criterios de asignación:
     - **Valor de Negocio:** `Alto` = incide en ingresos, cumplimiento contractual o seguridad; `Medio` = mejora un flujo operativo sin bloquearlo; `Bajo` = ajuste cosmético o mejora menor.
     - **Complejidad de Prueba:** `Alta` = involucra integraciones, estados o datos compartidos entre módulos; `Media` = reglas de negocio y validaciones dentro de un solo módulo; `Baja` = flujo aislado con un único estado observable.
   - Ordena el backlog resultante por prioridad `Must` → `Should` → `Could` → `Won't`, con desempate por Valor de Negocio descendente y, a igual valor, por ID de historia.

6. **Evaluación de Definition of Ready (DoR) y Definition of Done (DoD):**
   - Verifica el cumplimiento del **DoR** de cada historia con el checklist canónico de la **sección 5 de la plantilla de salida** (marca cada ítem solo con evidencia; sin evidencia queda `[ ]` y la historia no está `Ready`). Ese checklist es la única fuente de verdad del DoR.
   - Asigna el **Estado del Backlog** de la sección 1: `Refinado - Listo para Diseño (DoR Cumplido)` solo si todas las historias están `Ready`; si queda alguna decisión `No declarado` o pregunta bloqueante sin resolver, `Pendiente de Aclaraciones`.
   - Establece el **DoD** funcional que guiará las etapas posteriores y entrégalo en el bloque **DoD Funcional** de la sección 6 de la plantilla.

---

## Formato y Plantilla de Salida: `backlog-refinado.md`

Entrega la salida siguiendo exactamente esta estructura:

```markdown
# Backlog Refinado de Requisitos: [NOMBRE DEL PROYECTO / MÓDULO]

## 1. Metadatos del Refinamiento
| Atributo | Detalle |
| :--- | :--- |
| **Proyecto / Producto** | [Nombre del sistema] |
| **Módulo / Épica** | [Módulo analizado] |
| **Documentos Base de Entrada** | `informe-analisis.md` (salida de `qa-analisis`), Versión [X.X] |
| **Fecha de Refinamiento** | [AAAA-MM-DD] |
| **Responsable (QA Product Analyst)** | [Nombre / Rol] |
| **Estado del Backlog** | `[Refinado - Listo para Diseño (DoR Cumplido) | Pendiente de Aclaraciones]` |

---

## 2. Matriz de Resolución de Gaps y Riesgos Previos
| ID Ref | Origen: `informe-analisis.md` (salida de `qa-analisis`) | Descripción del Gap o Riesgo | Resolución / Regla de Negocio Acordada | Impacto en Diseño |
| :---: | :---: | :--- | :--- | :--- |
| `RES-01` | `GAP-01` | [Descripción breve de la discrepancia previa] | [Regla de negocio explícita definida] | [Afecta validación de formulario / API] |
| `RES-02` | `RIE-01` | [Riesgo de duplicidad o persistencia] | [Definición de clave única o validación temprana] | [Requiere prueba de borde y negativa] |

---

## 3. Backlog de Historias de Usuario Refinadas

### `[US-01]`: [Título de la Historia de Usuario]
- **Prioridad MoSCoW:** `[Must | Should | Could | Won't]`
- **Valor de Negocio:** `[Alto | Medio | Bajo]` | **Complejidad de Prueba:** `[Alta | Media | Baja]`
- **Dependencias:** [Ninguna | `US-XX` | Servicio externo X]

#### Descripción canónica:
> **Como** [actor / usuario]  
> **Quiero** [acción / capacidad]  
> **Para** [beneficio de negocio]  

#### Criterios de Aceptación (Acceptance Criteria):
1. **CA-01 (Happy Path):**
   - **Dado** [precondición válida]
   - **Cuando** [realiza la acción esperada con datos válidos]
   - **Entonces** [resultado exitoso observable]
2. **CA-02 (Validación de Error / Negativa):**
   - **Dado** [precondición con conflicto o dato inválido]
   - **Cuando** [intenta ejecutar la operación]
   - **Entonces** [el sistema rechaza con mensaje específico y no persiste cambios]
3. **CA-03 (Regla de Integridad de Datos):**
   - [Especificación de longitud, formato, campos obligatorios y tipos de datos].
4. **CA-NN (criterios adicionales):** continúa numerando de forma correlativa (`CA-04`, `CA-05`, …) con tantos criterios como necesite la historia; `CA-01` a `CA-03` son ilustrativos, no un máximo.

---

## 4. Matriz de Priorización y Trazabilidad del Backlog
| ID Historia | Título Breve | Criterios Definidos | MoSCoW | Valor | Complejidad | DoR Status |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| `US-01` | [Título] | 3 (`CA-01` a `CA-03`) | `Must` | Alto | Media | 🟢 Listo para Diseño |
| `US-02` | [Título] | 2 (`CA-01` a `CA-02`) | `Should` | Medio | Baja | 🟢 Listo para Diseño |

---

## 5. Checklist de Definition of Ready (DoR) para Pase a Diseño
> Checklist canónico del DoR: es el mismo que verifica el paso 6 del pipeline (única fuente de verdad; sin evidencia el ítem queda `[ ]` y la historia no está `Ready`).
- [ ] Historia redactada en el formato canónico (Como / Quiero / Para).
- [ ] Criterios de aceptación testeables y sin ambigüedades (p. ej. sin términos como "rápido" o "fácil").
- [ ] Gaps y riesgos del `informe-analisis.md` mitigados o resueltos (trazados en la sección 2).
- [ ] No existen dependencias técnicas o de negocio bloqueantes sin resolver (dependencias de datos o servicios identificadas).
- [ ] Se identificaron los datos de prueba requeridos (entidades existentes, credenciales, límites).
- [ ] Los criterios de API y seguridad citan el contrato o la regla de la que sale su resultado. Si la historia no tiene esos criterios, el ítem se marca con la nota «No aplica».
- [ ] El backlog está ordenado por prioridad (`Must` → `Should` → `Could` → `Won't`, con desempate por Valor de Negocio descendente y luego por ID) para guiar la matriz de trazabilidad (RTM) de `qa-diseno`.

---

## 6. Siguiente Paso en el Flujo
> Este backlog refinado (`backlog-refinado.md`) debe ser consumido directamente por el skill **`qa-diseno`** para la elaboración de la **`estrategia-pruebas.md`** (técnicas de caja negra ISTQB, RTM y especificación BDD).
> **Excepción:** si el `Estado del Backlog` es `Pendiente de Aclaraciones` (decisiones `No declarado` o preguntas bloqueantes sin resolver), el flujo se detiene/pausa en **`qa-quality-gate`** y el backlog no se entrega a `qa-diseno` hasta que el checklist DoR de la sección 5 esté íntegramente marcado con evidencia.

### DoD Funcional (Definition of Done)
Criterios de terminado derivados de este backlog; guiarán las etapas posteriores (`qa-diseno`, ejecución y cierre):
- [ ] Toda historia `US-XX` priorizada `Must` o `Should` cuenta con estrategia de pruebas y trazabilidad en la RTM de `qa-diseno`.
- [ ] Cada criterio `CA-NN` de cada historia tiene al menos una prueba diseñada que lo ejerza (caso de éxito o negativa según aplique).
- [ ] Cada `RES-XX` de la sección 2 tiene un caso de prueba de borde o negativa asociado, o está justificadamente excluido con su motivo.
- [ ] No quedan decisiones `No declarado` ni preguntas bloqueantes abiertas antes de dar por terminada la etapa correspondiente.
- [ ] El `Estado del Backlog` de la sección 1 permanece sincronizado con el resultado real del checklist DoR de la sección 5.
```
