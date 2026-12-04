# Formato universal

**Aplicación:** estándar de trabajo para los seis equipos en el `develop` del fork de Sudo.  
**Corte revisado:** [`develop`](https://github.com/Sudo-pacman-Rootkit/26b_is1_proyecto-final/commit/30d06fa8d0e4185db84cd0b8d2b56f19016cbe86).  
**Ubicación:** `docs/architecture/diagrams/FORMATO_UNIVERSAL.md`.

## Propósito y fuentes

Este formato establece cómo organizar, nombrar, presentar y revisar los documentos y diagramas de todos los módulos. La meta es que el repositorio se lea como un sistema integrado y que cada equipo pueda explicar la relación de su módulo con el sistema completo.

Se consultaron los issues oficiales [#81](https://github.com/wichis/26b_is1_proyecto-final/issues/81), [#82](https://github.com/wichis/26b_is1_proyecto-final/issues/82), [#83](https://github.com/wichis/26b_is1_proyecto-final/issues/83) y [#84](https://github.com/wichis/26b_is1_proyecto-final/issues/84). También se revisaron el README, la plantilla de módulos, los archivos de `develop`, las notas del proyecto y el estilo aplicado al módulo Profesores.

| Etiqueta | Significado |
|---|---|
| **Requisito oficial** | Está escrito en un issue vigente del repositorio. |
| **Estándar del grupo** | Criterio de trabajo que se aplica en el fork de Sudo. |
| **Pendiente** | Las fuentes disponibles no fijan una decisión única. |

Las instrucciones más recientes de los issues rigen la organización, las extensiones y la integración. Los criterios específicos del grupo complementan los lineamientos oficiales en el fork de Sudo.

## 1. Estructura común

**Requisito oficial:** el issue #82 concentra el trabajo documental en docs/architecture/diagrams/, docs/modulos/ y README.md, y propone carpetas para tres niveles.

~~~text
README.md
docs/
├── architecture/
│   └── diagrams/
│       ├── nivel-0-contexto/
│       ├── nivel-1-modulos/
│       └── nivel-2-especiales/
└── modulos/
    ├── m1-alumnos.md
    ├── m9-catalogo-examenes.md
    ├── m3-profesores.md
    └── ...
~~~

| Ubicación | Contenido |
|---|---|
| README.md | Información general del sistema y navegación de nivel 0. |
| docs/modulos/ | Documento principal de cada módulo basado en la plantilla oficial. |
| nivel-0-contexto/ | Vistas integradas del sistema completo. |
| nivel-1-modulos/ | Diagramas de módulos individuales. |
| nivel-2-especiales/ | Diagramas que no corresponden a una vista de nivel 0 ni a un módulo aislado. Incluye los modelos de datos compartidos que detallan un subconjunto del sistema. |

## 2. README general y documentos de módulo

**Requisito oficial:** el issue #81 limita el README raíz a información de nivel 0, pide completar sus secciones y no permite diagramas específicos de un solo equipo.

Para futuras ediciones del README raíz, organiza la información del sistema de control escolar en los siguientes apartados.

- Introducción y contexto.
- Problemas y oportunidades que atiende el sistema.
- Alcance, límites y exclusiones generales.
- Requerimientos funcionales y no funcionales de nivel 0.
- Diagramas generales de nivel 0.
- Tabla general de roles y permisos por módulo.
- Índice de módulos que sirva como navegación.
- Abreviaturas y nomenclatura compartidas.

El índice enlaza los documentos de los módulos. Sus descripciones y diagramas particulares se desarrollan en la documentación de cada módulo.

Cada documento de módulo debe quedar en docs/modulos/ y conservar la organización de la plantilla oficial: resumen; objetivo y alcance; requerimientos funcionales; actores; diagramas; glosario y abreviaturas; requerimientos no funcionales. Si hacen falta fichas complementarias, el documento principal debe enlazarlas. En cada módulo se recomienda documentar el dato principal, sus metadatos y las reglas aplicables, incluidos los permisos cuando correspondan.

La plantilla actual vive en modulos/m0-NOMBRE_MODULO.template.md. Al reorganizar, debe moverse o copiarse a docs/modulos/ y reconciliarse con las cantidades de diagramas más recientes.

## 3. Identificadores y rutas vigentes

Para numerar el índice, usa el número explícito de las clases. Solo cuando falte, infiérelo por orden de incorporación y márcalo como inferido. Con ese criterio, Periodos escolares es Módulo 7 e Inicio de sesión es Módulo 10.

La clave de texto identifica de forma única a cada módulo. La tabla registra los identificadores que aparecen en las fichas o rutas del repositorio. Para consultar las asignaciones de clase, revisa el [índice general del SCE](../../../README.md#índice-de-módulos). Los cambios de numeración requieren coordinación con los equipos afectados y una actualización conjunta de las referencias.

| Clave de texto | Identificador en el repositorio | Módulo | Documento vigente |
|---|---|---|---|
| `alumnos` | M1 | Alumnos | [Ficha](../../modulos/m1-alumnos.md) |
| `inicio-sesion` | `m1` en el nombre heredado | Inicio de sesión | [Ficha](../../modulos/m1-inicio-sesion.md) |
| `inscripciones` | M2 | Inscripciones | [Ficha](../../modulos/m2-inscripciones.md) |
| `profesores` | M3 | Profesores | [Ficha](../../modulos/m3-profesores.md) |
| `asignaturas` | M4 | Asignaturas | [Ficha](../../modulos/m4-asignaturas.md) |
| `calendario-examenes` | M5 | Calendario de exámenes | [Ficha](../../modulos/m5-calendario-examenes.md) |
| `calificaciones` | M6 | Registro de calificaciones | [Ficha](../../modulos/m6-calificaciones.md) |
| `aulas-grupos` | M8 en la ficha | Aulas y grupos | [Ficha](../../modulos/m8-aulas-grupos.md) |
| `catalogo-examenes` | M9 | Catálogo de exámenes | [Ficha](../../modulos/m9-catalogo-examenes.md) |
| `periodos-escolares` | M10 en la ruta | Periodos escolares | [Ficha](../../modulos/m10-periodos-escolares.md) |

La clase 20 asignó Inicio de sesión al Equipo 1 como módulo transversal. El prefijo heredado `m1` conserva la ruta de su ficha. El índice general reserva el nombre Módulo 1 para Alumnos, según la clase 15. Periodos escolares corresponde al Equipo 2 y su ruta usa M10. Consulta el [índice de equipos](../../../teams-info.md) para ubicar a los responsables.

## 4. Extensiones permitidas

**Requisito oficial:** el issue #83 autoriza únicamente .md, .png y .wsd.

- Los documentos se guardan en .md.
- Cada fuente PlantUML se guarda en .wsd.
- Cada diagrama también se entrega como imagen .png, con el mismo nombre base que su fuente.
- No usar .uml ni .puml en la entrega final.

El ejemplo de árbol del issue #82 conserva .uml, pero el issue #83 posterior fija las extensiones permitidas. Al renombrar, se conserva el nombre base de la fuente y se cambia la extensión a .wsd.

La fuente .wsd debe ser la versión editable de referencia. El Markdown enlaza la fuente e inserta la imagen renderizada. Mantener el código completo del diagrama en el archivo fuente.

## 5. Nomenclatura y cantidad de diagramas

**Estándar de trabajo del fork.** Usa las mismas convenciones en fichas, tablas de trazabilidad y diagramas de todos los módulos. En texto visible conserva los acentos del español.

### Identificadores de requisitos y casos de uso

| Elemento | Patrón | Ejemplo |
|---|---|---|
| Requisito funcional del módulo | `RF-<NN>` | `RF-01` |
| Requisito no funcional del módulo | `RNF-<NN>` | `RNF-01` |
| Caso de uso del módulo | `CU-<NN>` | `CU-03` |
| Referencia entre módulos | `<clave-de-texto>/<ID>` | `calificaciones/CU-03` |
| Referencia al README de nivel 0 | `sistema/<ID>` | `sistema/RF-03` |

Cada serie empieza en 01 dentro de su ámbito. Usa al menos dos dígitos y conserva el número asignado al caso o requisito aunque cambie de posición en una tabla. Usa el sufijo `cu03` en el archivo que representa `CU-03`. En los títulos de casos de uso, escribe un verbo en infinitivo y su objeto, como «Cerrar acta».

### Nombres de archivos

| Alcance | Patrón sin extensión | Ejemplo |
|---|---|---|
| Documento principal nuevo o migrado | `m<N>-<modulo>` | `m1-inicio-sesion.md` |
| Diagrama general | `n0-sistema-<tipo>` | [`n0-sistema-dcu.wsd`](nivel-0-contexto/n0-sistema-dcu.wsd) |
| Diagrama de módulo | `n1-m<N>-<modulo>-<tipo>` | `n1-m1-inicio-sesion-dcl.wsd` |
| Diagrama por caso de uso | `n1-m<N>-<modulo>-<tipo>-cu<NN>` | [`n1-m1-alumnos-dse-cu01.wsd`](nivel-1-modulos/n1-m1-alumnos-dse-cu01.wsd) |
| Estados de un concepto | `n1-m<N>-<modulo>-des-<concepto>` | [`n1-m9-catalogo-examenes-des-tipo.wsd`](nivel-1-modulos/n1-m9-catalogo-examenes-des-tipo.wsd) |
| Modelo de detalle compartido | `n2-m<N>-m<N>-<tema>` | [`n2-m6-m9-datos.wsd`](nivel-2-especiales/n2-m6-m9-datos.wsd) |

Usa la clave de texto de la sección 3 en `<modulo>`. Para un modelo compartido cuyos números coincidan o puedan confundirse, agrega las claves de texto de los módulos correspondientes junto a sus números. Separa cada componente con guiones y usa el mismo nombre base en los archivos `.wsd` y `.png`.

### Migración de nombres existentes

1. Identifica el módulo, el número vigente y el caso o concepto que representa el archivo.
2. Mapea las variantes `UC1`, `UC01`, `UC-01` o `CU01` a `CU-01` cuando se trate del mismo caso. Aplica la misma regla a las variantes de requisitos, como `RF01` o `RNF01`. Si dos entradas usan el mismo número con significados distintos, valida la equivalencia con el equipo responsable.
3. En el mismo PR, actualiza la ficha, las referencias cruzadas, los títulos de diagramas y los enlaces a las fuentes e imágenes afectados por el renombre. Comprueba los destinos desde el archivo que contiene cada enlace.

### Tipos y cantidad de diagramas

El issue #82 define prefijos por nivel, módulo y tipo de diagrama. Estos ejemplos adaptan las extensiones a la regla más reciente del issue #83.

| Tipo | Cantidad indicada por las fuentes | Ejemplo |
|---|---|---|
| DCU, casos de uso | Uno por módulo | n1-m3-profesores-dcu.wsd y n1-m3-profesores-dcu.png |
| DAC, actividades | Uno por caso de uso | n1-m3-profesores-dac-cu01.wsd y n1-m3-profesores-dac-cu01.png |
| DSE, secuencia | Uno por caso de uso | n1-m3-profesores-dse-cu01.wsd y n1-m3-profesores-dse-cu01.png |
| DCO, componentes | Uno por módulo, según el árbol de #82 | n1-m3-profesores-dco.wsd y n1-m3-profesores-dco.png |
| DCL, clases | Uno por módulo, según el árbol de #82 | n1-m3-profesores-dcl.wsd y n1-m3-profesores-dcl.png |
| DES, estados de un concepto | El ejemplo de #82 indica al menos uno; confirmar expansión y alcance | n1-m3-profesores-des-perfil-docente.wsd y n1-m3-profesores-des-perfil-docente.png |

El fork usa DES para diagramas de estados. Queda por confirmar con el docente la cantidad exigida para la entrega.

Entregar un DCO por módulo, siguiendo el árbol de #82. La plantilla `modulos/m0-NOMBRE_MODULO.template.md` aún indica uno por caso de uso. Aplicar este formato para la cantidad de DCO hasta que se actualice la plantilla.

Además de los diagramas de clases por módulo, usar el [diagrama de clases integrado de nivel 0](nivel-0-contexto/n0-sistema-dcl.wsd) para mostrar las relaciones entre módulos.

## 6. Formato de Markdown

**Requisito oficial:** el issue #84 solicita homogeneidad en diagramas y archivos Markdown, presentación avanzada y referencias funcionales.

Mantener criterios comunes de títulos, énfasis, código, imágenes y estructura. Usar los mismos nombres para actores y conceptos en requisitos, casos de uso y diagramas.

- Un título principal por archivo y encabezados en orden.
- Redacción clara, con una idea por párrafo.
- Tablas para datos comparables y listas para pasos o enumeraciones.
- Explicar las siglas al primer uso y mantener una sola forma de nombrar actores, módulos, casos de uso y entidades.
- Incluir texto alternativo para cada imagen y una descripción breve cuando haga falta contexto.
- Usar rutas relativas dentro del repositorio.
- Mostrar el enlace a la fuente .wsd y la imagen .png del mismo diagrama.

Ejemplo desde docs/modulos/m3-profesores.md:

~~~markdown
### Diagrama de casos de uso

Fuente: [n1-m3-profesores-dcu.wsd](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dcu.wsd)

![Diagrama de casos de uso del módulo Profesores](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dcu.png)

El diagrama presenta los actores y objetivos que atienden dentro del módulo.
~~~

## 7. Estilo visual común de PlantUML

**Requisito oficial:** el issue #84 rechaza el formato gris predeterminado y pide homologar colores, componentes y conceptos. El estándar del grupo usa una paleta azul clara con acentos amarillos para todos los módulos.

| Uso | Color |
|---|---|
| Fondo | #FFFFFF |
| Relleno principal | #DCEEFF |
| Relleno secundario | #F7FBFF |
| Acento | #FFF2CC |
| Borde y flechas | #355C7D |
| Borde de acento | #B58A1C |
| Texto | #243B53 |
| Líneas secundarias | #8BA7C2 |

Usar este bloque como base y adaptarlo a cada tipo de diagrama.

~~~plantuml
@startuml
skinparam defaultFontName Arial
skinparam defaultFontSize 15
skinparam shadowing false
skinparam backgroundColor #FFFFFF
skinparam dpi 150
skinparam roundcorner 8
skinparam ArrowColor #355C7D
skinparam BorderColor #355C7D
skinparam FontColor #243B53
skinparam actor {
  BackgroundColor #FFF2CC
  BorderColor #B58A1C
  FontColor #243B53
}
skinparam usecase {
  BackgroundColor #DCEEFF
  BorderColor #355C7D
  FontColor #243B53
}
skinparam sequence {
  ParticipantBackgroundColor #DCEEFF
  ParticipantBorderColor #355C7D
  LifeLineBorderColor #8BA7C2
  ActorBorderColor #B58A1C
  GroupBackgroundColor #FFF7D6
  GroupHeaderFontColor #243B53
}
skinparam activity {
  BackgroundColor #DCEEFF
  BorderColor #355C7D
  DiamondBackgroundColor #FFF2CC
  DiamondBorderColor #B58A1C
}
skinparam state {
  BackgroundColor #DCEEFF
  BorderColor #355C7D
}
skinparam class {
  BackgroundColor #DCEEFF
  BorderColor #355C7D
  FontColor #243B53
}
skinparam component {
  BackgroundColor #DCEEFF
  BorderColor #355C7D
  FontColor #243B53
}
skinparam package {
  BackgroundColor #F7FBFF
  BorderColor #8BA7C2
  FontColor #243B53
}
~~~

Usar la paleta con moderación. Si un diagrama necesita otro elemento PlantUML, asignarle colores de la misma familia. La claridad y la lectura a tamaño de presentación tienen prioridad sobre decorar el diagrama.

## 8. Enlaces, imágenes y calidad del archivo

El issue #84 pide revisar las referencias. Antes de integrar:

- Abrir el documento en GitHub y comprobar que cada enlace e imagen se muestre.
- Confirmar que cada fuente .wsd tenga su .png y que ambos compartan el nombre base.
- Verificar mayúsculas, minúsculas, espacios y extensión exacta de cada ruta.
- Guardar los textos como UTF-8 y revisar tildes y símbolos.
- Confirmar que actores y conceptos coincidan en el Markdown, los requisitos y los diagramas relacionados.
- Comprobar que la entrega use únicamente las extensiones autorizadas por el issue #83.

## 9. Coordinación de equipos

**Requisito oficial:** el issue #83 indica integrar directamente en develop, sin necesidad de PR, y deja la responsabilidad de no corromper el proyecto en los equipos.

**Estándar del grupo.** Actualizar `develop` antes de empezar y antes de integrar. Trabajar en los módulos del encargo, coordinar los cambios al README con los equipos afectados y usar cuentas personales de GitHub para registrar cada contribución.

Cuando una decisión compartida cambie un actor, dato, permiso o término, revisar los módulos afectados y sus diagramas antes de integrar.

## 10. Lista de revisión

- [ ] Los documentos de módulo están en docs/modulos/ y siguen la plantilla reconciliada.
- [ ] Los diagramas están en la carpeta correspondiente a nivel 0, 1 o 2.
- [ ] Solo se usaron .md, .png y .wsd en los archivos de la entrega.
- [ ] Cada .wsd tiene su imagen .png con el mismo nombre base.
- [ ] Los nombres de módulos, actores, casos de uso y conceptos coinciden en todo el proyecto.
- [ ] Los diagramas usan el estilo acordado y no conservan el gris predeterminado.
- [ ] El README contiene información integrada de nivel 0 y no diagramas de un solo equipo.
- [ ] Los enlaces se abren y las imágenes se ven en GitHub.
- [ ] Se revisaron la codificación, ortografía, tildes y legibilidad.
- [ ] No se integraron cambios ajenos al módulo o a la tarea.

## 11. Aplicación al árbol actual

Consulta el [índice de diagramas](README.md). Las fichas principales están en `docs/modulos/`. En `modulos/` todavía hay materiales históricos. Si migras un archivo, actualiza sus enlaces en el mismo cambio.

## 12. Pendientes de aplicación

| Tema | Pendiente |
|---|---|
| Diagramas y referencias heredadas | Conciliar las dos series de Asignaturas, incorporar las fuentes PlantUML faltantes y revisar con cada módulo las variantes históricas. |
| Diagramas DES | Confirmar con el docente la cantidad y el alcance exigidos para la entrega. |
| Plantilla de módulo | Actualizar la cantidad de DCO a uno por módulo, conforme a #82. |
| Coordinación del README y de la consolidación general | Definir con el grupo quién coordina esos cambios. |

## Fuentes consultadas

### Issues y archivos oficiales

- [Issue #81: README](https://github.com/wichis/26b_is1_proyecto-final/issues/81).
- [Issue #82: orden y estructura](https://github.com/wichis/26b_is1_proyecto-final/issues/82).
- [Issue #83: entrega, develop y extensiones](https://github.com/wichis/26b_is1_proyecto-final/issues/83).
- [Issue #84: formato de diagramas y Markdown](https://github.com/wichis/26b_is1_proyecto-final/issues/84).
- [README actual de develop](https://github.com/wichis/26b_is1_proyecto-final/blob/develop/README.md).
- [Plantilla actual de módulo](https://github.com/wichis/26b_is1_proyecto-final/blob/develop/modulos/m0-NOMBRE_MODULO.template.md).
- [Módulo Profesores en develop](https://github.com/wichis/26b_is1_proyecto-final/blob/develop/modulos/m3_profesores.md).
- [README actual de diagramas](https://github.com/wichis/26b_is1_proyecto-final/blob/develop/docs/architecture/diagrams/README.md).
