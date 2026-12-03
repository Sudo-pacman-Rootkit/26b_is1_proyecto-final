# CU-01. Registrar profesor

| Elemento | Definición del modelo propuesto |
|---|---|
| Actor | Administrador escolar. |
| Requisitos de origen | RF-01, RF-02 y RF-08 del módulo oficial. |
| Antes de comenzar | Sesión identificada y permiso de alta. Datos básicos capturados según las reglas que acuerde E3. |
| Resultado | Alta confirmada con identificador, o rechazo informado sin confirmar un nuevo registro. |
| Alternativas representadas | Cancelación, recarga con aviso, permiso insuficiente, formato inválido, registro duplicado y fallo al guardar. |

## Secuencia

El actor inicia la operación desde la vista del módulo. El control comprueba identidad y permiso con el acceso compartido y, cuando corresponde, consulta o actualiza el registro. Los fragmentos `alt` distinguen resultados excluyentes y `opt` limita comprobaciones que solo tienen sentido con datos válidos. Las líneas de vida representan responsabilidades lógicas propuestas, no tecnologías o servicios ya implementados.

[Fuente UML](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dse-cu01.wsd)

![CU-01: secuencia para registrar profesor](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dse-cu01.png)

Si la persona cancela, se descarta la captura antes de guardar. Ante una recarga con datos sin guardar, el módulo advierte y permite conservar el formulario o confirmar el descarte. Si se reenvía la solicitud después de un alta confirmada, se verifica otra vez el criterio de duplicidad.

## Actividades

El flujo separa la solicitud del actor y las acciones del módulo. Cada rombo formula una condición con salidas identificadas; un rechazo termina el intento y permite que el actor inicie otro con los datos corregidos. Una operación fallida no se muestra como confirmada.

[Fuente UML](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dac-cu01.wsd)

![CU-01: actividades para registrar profesor](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dac-cu01.png)

## Estados de la solicitud de alta

El estado En proceso agrupa Borrador y En validación. La solicitud puede cancelarse antes de guardar. La confirmación del registro y la cancelación terminan el flujo.

[Fuente UML](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-des-alta.wsd)

![CU-01: estados de la solicitud de alta](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-des-alta.png)

## Acuerdos que afectan este caso

Las reglas exactas de formato, campos y duplicados deben acordarse con los responsables de los datos. El aviso por recarga y el tratamiento de borradores requieren coordinación con los demás módulos. Esta propuesta no fija longitudes, algoritmos de identificación, tiempos de respuesta ni una tecnología de almacenamiento.

Las asignaciones a grupos, materias y horarios corresponden a los módulos relacionados; no se agregan a esta operación.

[Consultar el módulo oficial de referencia](https://github.com/wichis/26b_is1_proyecto-final/blob/553104011ece92aeeeecfe54298173bfb88e102f/modulos/m3_profesores.md).
