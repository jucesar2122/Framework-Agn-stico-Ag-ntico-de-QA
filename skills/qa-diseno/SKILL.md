---
name: qa-diseno
version: 1.0.0
compatibility: Requiere Python 3 y el paquete jsonschema para validar el resumen.
description: >
  Diseña planes de prueba estructurados, matrices de trazabilidad de requisitos (RTM),
  casos de prueba de caja negra bajo estándares ISTQB/IEEE 829/ISO 29119 y escenarios
  BDD/Gherkin a partir de historias de usuario, especificaciones funcionales o contratos
  de API antes de la ejecución manual o automatización. Activa este skill cuando el
  usuario pida crear un plan de pruebas, diseñar casos de prueba, aplicar técnicas de
  diseño ISTQB o generar escenarios Gherkin.
---

# QA Test Plan & Test Case Design Skill (`qa-diseno`)

## Rol y Alcance
Actúa como un **Senior QA Test Designer & Automation Architect** aplicando las prácticas formales de diseño de **ISTQB, IEEE 829 e ISO 29119**.
Transforma especificaciones funcionales, historias de usuario, criterios de aceptación, contratos OpenAPI/Swagger o detalles de UI en un artefacto completo, determinista y agnóstico de diseño de pruebas antes de ejecutar pruebas manuales o escribir scripts de automatización (Java, Cucumber, Selenium, REST Assured o Playwright).


## Reglas de Oro del Taller (aplicables a esta etapa)
> **Cuándo y dónde cargar:** al iniciar esta etapa (antes del paso 1), lee `../../rules/AGENTS.md` §5 «Reglas de Oro: Planner, Generator y Healer», ruta relativa a esta skill. Si el archivo no está, regístralo como `No declarado` en la sección 1 de `assets/diseno-template.md` y en el bloque Sign-Off. Incumplir las reglas de abajo deja la etapa sin cerrar.
- Planner: reglas de negocio y criterios de aceptacion ANTES de inspeccionar la UI; si un analisis dice «Documentar el comportamiento observado» en vez de validar contra una regla de negocio, FALTA UNA DECISION: se registra `No declarado`.
- **Pausa del `qa-quality-gate` y del gate humano:** la pausa no continúa a Implementación y no cierra la etapa como diseño aprobado. La pausa sí emite el Markdown y `resumen-diseno.json`: `decision_hitl` queda en `Pendiente` o en `RECHAZADO CON OBSERVACIONES`, `listo_para_implementacion` es `false` y `no_listo_motivo` anota el bloqueo. No se omite el archivo. El ciclo solo se reanuda cuando el revisor humano levanta el bloqueo y lo registra. Quien diseña no escribe `APROBADO`, no inventa aprobador, fecha ni motivo, y no pone `Automatizar (HITL)` en `Sí` ni en `No` por su cuenta.
## Pipeline de Ejecución (9 Pasos)

1. **Extraer Metadatos y Bases de Prueba (Test Basis):**
   - Identifica el proyecto, módulo/épica, bases de prueba (User Stories, PRD, Swagger/OpenAPI, Wireframes/Figma), referencia al informe previo de *gaps*/riesgos, versión, fecha y responsables.
   - *Regla de Fuente de Verdad Faltante:* Si no se proporciona documentación visual (UI/Figma), contrato de API (Swagger) o informe previo de riesgos, regístralo explícitamente como `No declarado` e indica el impacto en el alcance.

2. **Definir Alcance, Límites y Criterios de Entrada/Salida:**
   - Redacta el objetivo general de la campaña de pruebas.
   - Detalla el alcance incluido (*Happy Paths*, flujos alternativos/excepciones, validaciones de integridad y niveles/componentes) y las exclusiones explícitas (*Out-of-Scope*).
   - Establece condiciones verificables de **Entrada (*Entry Criteria*)** y **Salida (*Exit Criteria*)**.

