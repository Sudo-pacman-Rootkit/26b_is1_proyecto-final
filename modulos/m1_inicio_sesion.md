# Módulo Inicio de Sesión

> Equipo 1: Inicio de Sesión

# Resumen

El Módulo de Inicio de Sesión gestiona la autenticación, validación de identidad, control de sesiones activas y recuperación de credenciales para todos los usuarios del sistema escolar.

Funciona como la puerta de entrada única y transversal para el resto de los módulos del sistema (`Alumnos`, `Profesores`, `Asignaturas`, `Inscripciones`, `Calificaciones` y `Exámenes`), garantizando que cada perfil acceda únicamente a las funciones y vistas autorizadas según su rol.

# Objetivo y Alcance

## Objetivo general

Proporcionar un mecanismo de autenticación seguro, centralizado y confiable que valide la identidad de los usuarios registrados, administre el ciclo de vida de sus sesiones y proteja el acceso a la información académica y administrativa de la institución.

## Objetivos específicos

- Validar las credenciales (`Correo` y `Contrasena`) de cualquier `Usuario` registrado antes de conceder acceso al sistema.
- Administrar el ciclo de vida de la sesión activa, incluyendo el cierre voluntario y el cierre automático por inactividad.
- Permitir la actualización segura de contraseña verificando previamente la credencial vigente.
- Proveer un flujo de recuperación de contraseña mediante validación de correo institucional en caso de olvido.
- Proteger las cuentas ante intentos de acceso no autorizados mediante bloqueo temporal tras múltiples intentos fallidos.

## Alcance

**Dentro del alcance:**

- Autenticación de usuarios mediante correo y contraseña.
- Cierre de sesión manual por parte del usuario y cierre automático por expiración.
- Cambio de contraseña desde una sesión autenticada.
- Restablecimiento de contraseña olvidada mediante verificación por correo.
- Control de estados de la sesión (`SinSesion`, `Autenticando`, `Activa`, `Expirada`, `Cerrada`) y estados de acceso de la cuenta (`Habilitada`, `Bloqueada`, `EnRecuperacion`, `Deshabilitada`).

**Fuera del alcance:**

- Alta de nuevos usuarios, baja administrativa y asignación de roles o permisos.
- Edición de datos personales, académicos o de contacto de `Alumno` o `Profesor`.
- Lógica de negocio interna de los módulos académicos posteriores a la autenticación.

# Requerimientos funcionales

| ID | Requerimiento | Actor | Descripción detallada |
|---|---|---|---|
| **RF-01** | Iniciar sesión | `Usuario` | El sistema debe permitir autenticar al usuario mediante su `Correo` registrado y `Contrasena`, validando que la cuenta se encuentre habilitada y generando una sesión activa. |
| **RF-02** | Bloqueo por intentos fallidos | `Usuario` | El sistema debe contabilizar los intentos fallidos consecutivos de autenticación y bloquear temporalmente el acceso al alcanzar 3 intentos incorrectos. |
| **RF-03** | Cerrar sesión | `Usuario` | El sistema debe permitir al usuario finalizar su sesión activa en cualquier momento, invalidando el identificador de sesión y redirigiendo a la pantalla de acceso. |
| **RF-04** | Expiración automática de sesión | `Usuario` | El sistema debe cerrar e invalidar automáticamente la sesión tras 15 minutos continuos de inactividad. |
| **RF-05** | Cambiar contraseña | `Usuario` | El sistema debe permitir a un usuario autenticado actualizar su contraseña, exigiendo la validación de su contraseña actual y el cumplimiento de políticas de seguridad. |
| **RF-06** | Recuperar contraseña | `Usuario` | El sistema debe permitir restablecer una contraseña olvidada enviando un código o enlace temporal de verificación al `Correo` institucional registrado. |

# Actores

De acuerdo con el Diagrama de Herencia de Usuarios, Roles y Actores del proyecto, todos los perfiles del sistema (`Alumno`, `Profesor`, `Administrador escolar`, `Coordinador Académico`, `Control Escolar` y `Directivo`) heredan los atributos y operaciones de autenticación del actor general **`Usuario`**.

| Actor | Descripción y funciones en el módulo |
|---|---|
| **Usuario** | Actor general que representa a cualquier persona con cuenta registrada en el sistema (`Alumno`, `Profesor`, `Administrador escolar`, `Coordinador Académico`, `Control Escolar` o `Directivo`). Puede iniciar sesión, cerrar sesión, cambiar su contraseña actual y solicitar la recuperación de contraseña. |

# Diagrama de casos de uso

Representa las operaciones principales de autenticación y gestión de credenciales disponibles para el actor general `Usuario`, incluyendo la relación de inclusión con la validación de credenciales.

**Código fuente UML:**

[Código fuente UML - Casos de uso Inicio de Sesión](uml/m1_inicio_sesion/e1_m1_iniciodesion_casos_uso.uml)

```plantuml
@startuml
title Diagrama de Casos de Uso - Módulo Inicio de Sesión
left to right direction

actor "Usuario" as U

rectangle "Módulo Inicio de Sesión" {
    usecase "Iniciar sesión" as UC1
    usecase "Validar credenciales" as UC2
    usecase "Cerrar sesión" as UC3
    usecase "Cambiar contraseña" as UC4
    usecase "Recuperar contraseña" as UC5
}

U --> UC1
U --> UC3
U --> UC4
U --> UC5

UC1 ..> UC2 : <<include>>
UC4 ..> UC2 : <<include>>
@enduml
