# Bloque B. Modificar datos y dar de baja profesores

## Contexto y casos de uso

La administración modifica un registro seleccionado o confirma su baja lógica. Modificar datos no reactiva un registro y darlo de baja no elimina su historial. La máquina de estados representa el ciclo transitorio de actualización en CU-03 o CU-06: edición, validación, guardado, confirmación, corrección, rechazo, cancelación, recuperación tras una consulta fallida y verificación del estado antes de reintentar un guardado no confirmado.

| ID | Caso de uso, secuencia y actividades | Actor |
|---|---|---|
| CU-03 | [Modificar datos del profesor](cu-03-modificar.md) | Administrador escolar |
| CU-04 | [Dar de baja profesor](cu-04-baja.md) | Administrador escolar |

Cada caso enlaza su fuente UML y su imagen, e indica condiciones, resultados y alternativas. Las secuencias separan actor, vista, control, acceso compartido y registro como responsabilidades lógicas propuestas; no fijan una tecnología ni prueban software implementado. Distinguen ausencia de registro de fallo de consulta; CU-03 también representa el fallo al consultar duplicados antes de guardar.

## Estados de una solicitud de actualización

[Fuente UML](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-des-actualizacion.wsd)

![Estados de una solicitud de actualización](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-des-actualizacion.png)

## Reglas vigentes

CU-03 exige un registro activo y verifica duplicados excluyendo el registro editado. CU-04 verifica los impedimentos antes y después de la confirmación. La baja conserva las referencias históricas. Consulta las [reglas vigentes](acuerdos.md#duplicados-y-baja-lógica).

## Fuentes

- [PR #70. Modificación y baja lógica](https://github.com/wichis/26b_is1_proyecto-final/pull/70)
- [Profesores en la base oficial](https://github.com/wichis/26b_is1_proyecto-final/blob/553104011ece92aeeeecfe54298173bfb88e102f/modulos/m3_profesores.md), con los seis casos CU-01–CU-06.
- Modelos propios expresados en [PlantUML](https://plantuml.com/), con fuente e imagen. La validación académica corresponde a la revisión del proyecto.