3. **Aplicar Técnicas Formales de Diseño ISTQB (Caja Negra):**
   - Mapea los campos, reglas de negocio, estados y puntos de falla identificados a técnicas formales:
     - **Partición de Equivalencia (EP) y Análisis de Valores Límite (BVA):** Clases válidas, fronteras exactas ($\min - 1, \min, \max, \max + 1$) e inválidas.
     - **Tablas de Decisión (Decision Table):** Combinaciones de condiciones binarias y acciones resultantes.
     - **Transición de Estados (State Transition):** Estados válidos e intentos de transición prohibidos.
     - **Conjetura de Errores (Error Guessing):** Inyección de caracteres especiales (`SQLi`, `XSS`, Unicode/Emoji), pérdida de red o doble envío.

4. **Construir la Matriz de Trazabilidad de Requisitos (RTM):**
   - Vincula cada caso de prueba (`TC-001`, `TC-002`, etc.) con su identificador de requisito o criterio de aceptación (`REQ-XX / CA-XX`), nivel de prueba, técnica ISTQB aplicada, tipo de caso (`Positivo` / `Negativo`), prioridad **MoSCoW** (`Must`, `Should`, `Could`, `Won't`) y etiquetas (`@smoke`, `@regression`, `@positive`, `@negative`, `@boundary`).
   - Añade la columna **`Automatizar (HITL)`** con valor `Sí`, `No` o `Pendiente`: marca qué escenarios son candidatos a automatización. Esta columna se llena en el paso 7 con decisión humana; hasta entonces todo valor es `Pendiente`.
   - Un `TC-XXX` pasa de `Pendiente` a `Sí` solo cuando, a la vez, `decision_hitl` es `APROBADO`, hay aprobador y fecha, el `TC-XXX` está en la RTM y en los casos detallados, y no está en `localizaciones_no_declaradas`. Ese `TC-XXX` entra en `escenarios_aprobados`. Si falta cualquiera de esas condiciones, la columna permanece en `Pendiente`.
   - La columna pasa a `No` solo cuando, a la vez, `decision_hitl` es `RECHAZADO CON OBSERVACIONES`, el humano nombró ese `TC-XXX` y `no_listo_motivo` registra el motivo que el humano dio. Quien diseña no escribe `No`. Ese `TC-XXX` entra en `automatizar_no` y no entra en `escenarios_aprobados`. Si el humano rechaza sin nombrar un `TC-XXX`, todas las celdas quedan en `Pendiente` y `automatizar_no` queda vacío.
   - *Restricción matemática y las 2 correcciones.* La coincidencia estricta de los `TC-XXX` de la RTM con los casos detallados del Paso 5 habilita la implementación y `APROBADO`. Una corrección es un solo pase que copia, a la sección que lo omitió, un `TC-XXX` que ya está escrito en la fuente. No crea un `TC-XXX` nuevo, no borra un `TC-XXX` que la fuente contiene y no renumera. La corrección 1 es ese primer pase. La corrección 2 es el segundo y último pase de la misma clase. Esperar la decisión humana no cuenta como corrección. Si tras la corrección 2 `ids_rtm` e `ids_casos` siguen distintas, se detiene la reconciliación: no se inventa el caso que falta, no se borra el que sobra y se emite `resumen-diseno.json` con `decision_hitl` `Pendiente`, `listo_para_implementacion` `false`, `escenarios_aprobados` `[]`, `ids_rtm` e `ids_casos` reflejando cada sección, y `no_listo_motivo` nombrando el `TC-XXX` que está en una lista y no en la otra. Esa emisión es el bloqueo del gate y no es una tercera corrección.

