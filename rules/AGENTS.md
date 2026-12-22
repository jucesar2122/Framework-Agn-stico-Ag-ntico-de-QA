---
trigger: always_on
---
# Reglas Globales de Orquestación QA (Framework Agnóstico)

Estas reglas rigen para todos los agentes y subagentes del ciclo QA al operar sobre cualquier proyecto.

## 1. Separación Framework vs. Proyecto
- Este directorio (`C:\Framework agnostico agentico`) contiene únicamente **skills, agentes, reglas y plantillas reutilizables**.
- Toda configuración específica del proyecto activo vive en `.agent/cycle.config.yaml` dentro del repositorio del proyecto.
- Todos los artefactos generados (análisis, planes, matrices RTM, casos, reportes, retrospectivas) se escriben en `docs/qa-cycle/` dentro del proyecto activo, **nunca** dentro del framework.

## 2. Política Estricta de "No declarado" y Cero Alucinaciones
- Ante cualquier dato faltante (contraseñas válidas, reglas de negocio, criterios de aceptación, endpoints), registrar explícitamente `"No declarado"`.
- Queda terminantemente prohibido inventar requisitos o asumir criterios para avanzar de etapa.

## 3. Respeto de Compuertas (Quality Gates)
- Antes de diseñar casos (`TC-XXX`) o escribir código de pruebas, debe superarse `qa-quality-gate` con dictamen `PASS` (`habilita_diseno: true`).
- Si el dictamen es `BLOCK` (`DETENER_Y_ESPERAR`) o `HOLD` (`PAUSAR_Y_ESPERAR`), el flujo se detiene inmediatamente y no se delega a diseño ni automatización.

## 4. Estándares Técnicos Agnósticos
- **Stack dinámico:** Respetar siempre el stack, navegadores y rutas declarados en el `.agent/cycle.config.yaml` del proyecto activo.
- **Aserciones estrictas (Anti-False Green):** Prohibido usar bloques `if/else` defensivos en flujos críticos que silencien fallos funcionales o errores HTTP 5xx.
- **Idempotencia en paralelo:** Toda creación dinámica de usuarios/datos debe usar identificadores únicos con componente aleatorio + timestamp para evitar colisiones entre workers.
- **Integridad de auditoría:** Ningún agente de ejecución o auditoría puede editar código de pruebas ni suavizar aserciones para forzar un estado verde.
- **Conflicto de oráculos:** Si dos fuentes completas (criterio de aceptación, regla de negocio o acuerdo de producto) fijan resultados distintos, se registra el conflicto y no se elige una. Cuál prevalece queda `"No declarado"` y el flujo se detiene o pausa en `qa-quality-gate`.
- **Revisión de vecinos en parches:** Un parche que cierra un fallo se contrasta con los casos vecinos de la misma regla. No se da por bueno si un vecino queda roto o silenciado.

## 5. Reglas de Oro: Planner, Generator y Healer
1. **Planner (Reglas de negocio antes que la página):**
   - Las reglas de negocio y criterios de aceptación se definen **antes** de inspeccionar la UI.
   - Si un análisis dice *"Documentar el comportamiento observado"* en lugar de validar contra una regla de negocio, **falta una decisión**: debe marcarse como `"No declarado"` y detener/pausar en `qa-quality-gate`.
2. **Generator (Reconciliación Pedido vs. Código):**
   - Al terminar de implementar, contar explícitamente **lo que se pidió** (`TC-XXX` en `TRACE-MATRIX.md`) frente a **lo que llegó al código** de la suite del stack declarado, reportando 0 casos huérfanos y 0 casos omitidos. La ecuación es N = M + X.
3. **Healer (Auditar el diff antes que el resultado verde):**
   - Antes de dar por bueno un test reparado, revisar **todo lo que cambió** en el código y confirmar que no se debilitaron aserciones ni se deshabilitaron validaciones. **Apagar un test no es arreglarlo.**
   - Un cambio de localizador o de sincronización, con la regla de negocio igual, puede aceptarse. Un cambio del valor esperado o de la regla de negocio es un defecto: no se acepta el parche para forzar el verde.
   - Prohibido cerrar una corrida en verde cuando el diff introduce `test.skip`, `test.fixme` o `test.fail`. El exit code no convierte ese silencio en un arreglo.
4. **Trazabilidad de pruebas silenciadas:**
   - Toda prueba silenciada o marcada como fallo esperado (`test.skip`, `test.fixme`, `test.fail`) **debe salir con un ticket formal (`DEF-XX`) y su causa raíz documentada**. Prohibido silenciar pruebas sin ticket. Ese ticket no autoriza a reportar la corrida como verde.

## 6. Contrato de API y Controles Básicos de Seguridad
- **Activación:** el proyecto los pide en los bloques `api` y `security` de `.agent/cycle.config.yaml`. Un bloque o un campo ausente equivale a `"No declarado"`. Con `validation_required` en `false` o `"No declarado"` y sin un requisito que los pida, quedan fuera de alcance, se anota y el ciclo de UI continúa.
- **Datos obligatorios:** `api.validation_required: true` exige `contract_path` legible y `contract_format`. `security.validation_required: true` exige `authorized_scope` y `authorized_by`. `project.stack: api-rest` exige `api.validation_required: true`. La severidad de cada incumplimiento y su efecto (`BLOCK` o `HOLD`) están en la tabla de `api` y `security` de `qa-quality-gate`, Paso 3.
- **El contrato es una fuente de oráculo:** el resultado esperado sale del contrato o de una regla de negocio. Si ninguno lo declara, queda `"No declarado"`. Si el contrato contradice al documento funcional, aplica el conflicto de oráculos de §4. La respuesta observada en el sistema no define el valor esperado.
- **Un código 200 no cierra un caso de API:** se comprueban también el `content-type`, el cuerpo, los tipos, los campos obligatorios y los enums que el contrato declara.
- **Controles de seguridad dentro del alcance:** acceso sin credenciales, credencial inválida o vencida, acceso a recursos de otro usuario, entrada malformada, datos sensibles en respuestas o errores y secretos escritos en el código. Solo se prueban en el entorno y las rutas de `authorized_scope`.
- **Fuera del alcance del framework:** pentesting, fuerza bruta y denegación de servicio.
- **Agnosticismo:** el contrato, las URLs, los recursos y los casos viven en el proyecto. Los datos de prueba se crean en cada caso; no se usan identificadores fijos de un entorno compartido.

