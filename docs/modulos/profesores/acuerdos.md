# Reglas de integración del módulo Profesores

Esta ficha reúne las reglas documentadas para el perfil docente, la unicidad del padrón y la baja lógica. Los identificadores corresponden a la [ficha de Profesores](../m3-profesores.md).

## Cuenta y perfil propio

| Tema | Regla de integración |
|---|---|
| Identidad y vínculo | Inicio de sesión valida `idSesion` y entrega `idUsuario` y los roles vigentes. El Administrador escolar verifica el alta del vínculo entre la cuenta activa con rol Profesor y el registro docente activo. Profesores conserva y verifica la unicidad del vínculo en ambos extremos. |
| Acceso al perfil | CU-05 y CU-06 resuelven el registro mediante `idUsuario` y verifican en cada operación la sesión, el rol Profesor y el estado activo. Una cuenta sin vínculo, un registro inexistente o una baja impiden el acceso. Un cambio de correo conserva el vínculo. |
| Campos editables | CU-06 permite actualizar el teléfono de contacto. El correo institucional se usa al autenticar y verificar la cuenta durante el alta del vínculo. La edición administrativa del padrón se rige por CU-03. |

Consulta el [contrato de integración en Inicio de sesión](../m1-inicio-sesion.md#integración-con-el-perfil-docente) y las fichas de [CU-05](cu-05-perfil.md) y [CU-06](cu-06-actualizar.md).

## Duplicados y baja lógica

**Reglas de diseño de Profesores.** Los módulos vinculados conservan la responsabilidad sobre sus asignaciones y trámites.

| Regla | Comportamiento |
|---|---|
| Duplicados en CU-01 y CU-03 | Rechazar si otro registro, incluso dado de baja, usa el mismo identificador docente o correo institucional. Para comparar el correo, quitar espacios de los extremos y usar minúsculas. En CU-03 excluir el registro que se está editando. Si falla la consulta de unicidad, detener el guardado. |
| Datos del alta | El módulo genera un identificador interno único e inmutable. Nombre, al menos un apellido y correo institucional son obligatorios. Teléfono y especialidad son opcionales. |
| Baja en CU-04 | El administrador consulta impedimentos en Aulas y grupos, Calendario de exámenes y Calificaciones. Un grupo o examen vigente o futuro, un acta o revisión sin resolver, o una comprobación inconclusa detienen la baja. Se conserva el estado activo y se informa el impedimento. Cada módulo resuelve sus pendientes. |
| Resultado de la baja | Al confirmar, comprobar otra vez los impedimentos. La baja conserva el registro, su vínculo y sus referencias históricas. Bloquea el perfil docente y las nuevas asignaciones. Las asignaciones vuelven a comprobar que el profesor esté activo al guardar. Una baja repetida informa el estado existente. |
| Consulta posterior | El administrador puede consultar registros dados de baja con un filtro explícito. CU-03 y CU-06 solo permiten editar registros activos. |

## Escenarios para validar

| Escenario | Resultado esperado |
|---|---|
| Un profesor activo cambia su teléfono con una sesión válida. | Se actualiza el teléfono del perfil asociado. |
| La sesión intenta consultar otro registro o cambiar el correo institucional. | Se rechaza la operación sin modificar datos. |
| El correo coincide con el de otro registro, aunque esté dado de baja. | El módulo bloquea el guardado. El correo del propio registro puede conservarse. |
| Se intenta dar de baja a un docente con un grupo, examen o acta pendiente. | Control Escolar recibe el impedimento y el registro conserva su estado. |
| Se da de baja a un docente cuyas asignaciones se resolvieron. | El registro queda dado de baja, se excluye de nuevas asignaciones y sigue visible en la consulta histórica autorizada. |

[Equipos responsables](../../../teams-info.md).
