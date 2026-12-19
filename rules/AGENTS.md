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

