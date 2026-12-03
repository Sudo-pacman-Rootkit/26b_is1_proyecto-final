# CU-02. Consultar profesores

| Elemento | Definición del modelo propuesto |
|---|---|
| Actor | Administrador escolar. |
| Requisitos de origen | RF-03 del módulo oficial. |
| Antes de comenzar | Sesión identificada y permiso de consulta administrativa. Criterios de búsqueda por nombre o identificador. |
| Resultado | Lista o detalle autorizado mostrado; se distingue lista vacía de fallo de consulta. |
| Alternativas representadas | Permiso insuficiente, ningún resultado y fallo de lectura. |

## Secuencia

El actor inicia la operación desde la vista del módulo. El control comprueba identidad y permiso con el acceso compartido y, cuando corresponde, consulta o actualiza el registro. Los fragmentos `alt` distinguen resultados excluyentes y `opt` limita comprobaciones que solo tienen sentido con datos válidos. Las líneas de vida representan responsabilidades lógicas propuestas, no tecnologías o servicios ya implementados.

[Fuente UML](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dse-cu02.wsd)

![CU-02: secuencia para consultar profesores](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dse-cu02.png)

## Actividades

El flujo separa la solicitud del actor y las acciones del módulo. Cada rombo formula una condición con salidas identificadas; un rechazo termina el intento y permite que el actor inicie otro con los datos corregidos. Una operación fallida no se muestra como confirmada.

[Fuente UML](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dac-cu02.wsd)

![CU-02: actividades para consultar profesores](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dac-cu02.png)

## Acuerdos que afectan este caso

Las reglas exactas de formato, campos y duplicados deben acordarse con los responsables de los datos. Los fallos de lectura previos a una modificación y las reglas particulares de registros dados de baja requieren el detalle de implementación y no se confunden con una ausencia real de registro. Esta propuesta no fija longitudes, algoritmos de identificación, tiempos de respuesta ni una tecnología de almacenamiento.

Las asignaciones a grupos, materias y horarios corresponden a los módulos relacionados; no se agregan a esta operación.

[Consultar el módulo oficial de referencia](https://github.com/wichis/26b_is1_proyecto-final/blob/553104011ece92aeeeecfe54298173bfb88e102f/modulos/m3_profesores.md).