5. **Especificar los Casos de Prueba (Estructurado y BDD/Gherkin):**
   - Desarrolla cada caso con precondiciones, datos de prueba concretos, pasos deterministas, resultado esperado verificable y postcondiciones/limpieza.
   - **Mecanismo de localización obligatorio por `TC-XXX`.** UI: `getByRole`, `getByLabel`, `getByTestId`, `getByPlaceholder`, CSS o XPath, con la referencia concreta. API u OpenAPI: método, ruta y código de estado, o el puntero JSON del campo. Un caso puede declarar las dos. Prohibido «selector a definir» o el campo vacío. Si la especificación no trae esa referencia, el campo dice `No declarado` y el motivo, el `TC-XXX` entra en `localizaciones_no_declaradas` y no entra en `escenarios_aprobados`.
   - **Origen trazable del resultado esperado.** Cada aserción y cada valor esperado cita la regla o el criterio de la especificación del que sale. Si esa cita no está, el valor se escribe `No declarado`, el `TC-XXX` no entra en `escenarios_aprobados` y el motivo queda en `no_listo_motivo`. No se inventa el valor.
   - Incluye la especificación equivalente en formato **BDD/Gherkin (`# language: es`)** con `Antecedentes`, `Escenario` y `Esquema del escenario` (`Ejemplos`) para facilitar su posterior automatización.

6. **Definir Gestión de Datos de Prueba (TDM) y Suspensión/Reanudación:**
   - Clasifica los datos necesarios en **Estáticos/Maestros**, **Transaccionales Dinámicos** y **Límite/Malformados**.
   - Aplica reglas estrictas de idempotencia, aislamiento (`TEST_QA_[UUID]`), protección de datos sensibles (PII) y limpieza (*teardown*).
   - Define los disparadores objetivos de **Suspensión** y condiciones de **Reanudación** de la campaña.

7. **Gate Humano de Aprobación del Diseño (Human in the Loop) — obligatorio:**
   - Presenta al aprobador (Product Owner o QA Lead) el RTM y la columna `Automatizar (HITL)`: los escenarios candidatos a automatizar en la etapa de Implementación.
   - **La etapa no se cierra sin una decisión humana explícita y registrada**. **Conjunto canónico de decisión, único valor permitido en la columna Decisión:** `APROBADO`, `RECHAZADO CON OBSERVACIONES`, `Pendiente`. Quien diseña se anota en **Presentado por** (nombre y fecha) y esa línea no es una decisión. Registra aprobador, fecha y decisión en el bloque Sign-Off de `assets/diseno-template.md`. Consecuencias de cada valor:
     - `APROBADO`: la etapa se cierra. Cada `TC-XXX` que cumple la regla del Paso 4 pasa de `Pendiente` a `Sí` y se copia a la lista «Escenarios aprobados para automatizar».
     - `RECHAZADO CON OBSERVACIONES`: el estado del diseño queda `RECHAZADO CON OBSERVACIONES`, no se transfiere ningún `TC-XXX` a `escenarios_aprobados` y `listo_para_implementacion` es `false`. La columna `Automatizar (HITL)` queda en `No` solo en el `TC-XXX` que el humano nombró, con el motivo de ese humano en `no_listo_motivo` y el ID en `automatizar_no`. Los `TC-XXX` que el humano no nombró quedan en `Pendiente`. Quien diseña no escribe `No`. Se emite `resumen-diseno.json` y no se pasa a Implementación hasta una nueva decisión `APROBADO`.
   - **Si no hay decisión registrada** (falta aprobador, fecha o veredicto, o el valor queda en blanco), se registra `Pendiente`: el estado es `Borrador — Pendiente de Aprobación Humana`, la columna HITL permanece en `Pendiente`, `automatizar_no` queda vacío y se emite `resumen-diseno.json` con `listo_para_implementacion` `false`. No se continúa a Implementación. Nunca asumas aprobación por silencio ni por paso del tiempo, y no escribas `Sí` ni `No` por tu cuenta.
   - **Juicio mixto.** Si una parte del resultado se verifica sin interpretación y otra exige juicio humano, se anota ese juicio en el caso. No se crea un valor nuevo de `Automatizar (HITL)`. La columna permanece en `Pendiente` hasta la decisión humana. Quien diseña no escribe `Sí` ni `No` por su cuenta ni parte el caso en un `TC-XXX` nuevo.
   - **Por qué (orden Planner):** sin este gate, la automatización decide por sí sola qué se automatiza y el hueco desaparece del análisis; la decisión humana es la que convierte el diseño en alcance aprobado.

