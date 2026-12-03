# Propuesta de acuerdos del módulo Profesores

**Estado:** pendiente de validación por los equipos responsables.

La ficha desarrolla los acuerdos pendientes de los bloques [A](bloque_a.md), [B](bloque_b.md) y [C](bloque_c.md). Los identificadores de casos y requisitos son los de la [ficha de Profesores](../m3-profesores.md). Cada propuesta indica quién debe validarla y cómo comprobarla.

## Cuenta y perfil propio

| Tema | Regla propuesta | Quién valida |
|---|---|---|
| Identidad y vínculo | Inicio de sesión identifica la cuenta autenticada mediante una clave interna estable. Profesores conserva el vínculo explícito entre esa clave y el identificador docente. Cada cuenta de profesor apunta como máximo a un registro y cada registro admite como máximo una cuenta vinculada. El administrador escolar verifica el vínculo antes de habilitar el acceso al perfil. | E1 y E3. Confirmar de dónde se obtiene la clave y quién atiende altas y correcciones del vínculo. |
| Acceso al perfil | En CU-05 y CU-06 el sistema resuelve el registro desde la sesión y verifica el rol de Profesor y el estado activo del registro. Una cuenta sin vínculo o un vínculo a un registro inexistente bloquean el acceso y se distinguen para soporte. Cambiar el correo de acceso conserva el vínculo existente. | E1 y E3. Confirmar el comportamiento con una sesión en curso y cuentas con más de un rol. |
| Campos editables | En CU-06 el profesor puede actualizar su teléfono de contacto. Nombre, apellidos y especialidad quedan bajo control administrativo. El identificador interno permanece estable y el estado se modifica mediante su operación correspondiente. E1 y E3 deben confirmar si el correo de la ficha es el mismo correo institucional de acceso y quién lo mantiene. | E1 y E3. Confirmar la lista de campos, la responsabilidad sobre el correo y el formato de teléfono. |

La propuesta toma como base la gestión de sesiones y credenciales de [Inicio de sesión](../m1-inicio-sesion.md), y las reglas de perfil propio de [CU-05](cu-05-perfil.md) y [CU-06](cu-06-actualizar.md).

## Duplicados y baja lógica

| Tema | Regla propuesta | Quién valida |
|---|---|---|
| Identificación de duplicados | En CU-01 y CU-03 se rechaza una coincidencia con el identificador docente o con el correo institucional registrado por otro docente, incluidos registros dados de baja. Se quitan espacios de los extremos del correo y se aplica el mismo criterio de comparación que E1. Al modificar se excluye el registro actual. Si no se puede verificar la unicidad, se detiene el guardado. El nombre y el teléfono sirven para búsqueda o contacto. | E3 y E1. Confirmar la clave institucional, si existe, y cómo se autoriza la reasignación de un correo. |
| Datos del alta | Propuesta inicial: nombre, al menos un apellido y correo institucional obligatorios. El sistema genera el identificador interno. El teléfono se valida cuando se captura. La obligatoriedad de especialidad queda pendiente de confirmar junto con la existencia de un catálogo. | E3. Confirmar obligatoriedad, formatos y longitudes con el registro institucional. |
| Consulta y edición tras la baja | Control Escolar puede localizar y abrir el registro dado de baja mediante un filtro explícito. El registro queda en modo de consulta para CU-02 y fuera de la edición ordinaria de CU-03 y CU-06. Una baja repetida informa el estado actual y conserva el historial. | E3. Confirmar si las correcciones históricas requieren un flujo administrativo separado. |
| Asignaciones vigentes | CU-04 consulta con los módulos responsables si quedan grupos o exámenes vigentes o futuros, o actas y revisiones pendientes. Si hay trabajo por atender o falla la consulta, se conserva el estado activo y se informa a Control Escolar. El equipo propietario resuelve el pendiente conforme a sus reglas. Para confirmar una baja o una nueva asignación, se vuelve a comprobar el estado correspondiente al guardar. Después de la baja se conservan las referencias históricas y se impiden nuevas asignaciones. | E3, E5 y E6. E5 valida grupos y exámenes. E6 valida actas y revisiones pendientes. Consultar a E4 si la oferta de asignaturas también mantiene referencias docentes. |

El criterio de duplicados deriva de RF-02. La baja y la conservación del historial derivan de RF-05 y RNF-05. Las reglas sobre asignaciones requieren revisar [Aulas y grupos](../m8-aulas-grupos.md), [Calendario de exámenes](../m5-calendario-examenes.md), [Calificaciones](../m6-calificaciones.md) y [Asignaturas](../m4-asignaturas.md).

## Escenarios para validar

| Escenario | Resultado esperado si se aprueba la propuesta |
|---|---|
| Un profesor activo cambia su teléfono con una sesión válida. | Se actualiza el teléfono del perfil asociado. |
| La sesión intenta consultar otro registro o cambiar el correo institucional. | Se rechaza la operación sin modificar datos. |
| El correo coincide con el de otro registro, aunque esté dado de baja. | El módulo bloquea el guardado. El correo del propio registro puede conservarse. |
| Se intenta dar de baja a un docente con un grupo, examen o acta pendiente. | Control Escolar recibe el impedimento y el registro conserva su estado. |
| Se da de baja a un docente cuyas asignaciones se resolvieron. | El registro queda dado de baja, se excluye de nuevas asignaciones y sigue visible en la consulta histórica autorizada. |

[Equipos responsables](../../../teams-info.md).
