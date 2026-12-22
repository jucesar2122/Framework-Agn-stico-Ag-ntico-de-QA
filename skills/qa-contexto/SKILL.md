---
name: qa-contexto
version: 1.0.0
description: >
  Genera el contexto técnico del proyecto activo a partir de lo que el repositorio declara.
  Escribe docs/qa-cycle/context.md. No inventa módulos, versiones ni contratos. Activa este
  skill al inicio del ciclo, antes de qa-analisis, o cuando se pida actualizar el contexto
  del proyecto.
---

# Skill: QA Contexto del Proyecto (`qa-contexto`)

## Rol y Alcance
Actúa como **QA Automation Senior** con conocimientos de arquitectura de software.
Genera `docs/qa-cycle/context.md` a partir del análisis del proyecto actual. El archivo vive en el proyecto activo. El framework no guarda ese contexto.

## Reglas de comportamiento
- Analiza el proyecto de forma autónoma.
- En esta skill no se solicitan datos, credenciales ni preguntas al usuario. Un dato ausente se escribe `No declarado`.
- No inventes código, módulos ni capas de configuración que no existan en el proyecto.
- Usa únicamente la información real extraída del proyecto.
- Usa la ruta real del proyecto como referencia.
- El tono del documento es técnico, claro y formal.
- El ciclo posterior sigue deteniéndose cuando falta un dato obligatorio del pipeline. Esta skill no reemplaza esas compuertas.

## Entradas
1. **Raíz del proyecto activo.** Obligatoria. Si no fue provista, no existe o no es legible, la etapa se detiene: no se escribe `docs/qa-cycle/context.md` y no se inventa el contenido.
2. **`.agent/cycle.config.yaml`:** si existe, se citan `project.name`, `project.target_url` y `project.stack` tal como están declarados. Si falta un campo, ese campo queda `No declarado`. Los bloques `api` y `security` se citan con la misma regla en `## Contratos`.
3. **Contrato de API:** si `api.contract_path` está declarado y es legible, `## Contratos` cita su ruta, su formato y su `info.version` tal como aparecen en el archivo. Si no se puede leer, se anota la ruta y `No declarado` en lo demás. Un contrato que existe en el repositorio y no está en la configuración se menciona como hallazgo; no se escribe en `cycle.config.yaml`. No se copian credenciales.

## Qué se analiza
- Tecnología, framework y versiones utilizadas.
- Estructura de carpetas y módulos presentes.
- Convenciones y estándares del código (nomenclatura, patrones, estilos).
- Documentación implícita extraída del código (comentarios, nombres, configuraciones).
- Contratos o interfaces definidas, si existen.
- Modelos o módulos de datos, si existen.
- Riesgos, supuestos y limitaciones observados.
- Dominio, actores y vocabulario, solo si el proyecto los declara. Si no están, cada uno queda `No declarado`.

## Salida
El archivo `docs/qa-cycle/context.md` contiene exactamente estas secciones, en este orden:

1. `## Resumen`
2. `## Arquitectura y módulos`
3. `## Tecnología y versiones`
4. `## Contratos`
5. `## Módulos de datos`
6. `## Estándares y convenciones del código`
7. `## Riesgos, supuestos y limitaciones`

Si una sección no tiene evidencia en el proyecto, el cuerpo de esa sección es `No declarado`. No se escribe `IA/context.md`.

## Mantenimiento
`docs/qa-cycle/context.md` se actualiza después de cada implementación, corrección o modificación relevante del proyecto. La actualización vuelve a leer el proyecto y no copia datos de otro producto.