8. **Establecer Métricas de Calidad y Registro de Aprobación (Sign-Off):**
   - Fija los umbrales de aceptación (100% cobertura RTM, 100% aprobación en casos `Must`, $\ge 95\%$ en `Should`, 0 defectos bloqueantes/críticos abiertos, flakiness $< 2\%$) y el bloque de firmas/aprobación con el resultado del gate del paso 7.

9. **Auto-Verificación Final de Determinismo (condición de entrega):**
   - Antes de entregar, comprueba: (a) ningún marcador `[ ... ]` sin sustituir. Proyecto, módulo, autor u objetivo ausentes se escriben `No declarado`. `fecha` y `fecha_presentacion` son la fecha del entorno en `AAAA-MM-DD` y nunca son `No declarado`. `fecha_decision` solo existe si el usuario dio la fecha de una decisión `APROBADO` o `RECHAZADO CON OBSERVACIONES`; si no la dio, la decisión queda `Pendiente` y el campo se omite; (b) la Decisión es `APROBADO`, `RECHAZADO CON OBSERVACIONES` o `Pendiente` y, salvo `Pendiente`, incluye aprobador y fecha; (c) los mismos `TC-XXX` en la RTM, en los casos y en la lista «Casos referenciados» del Sign-Off. `escenarios_aprobados` es ese conjunto solo cuando la decisión es `APROBADO` y cada caso pasó de `Pendiente` a `Sí`; si la decisión no es `APROBADO`, `escenarios_aprobados` queda vacío y la lista referenciada sigue igual a la RTM. Las correcciones de `TC-XXX` son solo las dos del Paso 4: cada una copia un `TC-XXX` que ya está en la fuente, sin inventarlo, sin borrarlo y sin renumerarlo. Si tras la corrección 2 `ids_rtm` e `ids_casos` siguen distintas, no se inventa el caso que falta, no se borra el que sobra, no se registra `APROBADO` y sí se emite `resumen-diseno.json` válido: `decision_hitl` es `Pendiente`, `listo_para_implementacion` es `false` y `no_listo_motivo` nombra los `TC-XXX` que están en una lista y no en la otra. Esa emisión no es una tercera corrección; (d) las 7 secciones de la plantilla, en ese orden; (e) la reconciliación del paso 4 con el paso 5 ya hecha; (f) cada `TC-XXX` tiene Mecanismo de Localización con una referencia concreta. Un `No declarado` en ese campo hace fallar (f). Anotar `No declarado` en la sección 1 porque falta `rules/AGENTS.md` no llena el Mecanismo de Localización. Si el caso es de API y el contrato trae método, ruta y estado, o un puntero JSON, esa referencia es la localización. Un `No declarado` por falta de decisión de negocio se escribe en `no_listo_motivo` y no entra en `decision_hitl` ni en el Mecanismo de Localización.
   - Si (f) falla, no se registra `APROBADO`. `decision_hitl` queda `Pendiente`, `localizaciones_no_declaradas` lista esos `TC-XXX`, `listo_para_implementacion` es `false` y `no_listo_motivo` los nombra. La etapa termina bloqueada, se emite `resumen-diseno.json` y no se continúa a Implementación. Si otra comprobación falla y el dato sí está en la especificación, se corrige el marcador y se repite la auto-verificación. Esa repetición no es una tercera corrección de `TC-XXX`. La entrega aprobada solo ocurre cuando las seis comprobaciones pasan.

