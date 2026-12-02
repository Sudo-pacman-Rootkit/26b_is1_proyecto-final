# Diagramas del Sistema de Control Escolar

Consulta el [Formato universal](FORMATO_UNIVERSAL.md) para preparar y revisar diagramas.

El modelo de dominio reúne la organización académica, los usuarios, las evaluaciones y las calificaciones. El modelo de datos detalla las claves y el historial que comparten M6 y M9.

| Modelo | Imagen | Fuente |
|---|---|---|
| Clases del proyecto | [Abrir](nivel-0-contexto/n0-sistema-dcl.png) | [PlantUML](nivel-0-contexto/n0-sistema-dcl.wsd) |
| Datos de M6 y M9 | [Abrir](nivel-2-especiales/n2-m6-m9-datos.png) | [PlantUML](nivel-2-especiales/n2-m6-m9-datos.wsd) |
| Herencia de actores | [Abrir](nivel-0-contexto/n0-sistema-actores.png) | [PlantUML](nivel-0-contexto/n0-sistema-actores.wsd) |
| Casos de uso del sistema | [Abrir](nivel-0-contexto/n0-sistema-dcu.png) | [PlantUML](nivel-0-contexto/n0-sistema-dcu.wsd) |
| Componentes del sistema | [Abrir](nivel-0-contexto/n0-sistema-dco.png) | [PlantUML](nivel-0-contexto/n0-sistema-dco.wsd) |

**Lectura de las relaciones.** Cada acta corresponde a un grupo y a una versión de requisitos de un tipo de examen. Cada calificación hereda esos requisitos mediante el acta. Un acta en captura puede estar vacía. Para cerrarla se exige un resultado por inscrito. Una rectificación autorizada añade un nuevo valor al historial y permite reconstruir el original.
