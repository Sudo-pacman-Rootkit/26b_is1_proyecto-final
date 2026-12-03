# Bloque C. Consultar y actualizar el perfil propio de profesores

## Contexto y casos de uso

El profesor consulta y actualiza exclusivamente el perfil asociado con su sesión. No elige libremente el identificador de otro docente. La vista general conserva seis casos de uso: administración participa en CU-01–CU-04 y el profesor en CU-05–CU-06. La autenticación sigue como función compartida y condición de acceso.

| ID | Caso de uso, secuencia y actividades | Actor |
|---|---|---|
| CU-05 | [Consultar perfil propio](cu-05-perfil.md) | Profesor |
| CU-06 | [Actualizar datos personales](cu-06-actualizar.md) | Profesor |

Cada caso enlaza su fuente UML y su imagen, e indica condiciones, resultados y alternativas. Las secuencias separan actor, vista, control, acceso compartido y registro como responsabilidades lógicas propuestas; no fijan una tecnología ni prueban software implementado. Distinguen una cuenta sin vínculo de un vínculo que no encuentra registro, que representa una inconsistencia de datos. En CU-06 también se representa el fallo al consultar el perfil antes de modificarlo.

## Casos de uso del módulo Profesores

[Fuente UML](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dcu.wsd)

![Casos de uso del módulo Profesores](../../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dcu.png)

## Acuerdos pendientes

Resolver D07: campos de autoedición frente a datos administrados por Control Escolar; RF-07 y RNF-01 no están conciliados por campo. Acordar con E1 el vínculo cuenta/perfil, incluidos los casos de vínculo ausente o inconsistente, y con el bloque B los estados de una actualización. No declarar resueltos los permisos por haber dibujado una validación.

## Fuentes

- [Profesores en la base oficial](https://github.com/wichis/26b_is1_proyecto-final/blob/553104011ece92aeeeecfe54298173bfb88e102f/modulos/m3_profesores.md), con los seis casos CU-01–CU-06 y los RF/RNF de origen.
- Decisión D07 del [plan de trabajo del repositorio personal](https://github.com/rodriguezarielc2/IngenieriaDelSoftware1-2026B-UAEMex/blob/ed8c4dfee6e00004498a733202db00ace86dd14f/Proyecto%20final%20SCE/Plan%20de%20trabajo.md): los campos de autoedición y el vínculo cuenta/perfil siguen pendientes.
- Modelos propios expresados en [PlantUML](https://plantuml.com/), con fuente e imagen. La aceptación académica y los acuerdos de E1/E3 siguen sujetos a revisión.
