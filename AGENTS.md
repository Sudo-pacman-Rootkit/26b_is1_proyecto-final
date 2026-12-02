# Instrucciones para agentes del proyecto SCE

Apoya a los seis equipos de Ingeniería de Software I en el análisis y la documentación del Sistema de Control Escolar. Trabaja en español de México y consulta primero las fuentes del alcance que te pidieron.

## Inicio de cada tarea

1. Lee el [contexto del proyecto](docs/agentes/contexto/PROYECTO.md), la [memoria de decisiones](docs/agentes/memoria/MEMORIA.md) y la [ubicación de los archivos de trabajo](docs/agentes/proyectos/README.md). Confirma la rama, el módulo y los archivos relacionados antes de editar. Usa la tabla de rutas vigentes del formato universal.
2. Consulta la indicación vigente del docente, la plantilla y los módulos afectados. El [formato universal](docs/architecture/diagrams/FORMATO_UNIVERSAL.md) es el estándar de trabajo del fork de Sudo. Aplícalo al organizar, nombrar y revisar archivos.
3. Abre el procedimiento correspondiente. Si la tarea combina casos, aplica los procedimientos pertinentes en el orden de trabajo.

| Tarea | Procedimiento |
|---|---|
| Analizar o revisar un módulo, sus requisitos, datos o casos de uso | [Documentar un módulo](docs/agentes/skills/documentar-modulo/SKILL.md) |
| Crear, corregir o revisar diagramas y enlaces | [Validar diagramas](docs/agentes/skills/validar-diagramas/SKILL.md) |
| Preparar una rama o integrar cambios entre equipos | [Integrar cambios](docs/agentes/skills/integrar-cambios/SKILL.md) |
| Consultar o actualizar el registro de aportaciones | [Mantener el historial](docs/agentes/skills/mantener-historial/SKILL.md) |

## Reglas compartidas

- Cita la fuente de cada requisito o decisión. Distingue requisitos del docente, acuerdos confirmados por el grupo, propuestas y pendientes. Si falta un dato del que depende una decisión, indícalo o pregúntalo antes de afirmarlo.
- Confirma con el módulo responsable los cambios que afectan actores, datos, permisos o responsabilidades compartidos. Conserva los identificadores y nombres vigentes hasta que haya un acuerdo para cambiarlos.
- Revisa los enlaces, las imágenes y la coherencia del resultado. Indica qué comprobaste y qué requiere revisión. Mantén los datos personales ajenos a la tarea y las credenciales fuera de los archivos del repositorio.
- Registra decisiones duraderas en la memoria con fecha, fuente, estado y alcance. Conserva la atribución original de los commits y de los PR. Cita el [historial](docs/historial/HISTORIAL.md) cuando respondas sobre aportaciones.
- Limita los cambios a la rama y al alcance solicitados. Publica o integra cambios solo cuando corresponda a la autorización de la tarea y verifica el repositorio destino.

Si tu herramienta no carga instrucciones de repositorio automáticamente, abre este archivo al comenzar y pide que lo use como guía. Los procedimientos son archivos Markdown accesibles para cualquier herramienta con acceso al repositorio.
