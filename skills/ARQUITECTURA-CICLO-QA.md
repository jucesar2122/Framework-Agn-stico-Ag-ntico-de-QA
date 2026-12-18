# Arquitectura del ciclo de QA configurable

> Versión simplificada. Solo describe el ciclo de QA y los skills que lo componen. No incluye el motor de análisis multiagente ni los skills transversales.

---

## 1\. Idea central

El ciclo se construye con tres piezas:

1. **Un orquestador delgado** que lee una configuración, arma el pipeline y delega.  
2. **Diez skills** (`skills/qa-*`): nueve fases con contrato de entrada/salida, una por etapa, más la compuerta `qa-quality-gate`.  
3. **Un archivo de configuración** que define qué fases corren, en qué orden, dónde están los gates y con qué modalidad se ejecuta.

```mermaid
flowchart LR
    CFG["Configuración del ciclo"] --> O["Orquestador"]
    O --> P["Pipeline de fases"]
    P --> S1["Análisis"]
    P --> S2["Planificación"]
    P --> S3["Refinamiento"]
    P --> G0{"Quality-gate"}
    P --> G1{"Gate del plan"}
    P --> S4["Diseño"]
    P --> G2{"Gate de la estrategia"}
    P --> S5["Implementación"]
    P --> S6["Ejecución"]
    P --> S7["Reporte"]
    P --> S8["Retro"]
    P --> S9["Mantenimiento"]
    O --> ST["Estado del ciclo"]
    S1 & S2 & S3 & S4 & S5 & S6 & S7 & S8 & S9 --> ST
```

&nbsp;

La configuración no cambia los skills: cambia **cómo se compone el ciclo**. Los skills siguen siendo piezas reutilizables y agnósticas del proyecto.

---

## 2\. Skills del ciclo

Hay diez skills (las carpetas `skills/qa-*`): nueve fases del ciclo más la compuerta `qa-quality-gate`; el orquestador es el agente que las coordina.

| Skill | Rol | Entrada | Salida |
| :---- | :---- | :---- | :---- |
| **Orquestador** | Lee la configuración, arma el pipeline, delega, aplica los gates y mantiene el estado | Configuración \+ estado | Delegación y registro |
| **Análisis** | Extrae requisitos, riesgos y evidencia | Requisitos y entradas del proyecto | Análisis etiquetado |
| **Planificación** | Define alcance, enfoque, estimación, recursos, calendario, dependencias y criterios de entrada/salida | Análisis | Plan de pruebas |
| **Refinamiento** | Escribe criterios de aceptación y prioriza riesgos | Plan de pruebas | Backlog refinado |
| **Quality-gate** | Compuerta pre-diseño: evalúa con reglas fijas si las entradas habilitan el diseño (`PASS`, `HOLD`, `BLOCK`) | Backlog y plan refinados | Dictamen `PASS` / `HOLD` / `BLOCK` |
| **Diseño** | Define estrategia, escenarios y datos de prueba | Backlog refinado aprobado | Estrategia de pruebas |
| **Implementación** | Genera el código de automatización | Estrategia aprobada | Código externo y manifiesto |
| **Ejecución** | Corre la suite o ingiere resultados manuales | Manifiesto o archivo del usuario | Resultados por corrida |
| **Reporte** | Consolida resultados y arma el entregable | Resultados | Reporte y dashboard |
| **Retro** | Cierra con lecciones y memoria | Todo el ciclo | Lecciones y recomendaciones |
| **Mantenimiento** | Estabiliza localizadores, poda pruebas y combate flakiness sin debilitar aserciones | Lecciones y recomendaciones | Suite estabilizada y ciclo cerrado |

**Regla de relación:** cada fase consume el artefacto aprobado de la anterior. Ninguna fase conoce el estado global; el orquestador es el único que sabe dónde está el ciclo.

> **Nota sobre Planificación.** Se incorpora como fase explícita entre Análisis y Refinamiento para que el alcance y el esfuerzo de la prueba tengan un artefacto propio (`plan-pruebas.md`) y un criterio de aprobación claro. Su skill es `qa-planificacion` (nuevo) o el que declare la configuración; debe respetar el mismo contrato de entrada/salida. Si su gate devuelve `reanalizar`, el ciclo vuelve a Análisis; si devuelve `refinar`, vuelve a Refinamiento.

---

## 3\. Configuración del ciclo

> **Contrato propuesto.** Hoy el ciclo se compone por skills y estado; este archivo formaliza esa composición para volverla declarativa. No requiere cambiar los skills: solo da al orquestador una fuente explícita de qué fases correr.

La configuración es un archivo único, versionado o local según el proyecto. El orquestador la lee al inicio de cada turno.

