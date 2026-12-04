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

## Reglas vigentes

CU-05 y CU-06 resuelven el perfil mediante el identificador de la cuenta autenticada y verifican el rol, el vínculo y el estado activo. CU-06 permite actualizar el teléfono de contacto. Consulta el [contrato vigente](acuerdos.md#cuenta-y-perfil-propio).

## Fuentes

- [Profesores en la base oficial](https://github.com/wichis/26b_is1_proyecto-final/blob/553104011ece92aeeeecfe54298173bfb88e102f/modulos/m3_profesores.md), con los seis casos CU-01–CU-06 y los RF/RNF de origen.
- Decisión D07 del [plan de trabajo del repositorio personal](https://github.com/rodriguezarielc2/IngenieriaDelSoftware1-2026B-UAEMex/blob/ed8c4dfee6e00004498a733202db00ace86dd14f/Proyecto%20final%20SCE/Plan%20de%20trabajo.md): antecedente del vínculo y los campos de autoedición documentados en las reglas vigentes.
- Modelos propios expresados en [PlantUML](https://plantuml.com/), con fuente e imagen. La validación académica corresponde a la revisión del proyecto.
