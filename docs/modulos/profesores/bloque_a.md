# Bloque A. Registrar y consultar profesores

## Contexto y casos de uso

La administración registra datos básicos y consulta profesores por nombre o identificador. Una lista vacía es distinta de un fallo de consulta. El registro nace activo después de un alta confirmada; una baja lógica conserva datos e historial. Consultar o editar no cambia por sí mismo ese estado.

| ID | Caso de uso, secuencia y actividades | Actor |
|---|---|---|
| CU-01 | [Registrar profesor](cu-01-registrar.md) | Administrador escolar |
| CU-02 | [Consultar profesores](cu-02-consultar.md) | Administrador escolar |

Cada caso enlaza su fuente UML y su imagen, e indica condiciones, resultados y alternativas. Las secuencias separan actor, vista, control, acceso compartido y registro como responsabilidades lógicas propuestas; no fijan una tecnología ni prueban software implementado. Muestran los resultados principales y no especifican todos los fallos de infraestructura previos a una modificación.

## Estados de la solicitud de alta

El borrador y la validación forman el estado compuesto En proceso. Antes de guardar se puede cancelar. Si se intenta recargar con datos sin guardar, el módulo pide confirmación y conserva la captura cuando el usuario decide quedarse.

[Fuente UML](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-des-alta.wsd)

![Estados de la solicitud de alta](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-des-alta.png)

## Estados del registro docente

[Fuente UML](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-des-registro.wsd)

![Estados del registro docente](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-des-registro.png)

## Reglas vigentes

CU-01 valida los datos obligatorios y la unicidad del padrón. CU-02 permite al administrador consultar registros dados de baja mediante un filtro explícito. La baja conserva el vínculo de cuenta. Consulta las [reglas vigentes](acuerdos.md#duplicados-y-baja-lógica).

## Fuentes

- [PR #85. Correcciones de registro y consulta](https://github.com/wichis/26b_is1_proyecto-final/pull/85)
- [Profesores en la base oficial](https://github.com/wichis/26b_is1_proyecto-final/blob/553104011ece92aeeeecfe54298173bfb88e102f/modulos/m3_profesores.md), con los seis casos CU-01–CU-06.
- Modelos propios expresados en [PlantUML](https://plantuml.com/), con fuente e imagen. La validación académica corresponde a la revisión del proyecto.