```yaml
version: 1

project:
  name: mi-proyecto
  path: /ruta/al/proyecto

# Pipeline: fases y compuerta habilitadas, en su orden.
pipeline:
  - id: analisis
    skill: qa-analisis
    enabled: true
    required: true
  - id: planificacion
    skill: qa-planificacion
    enabled: true
    required: true
  - id: refinamiento
    skill: qa-refinamiento
    enabled: true
    required: true
  - id: quality_gate
    skill: qa-quality-gate
    enabled: true
    required: true
  - id: diseno
    skill: qa-diseno
    enabled: true
    required: true
  - id: implementacion
    skill: qa-implementacion
    enabled: true
    required: false
  - id: ejecucion
    skill: qa-ejecucion
    enabled: true
    required: true
  - id: reporte
    skill: qa-reporte
    enabled: true
    required: true
  - id: retro
    skill: qa-retro
    enabled: true
    required: false
  - id: mantenimiento
    skill: qa-mantenimiento
    enabled: true
    required: false

# Puntos de aprobación humana.
gates:
  - id: gate-plan
    after: refinamiento
    before: diseno
    approver: human        # no configurable: siempre humano
    decision: [aprobar, reanalizar, refinar]
  - id: gate-estrategia
    after: diseno
    before: implementacion
    approver: human
    modality: ask          # ask | automatizado | mixto | manual

# Comportamiento del ciclo.
execution:
  on_missing_input: ask    # ask | stop
  on_phase_error: stop     # stop | report
  allow_skip_with_reason: true
  reopen_requires_confirmation: true

# Rutas y artefactos.
artifacts:
  root: docs/qa-cycle
  state: state.md
  projection: state.yaml
  trace_matrix: TRACE-MATRIX.md
  journal: _journal.json

# Nivel de modelo sugerido por fase.
models:
  analisis: economico
  planificacion: medio
  refinamiento: medio
  quality_gate: economico
  diseno: alto
  implementacion: alto
  ejecucion: economico
  reporte: medio
  retro: medio
  mantenimiento: medio

# Extensiones opcionales del ciclo.
plugins:
  enabled: []
```

&nbsp;

### Qué se puede configurar

| Opción | Efecto | Límite |
| :---- | :---- | :---- |
| **Fases habilitadas** | Activa o desactiva etapas del pipeline | Una fase deshabilitada debe declarar motivo |
| **Orden del pipeline** | Cambia la secuencia de ejecución | No se puede mover una fase antes de su dependencia |
| **Obligatoriedad** | Marca fases requeridas o accesorias | Una fase requerida no se salta sin decisión humana |
| **Cantidad y ubicación de gates** | Define cuántos checkpoints hay y entre qué fases se aprueba | Debe existir al menos uno antes de implementar; ningún gate se elimina ni se autoaprueba |
| **Modalidad** | Automatizada, mixta o manual | La modalidad final la confirma el humano |
| **Skill por fase** | Sustituye la implementación de una fase | El skill sustituto debe respetar el mismo contrato |
| **Rutas y plantillas** | Cambia dónde viven estado y artefactos | El estado sigue siendo la fuente de verdad |
| **Nivel de modelo** | Ajusta costo por fase | El escalamiento lo decide el usuario |
| **Plugins** | Agrega capacidades opcionales | No alteran el orden base ni los gates |

### Qué no se puede configurar

- **Los gates humanos.** Pueden cambiar de posición o sumarse, pero no desaparecer.  
- **La aprobación automática.** Ningún modo aprueba por el humano.  
- **La trazabilidad.** Los identificadores se asignan una vez y no se reutilizan.  
- **La separación framework/proyecto.** Los artefactos se escriben en el proyecto, no en el framework.  
- **La frontera de datos.** Ningún dato de cliente se versiona.  
- **El contrato de los skills.** Un skill sustituido debe declarar entradas, salidas y validaciones.

---

## 4\. Cómo usa la configuración el orquestador

```mermaid
flowchart TD
    A["Inicio"] --> B["Leer configuración"]
    B --> C{"¿Configuración válida?"}
    C -->|"no"| D["Detenerse y reportar el error"]
    C -->|"sí"| E["Resolver proyecto y leer estado"]
    E --> F["Construir pipeline con fases habilitadas"]
    F --> G{"¿Siguiente paso?"}
    G -->|"fase"| H["Delegar al skill configurado"]
    G -->|"gate"| I["Presentar checklist y pedir aprobación"]
    G -->|"fin"| J["Cerrar ciclo"]
    H --> K["Verificar salida y actualizar estado"]
    I -->|"aprobado"| H
    I -->|"rechazado"| L["Volver a la fase anterior"]
    K --> G
    L --> G
```

&nbsp;

**Validaciones antes de ejecutar**