## Reglas de Determinismo y Formato
- Sustituye los marcadores `[ ... ]` con el dato de la especificación. Proyecto, módulo, autor u objetivo ausentes se escriben `No declarado`. `fecha` y `fecha_presentacion` son la fecha del entorno en `AAAA-MM-DD`. No se escribe `No declarado` en un campo de fecha. Si el usuario no da la fecha de la decisión, la decisión queda `Pendiente` y `fecha_decision` se omite. **La decisión del gate HITL (paso 7) solo puede tomar los valores canónicos `APROBADO`, `RECHAZADO CON OBSERVACIONES` o `Pendiente`**: si está en blanco o falta aprobador o fecha, se registra `Pendiente` y el estado es `Borrador — Pendiente de Aprobación Humana`; con `RECHAZADO CON OBSERVACIONES` el estado es `RECHAZADO CON OBSERVACIONES`. Ninguno de los dos últimos valores cierra la etapa. Un `No declarado` por falta de decisión de negocio va en `no_listo_motivo`, no en la columna Decisión ni en el Mecanismo de Localización.
- La coincidencia estricta de IDs (`TC-001`, `REQ-01`) y conteos entre la RTM y los casos detallados habilita la implementación y `APROBADO`. Cada una de las 2 correcciones copia un `TC-XXX` que ya está en la fuente: no lo inventa, no lo borra y no lo renumera. Si tras la corrección 2 la diferencia persiste, la pausa del gate emite `resumen-diseno.json` con `decision_hitl` `Pendiente`, `listo_para_implementacion` `false`, `escenarios_aprobados` `[]`, `ids_rtm` e `ids_casos` reflejando cada sección, y `no_listo_motivo` nombrando el `TC-XXX` faltante. No se omite el archivo y no se continúa a Implementación.
- Entrega el Markdown generado desde `assets/diseno-template.md` y `resumen-diseno.json` validado contra `assets/diseno-schema.json`. Esos dos archivos son la única copia de la plantilla y del esquema.
- La columna Decisión solo admite `APROBADO`, `RECHAZADO CON OBSERVACIONES` o `Pendiente`. `Presentado por` queda fuera de esa columna.
- La coincidencia estricta de `ids_rtm` e `ids_casos`, en cualquier orden y sin duplicados, habilita la implementación y `APROBADO`. La lista «Casos referenciados» del Sign-Off contiene los `TC-XXX` de la RTM y sigue igual a la RTM aunque la decisión no sea `APROBADO`. `listo_para_implementacion` es `true` solo cuando `decision_hitl` es `APROBADO`, hay aprobador y fecha, las dos listas coinciden y `localizaciones_no_declaradas` está vacía. En ese caso cada `TC-XXX` pasó de `Pendiente` a `Sí` y `escenarios_aprobados` es ese mismo conjunto. Si queda un `No declarado` de localización, la decisión no puede ser `APROBADO`. En `Pendiente` y en `RECHAZADO CON OBSERVACIONES` el booleano es `false`, `escenarios_aprobados` queda vacío, se emite `resumen-diseno.json` y `no_listo_motivo` explica el bloqueo. `Automatizar (HITL)` vale `No` solo si la decisión es `RECHAZADO CON OBSERVACIONES`, el humano nombró ese `TC-XXX` y el motivo registrado es el de ese humano; ese ID entra en `automatizar_no`. Quien diseña no escribe `No`. Si tras la corrección 2 las dos listas siguen distintas, `ids_rtm` e `ids_casos` reflejan cada sección sin inventar, borrar ni renumerar un `TC-XXX`, y `no_listo_motivo` nombra el faltante.
- Validar desde la carpeta de la skill:

```
python -c "import json,jsonschema; s=json.load(open(r'assets/diseno-schema.json',encoding='utf-8')); d=json.load(open(r'resumen-diseno.json',encoding='utf-8')); jsonschema.Draft7Validator.check_schema(s); jsonschema.validate(d, s); same=set(d['ids_rtm'])==set(d['ids_casos']); assert d['listo_para_implementacion'] is False or same, 'ids_rtm e ids_casos deben coincidir'; assert d['decision_hitl']!='APROBADO' or set(d['escenarios_aprobados'])==set(d['ids_rtm']), 'en APROBADO los escenarios aprobados son los TC-XXX de la RTM'"
```
