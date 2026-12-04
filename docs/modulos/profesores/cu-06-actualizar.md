# CU-06. Actualizar datos personales

| Elemento | Definición del modelo propuesto |
|---|---|
| Actor | Profesor. |
| Requisitos de origen | RF-07, RF-08 y RNF-02 del módulo oficial. |
| Antes de comenzar | Sesión válida, vínculo docente único y registro activo. |
| Resultado | Se actualizan únicamente el teléfono de contacto propio tras confirmar el guardado. |
| Alternativas representadas | Acceso no autorizado; cuenta sin vínculo; registro vinculado inexistente; registro dado de baja; fallo de lectura del perfil; teléfono inválido; campos no autorizados; fallo de guardado. |

## Secuencia

El profesor envía su teléfono de contacto. El módulo verifica la sesión, el vínculo y que el registro esté activo, valida el formato y guarda exclusivamente el teléfono. Si se envía un campo adicional o falla una validación, se rechaza la solicitud completa. La operación solo se confirma después de guardar.

[Fuente UML](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dse-cu06.wsd)

![CU-06: secuencia para actualizar datos personales](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dse-cu06.png)

## Actividades

El flujo separa la solicitud del actor y las acciones del módulo. Cada rombo formula una condición con salidas identificadas; un rechazo termina el intento y permite que el actor inicie otro con los datos corregidos. Una operación fallida no se muestra como confirmada.

[Fuente UML](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dac-cu06.wsd)

![CU-06: actividades para actualizar datos personales](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dac-cu06.png)

## Reglas del perfil docente

Inicio de sesión entrega la identidad autenticada. Profesores resuelve un vínculo único entre el identificador interno de la cuenta y el del profesor. Se exige un registro docente activo. La aplicación no recibe del usuario el identificador del profesor. El teléfono de contacto es el único campo de autoedición. Los nombres, apellidos y especialidad se actualizan por el administrador en CU-03. El correo institucional, los identificadores, el vínculo y el estado quedan fuera de CU-06. Teléfonos compartidos son válidos. La validación de unicidad de correo e identificador corresponde a los flujos administrativos que los modifican.

El Equipo 1 debe confirmar el identificador autenticado disponible y el procedimiento de alta del vínculo.

[Consultar el módulo oficial de referencia](../m3-profesores.md).
