# CU-04. Dar de baja profesor

| Elemento | Definición del modelo propuesto |
|---|---|
| Actor | Administrador escolar. |
| Requisitos de origen | RF-05, RF-08 y RNF-05 del módulo oficial. |
| Antes de comenzar | Sesión identificada, profesor seleccionado. La confirmación se solicita después de verificar impedimentos. |
| Resultado | Registro marcado con baja lógica e historial conservado; una repetición no borra datos. |
| Alternativas representadas | Permiso insuficiente; fallo de lectura; registro inexistente; baja ya aplicada, impedimento, verificación inconclusa, cancelación y fallo de actualización. |

## Secuencia

El actor solicita la baja desde la vista del módulo. Tras revisar impedimentos en Aulas, Calendario y Calificaciones se solicita confirmación. Al confirmar se vuelven a comprobar los tres módulos antes de guardar. El control comprueba identidad y permiso antes de consultar el registro. La secuencia distingue fallo de lectura de registro inexistente y separa una baja ya aplicada de una baja nueva. La actualización es lógica: conserva el registro y sus referencias históricas, sin borrado físico. Las líneas de vida representan responsabilidades lógicas propuestas, no tecnologías o servicios ya implementados.

[Fuente UML](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dse-cu04.wsd)

![CU-04: secuencia para dar de baja profesor](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dse-cu04.png)

## Actividades

El flujo separa la solicitud del actor y las acciones del módulo. Cada rombo formula una condición con salidas identificadas. Distingue fallo de consulta de registro inexistente; si la baja ya está aplicada, informa el estado sin borrar datos. Un impedimento o una verificación inconclusa conserva el estado activo. Si falla la actualización, no se muestra la baja como confirmada.

[Fuente UML](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dac-cu04.wsd)

![CU-04: actividades para dar de baja profesor](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dac-cu04.png)

## Acuerdos que afectan este caso

El administrador comprueba asignaciones y trámites antes de confirmar la baja. Si existe un impedimento o falla la comprobación, se conserva el estado activo. Consulta las [reglas de duplicados y baja lógica](acuerdos.md#duplicados-y-baja-lógica).

Las asignaciones a grupos, materias y horarios corresponden a los módulos relacionados; no se agregan a esta operación.

[Consultar el módulo oficial de referencia](https://github.com/wichis/26b_is1_proyecto-final/blob/553104011ece92aeeeecfe54298173bfb88e102f/modulos/m3_profesores.md).
