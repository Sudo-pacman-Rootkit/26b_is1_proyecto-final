# CU-05. Consultar perfil propio

| Elemento | Definición del modelo propuesto |
|---|---|
| Actor | Profesor. |
| Requisitos de origen | RF-06 y RNF-02 del módulo oficial. |
| Antes de comenzar | Sesión válida, vínculo docente único y registro activo. |
| Resultado | Se muestra únicamente el perfil vinculado a la identidad de la sesión, o se informa por qué no está disponible. |
| Alternativas representadas | Acceso no autorizado; cuenta sin vínculo; vínculo sin registro; registro dado de baja; fallo de lectura. |

## Secuencia

El actor inicia la operación desde la vista del módulo. El control comprueba identidad y permiso mediante el acceso compartido. Si existe un vínculo con un perfil docente, consulta únicamente ese registro y lo muestra si está activo. La secuencia separa tres situaciones: falta de vínculo, vínculo que no encuentra registro y fallo de lectura. Las líneas de vida representan responsabilidades lógicas propuestas, no tecnologías o servicios ya implementados.

[Fuente UML](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dse-cu05.wsd)

![CU-05: secuencia para consultar perfil propio](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dse-cu05.png)

## Actividades

El flujo separa la solicitud del actor y las acciones del módulo. Cada rombo formula una condición con salidas identificadas; un rechazo termina el intento y permite que el actor inicie otro con los datos corregidos. Una operación fallida no se muestra como confirmada.

[Fuente UML](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dac-cu05.wsd)

![CU-05: actividades para consultar perfil propio](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dac-cu05.png)

## Reglas del perfil docente

Inicio de sesión entrega la identidad autenticada. Profesores resuelve un vínculo único entre el identificador interno de la cuenta y el del profesor. Se exige un registro docente activo. La aplicación no recibe del usuario el identificador del profesor. Una cuenta sin vínculo, un vínculo inconsistente, una baja o un fallo de lectura impiden mostrar los datos del perfil. La baja conserva el historial y los demás roles de la cuenta se evalúan por separado.

El Equipo 1 debe confirmar el identificador autenticado disponible y el procedimiento de alta del vínculo.

[Consultar el módulo oficial de referencia](../m3-profesores.md).