1. Toda fase habilitada tiene un skill asociado.  
2. El orden respeta las dependencias declaradas.  
3. Cada gate está ubicado entre dos fases existentes y hay al menos uno antes de implementar.  
4. Las rutas de artefactos son escribibles.  
5. La modalidad es compatible con las fases habilitadas.

Si una validación falla, el orquestador no improvisa: detiene el ciclo y reporta qué corregir.

---

## 5\. Perfiles predefinidos

La misma arquitectura se reutiliza cambiando solo la configuración.

| Perfil | Fases habilitadas | Gates | Uso típico |
| :---- | :---- | :---- | :---- |
| **Estándar** | Las 9 fases | Plan → Diseño y Diseño → Implementación | Proyecto con automatización |
| **Manual** | Análisis, Planificación, Refinamiento, Diseño, Ejecución, Reporte, Retro | Plan → Diseño y Diseño → Ejecución | El equipo ejecuta a mano |
| **Express** | Análisis, Planificación, Refinamiento, Diseño, Ejecución, Reporte | Plan → Diseño | Cambios pequeños o urgentes |
| **Auditoría** | Las 9 fases, con pausa obligatoria en cada una | Plan → Diseño, Diseño → Implementación \+ revisión por fase | Proyectos regulados |
| **Solo diagnóstico** | Análisis, Planificación, Reporte | Plan → Reporte | Evaluación inicial de un proyecto |

Los perfiles no son código: son combinaciones del mismo archivo de configuración.

---

## 6\. Estado y artefactos

| Elemento | Función |
| :---- | :---- |
| **Estado Markdown** | Fuente de verdad humana: fase actual, gates y reaperturas |
| **Proyección YAML** | Lectura por máquina del estado y la trazabilidad |
| **Matriz de trazabilidad** | Cadena requisito → regla → riesgo → escenario → caso → automatización → ejecución → evidencia → defecto |
| **Journal** | Registro de corridas para auditar y reanudar |
| **Memoria del proyecto** | Contexto de trabajo entre sesiones |

La configuración define **dónde** viven estos elementos, no **qué significan**.

---

## 7\. Ejemplo de recorrido

Con el perfil **estándar**:

1. El orquestador lee la configuración y detecta las nueve fases, la compuerta `qa-quality-gate` y los 2 gates habilitados.  
2. Resuelve el proyecto activo y lee el estado.  
3. Delega Análisis; se producen requisitos, riesgos y evidencia.  
4. Delega Planificación; se produce el plan de pruebas con alcance, enfoque, estimación, recursos, calendario y dependencias.  
5. Delega Refinamiento; se escribe el backlog con criterios y prioridades.  
6. El orquestador aplica `qa-quality-gate`: si `BLOCK` o `HOLD` detiene el ciclo; solo `PASS` habilita el diseño.  
7. El orquestador aplica el gate del plan: el humano decide aprobar, reanalizar o refinar antes de diseñar.  
8. Delega Diseño; se produce la estrategia de pruebas.  
9. El orquestador aplica el gate de la estrategia: presenta el checklist y pide aprobación con modalidad.  
10. Si se aprueba con modalidad automatizada, delega Implementación y luego Ejecución.  
11. Si se aprueba con modalidad manual, salta Implementación y delega Ejecución en modo manual.  
12. Reporte consolida y Retro cierra con lecciones.

Con el perfil **express** se omiten Implementación y Retro: el ciclo corre de Diseño a Ejecución y el gate del plan queda como único control previo al diseño. Con el perfil **manual**, el paso 10 no existe: el pipeline simplemente no incluye Implementación.

---

## 8\. Reglas para mantenerlo configurable

1. **Un skill, un contrato.** Si se sustituye un skill, debe respetar la misma entrada, salida y validación.  
2. **La configuración no contiene lógica.** Solo declara fases, rutas, gates y políticas.  
3. **El orquestador no interpreta reglas de negocio.** Solo compone y delega.  
4. **Cada fase es independiente.** No debe leer el estado global ni a las demás fases.  
5. **Los cambios de pipeline se registran.** Una fase deshabilitada o un salto debe quedar con motivo.  
6. **La configuración se valida antes de correr.** Un pipeline inválido no arranca.  
7. **Los perfiles son datos, no código.** Se agregan o combinan sin tocar los skills.

---

## 9\. Resumen

- **10 skills**: 1 orquestador \+ 9 fases, incluida Planificación.  
- **1 archivo de configuración** que define el pipeline, los gates, las rutas y el costo.  
- **1 estado** que refleja lo que realmente pasó.  
- **1 regla irrenunciable**: el humano aprueba; el orquestador solo ordena, delega y registra.

La configurabilidad está en **qué fases corren y cómo se encadenan**, no en relajar las garantías del ciclo.