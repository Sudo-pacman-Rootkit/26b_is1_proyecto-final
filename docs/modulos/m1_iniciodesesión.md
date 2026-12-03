# Módulo 1: Inicio de Sesión 

> **Equipo autor:** Equipo 1 — Alumno, Inicio de Sesión
> **Nivel arquitectónico:** Nivel 1 (Detalle de Módulo)  
---

## 1. Descripción General del Módulo

El **Módulo de Inicio de Sesión** constituye el punto central de control de acceso, autenticación y gestión de sesiones para el Sistema de Gestión Escolar. Su objetivo es verificar la identidad de cualquier entidad que herede de la clase base `Usuario` (Alumnos, Profesores, Administradores, Coordinadores, Personal de Control Escolar y Directivos) antes de permitirles interactuar con los módulos académicos y administrativos correspondientes a su rol.

### Alcance y Fronteras del Módulo
* **Dentro del alcance:** Validación de credenciales (`Correo` y `Contrasena`), creación y expiración automática de sesiones activas (15 minutos de inactividad), bloqueo preventivo de cuentas tras 3 intentos fallidos consecutivos, cierre voluntario de sesión, cambio de contraseña autenticado, recuperación de contraseña mediante token temporal por correo institucional y registro de auditoría en `BitacoraAcceso`.
* **Fuera del alcance:** El alta, registro inicial, asignación de roles y reactivación administrativa de cuentas nuevas pertenecen exclusivamente al módulo de gestión de usuarios operado por `AdministradorEscolar`. Toda cuenta ingresa a este módulo en estado `Habilitada`.

---

## 2. Actores Involucrados

De acuerdo con el **Diagrama de Herencia de Actores** del proyecto, este módulo interactúa de forma polimórfica con el actor generalizado:

| Actor | Descripción | Métodos Heredados Aplicables |
| :--- | :--- | :--- |
| **Usuario** | Clase padre de todos los perfiles del sistema escolar (`Alumno`, `Profesor`, `AdministradorEscolar`, `Coordinador`, `ControlEscolar`, `Directivo`). | `IniciarSesion()`, `CerrarSesion()`, `CambiarContrasena()`, `RecuperarContrasena()` |

---

## 3. Requerimientos Funcionales y No Funcionales

### Requerimientos Funcionales (RF)
* **RF-01 (Autenticación de Usuario):** El sistema debe permitir el acceso mediante `VistaLogin` validando el `Correo` institucional y la `Contrasena` contra los registros activos en `BD_Escolar`.
* **RF-02 (Bloqueo Preventivo):** El sistema debe contabilizar los intentos fallidos consecutivos por cuenta y cambiar automáticamente el estado de la cuenta a `Bloqueada` al alcanzar el tercer intento erróneo.
* **RF-03 (Gestión y Expiración de Sesión):** Al autenticar exitosamente, el sistema debe generar una instancia de `Sesion` en estado `Activa` con un tiempo límite de inactividad de 15 minutos, pasando a estado `Expirada` si se agota dicho periodo.
* **RF-04 (Cierre de Sesión):** El usuario debe poder finalizar su sesión activa en cualquier momento desde `MenuNavegacion`, invalidando el token en el servidor y pasando la sesión a estado `Cerrada`.
* **RF-05 (Cambio de Contraseña):** Todo usuario con sesión activa debe poder actualizar su credencial desde `VistaPerfilUsuario`, validando obligatoriamente su contraseña actual antes de registrar la nueva.
* **RF-06 (Recuperación de Contraseña):** El sistema debe permitir restablecer una contraseña olvidada desde `VistaRecuperacionContrasena` mediante el envío de un código/token temporal con vigencia limitada al `Correo` registrado.
* **RF-07 (Auditoría de Accesos):** Todo intento de inicio de sesión (exitoso o fallido), bloqueo, cierre, cambio o recuperación de contraseña debe quedar registrado en `BitacoraAcceso`.

### Requerimientos No Funcionales (RNF)
* **RNF-01 (Seguridad y Cifrado):** Las contraseñas deben almacenarse exclusivamente mediante algoritmos de cifrado hash unidireccional; nunca en texto plano.
* **RNF-02 (Privacidad en Recuperación):** Ante una solicitud de recuperación de contraseña, la interfaz mostrará un mensaje informativo genérico sin revelar si un correo específico existe o no en la base de datos.
* **RNF-03 (Trazabilidad):** Cada registro en `BitacoraAcceso` debe almacenar identificador único, fecha y hora exacta, dirección IP de origen, tipo de evento y resultado booleano (`exito`).

---

## 4. Casos de Uso del Módulo

### Diagrama de Casos de Uso
![Diagrama de Casos de Uso - Inicio de Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_CasosDeUso.png)

[Fuente editable · Casos de uso de Inicio de Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_iniciodesion_casos_uso.wsd)

---

### Especificación de Casos de Uso

#### UC-01: Iniciar Sesión
* **Actor:** `Usuario`
* **Componente de Interfaz:** `VistaLogin`
* **Descripción:** Permite al usuario ingresar sus credenciales (`Correo` y `Contrasena`) para acceder al sistema. Incluye obligatoriamente (`<<include>>`) el subproceso de `Validar credenciales`.
* **Precondiciones:** La cuenta del usuario debe haber sido dada de alta previamente y encontrarse en estado `Habilitada` (`SinSesionActiva`).
* **Flujo Principal:**
  1. El `Usuario` accede a `VistaLogin`.
  2. Ingresa su `Correo` y `Contrasena` y presiona el botón `"Iniciar sesión"`.
  3. `VistaLogin` envía los datos a `ControladorAutenticacion`.
  4. El sistema consulta la cuenta en `BD_Escolar` y ejecuta `Validar credenciales` (`<<include>>`).
  5. Al ser válidas, reinicia el contador de intentos fallidos, crea una instancia de `Sesion` (`Activa`), registra el evento en `BitacoraAcceso` y redirige a `VistaPanelPrincipal` según el rol del usuario.
* **Flujos Alternos:**
  * *Credenciales incorrectas (intentos < 3):* Se incrementa `intentosFallidos`, se registra en `BitacoraAcceso` y se muestra alerta de error en `VistaLogin`.
  * *Tercer intento fallido:* El estado de la cuenta cambia a `Bloqueada`, se registra en `BitacoraAcceso` y se notifica al usuario.

#### UC-02: Cerrar Sesión
* **Actor:** `Usuario`
* **Componente de Interfaz:** `MenuNavegacion`
* **Descripción:** Finaliza de manera segura la sesión activa del usuario actual.
* **Precondiciones:** El usuario debe contar con una `Sesion` en estado `Activa`.
* **Flujo Principal:**
  1. El `Usuario` despliega `MenuNavegacion` y selecciona el botón `"Cerrar sesión"`.
  2. `ControladorAutenticacion` invalida el identificador de sesión (`idSesion`) en `BD_Escolar`, cambiando su estado a `Cerrada`.
  3. Se registra el cierre en `BitacoraAcceso`.
  4. Se destruye el token local y se redirige al usuario a `VistaLogin`.

#### UC-03: Cambiar Contraseña
* **Actor:** `Usuario`
* **Componente de Interfaz:** `VistaPerfilUsuario`
* **Descripción:** Permite al usuario autenticado modificar su contraseña actual por una nueva. Incluye obligatoriamente (`<<include>>`) el subproceso de `Validar credenciales`.
* **Precondiciones:** El usuario debe tener una sesión activa y recordar su contraseña vigente.
* **Flujo Principal:**
  1. El `Usuario` ingresa a `VistaPerfilUsuario` e introduce su contraseña actual y la nueva contraseña.
  2. Presiona el botón `"Actualizar contraseña"`.
  3. `ControladorAutenticacion` valida que la contraseña actual coincida con el hash almacenado (`<<include>>`).
  4. Genera el nuevo hash criptográfico, actualiza el registro en `BD_Escolar`, guarda el evento en `BitacoraAcceso` y muestra confirmación en `VistaPerfilUsuario`.
* **Flujo Alterno:** Si la contraseña actual es incorrecta o la nueva no cumple con el formato requerido, se rechaza la operación y se registra el intento fallido en `BitacoraAcceso`.

#### UC-04: Recuperar Contraseña
* **Actor:** `Usuario`
* **Componente de Interfaz:** `VistaRecuperacionContrasena`
* **Descripción:** Permite restablecer el acceso cuando el usuario ha olvidado su contraseña mediante verificación por correo electrónico.
* **Precondiciones:** El usuario debe tener acceso a su `Correo` institucional registrado y su cuenta debe estar `Habilitada`.
* **Flujo Principal:**
  1. El `Usuario` accede a `VistaRecuperacionContrasena`, ingresa su `Correo` y presiona `"Enviar código"`.
  2. `ControladorAutenticacion` verifica la cuenta, cambia su estado temporalmente a `EnRecuperacion`, genera un token con vigencia limitada y lo envía vía `ServicioCorreoSMTP`.
  3. El `Usuario` ingresa el código recibido junto con su nueva contraseña y presiona `"Restablecer contraseña"`.
  4. El sistema valida la vigencia del token, guarda el nuevo hash en `BD_Escolar`, restaura el estado de cuenta a `Habilitada`, registra el evento en `BitacoraAcceso` y redirige a `VistaLogin`.

---

## 5. Diagramas de Contexto

### Diagrama de Contexto Nivel 0
![Diagrama de Contexto Nivel 0 - Inicio de Sesión](../docs/architecture/diagrams/nivel-0-contexto/e1_m1_Contexto_N0.png)

[Fuente editable · Contexto Nivel 0 de Inicio de Sesión](../docs/architecture/diagrams/nivel-0-contexto/e1_m1_contexto_n0.wsd‎)

### Diagrama de Contexto Nivel 1
![Diagrama de Contexto Nivel 1 - Inicio de Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Contexto_N1.png)

[Fuente editable · Contexto Nivel 1 de Inicio de Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_contexto_n1.wsd)

---

## 6. Diagrama de Clases del Módulo

Modela la estructura estática del módulo, incluyendo los atributos y métodos de `Usuario`, la gestión de instancias en `Sesion`, la lógica central en `ControladorAutenticacion` y el historial de auditoría en `BitacoraAcceso`.

![Diagrama de Clases - Inicio de Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Clases_Inicio_Sesion.png)

[Fuente editable · Diagrama de Clases de Inicio de Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_clases_inicio_sesion.wsd)

---

## 7. Diagramas de Estados

### 7.1 Estados de la Cuenta de Usuario
Modela el ciclo de vida de la cuenta dentro del alcance del módulo, iniciando en estado `Habilitada` (con los subestados `SinSesionActiva` y `ConSesionActiva`) y contemplando las transiciones hacia `Bloqueada`, `EnRecuperacion` y `Deshabilitada`.

![Diagrama de Estados - Cuenta de Usuario](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Estados1_CuentaDeUsuario.png)

[Fuente editable · Estados de la Cuenta de Usuario](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Estados_CuentaDeUsuario.wsd)

### 7.2 Estados de la Sesión de Usuario
Modela el ciclo de vida de una sesión individual desde el estado `SinSesion`, pasando por `Autenticando` y `Activa`, hasta su finalización en `Cerrada` o `Expirada`.

![Diagrama de Estados - Sesión de Usuario](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Estados_InicioDeSesion.png)

[Fuente editable · Estados de la Sesión de Usuario](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Estados_InicioDeSesion.wsd)

---

## 8. Diagramas de Secuencia

### 8.1 Secuencia UC-01: Iniciar Sesión
![Diagrama de Secuencia - Iniciar Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Secuencia_Iniciar_Sesion.png)

[Fuente editable · Secuencia Iniciar Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_secuencia_iniciar_sesion.wsd)

### 8.2 Secuencia UC-02: Cerrar Sesión
![Diagrama de Secuencia - Cerrar Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Secuencia_Cerrar_Sesion.png)

[Fuente editable · Secuencia Cerrar Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_secuencia_cerrar_sesion.wsd)

### 8.3 Secuencia UC-03: Cambiar Contraseña
![Diagrama de Secuencia - Cambiar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Secuencia_Cambiar_Contraseña.png)

[Fuente editable · Secuencia Cambiar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_secuencia_cambiar_contrasena.wsd)

### 8.4 Secuencia UC-04: Recuperar Contraseña
![Diagrama de Secuencia - Recuperar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Secuencia_Recuperar_Contraseña.png)

[Fuente editable · Secuencia Recuperar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_secuencia_recuperar_contrasena.wsd)

---

## 9. Diagramas de Actividades

### 9.1 Actividad UC-01: Iniciar Sesión
![Diagrama de Actividades - Iniciar Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Actividad_Iniciar_Sesion.png)

[Fuente editable · Actividad Iniciar Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_actividad_iniciar_sesion.wsd)

### 9.2 Actividad UC-02: Cerrar Sesión
![Diagrama de Actividades - Cerrar Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Actividad_Cerrar_Sesion.png)

[Fuente editable · Actividad Cerrar Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_actividad_cerrar_sesion.wsd)

### 9.3 Actividad UC-03: Cambiar Contraseña
![Diagrama de Actividades - Cambiar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Actividad_Cambiar_Contraseña.png)

[Fuente editable · Actividad Cambiar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_actividad_cambiar_contrasena.wsd)

### 9.4 Actividad UC-04: Recuperar Contraseña
![Diagrama de Actividades - Recuperar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Actividad_Recuperar_Contraseña.png)

[Fuente editable · Actividad Recuperar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Actividad_Recuperar_Contraseña.png)

---

## 10. Diagramas de Componentes

### 10.1 Componentes UC-01: Iniciar Sesión
![Diagrama de Componentes - Iniciar Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Componentes_Iniciar_Sesion.png)

[Fuente editable · Componentes Iniciar Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_componentes_iniciar_sesion.wsd)

### 10.2 Componentes UC-02: Cerrar Sesión
![Diagrama de Componentes - Cerrar Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Componentes_Cerrar_Sesion.png)

[Fuente editable · Componentes Cerrar Sesión](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_componentes_cerrar_sesion.wsd)

### 10.3 Componentes UC-03: Cambiar Contraseña
![Diagrama de Componentes - Cambiar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Componentes_Cambiar_Contraseña.png)

[Fuente editable · Componentes Cambiar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_componentes_cambiar_contrasena.wsd)

### 10.4 Componentes UC-04: Recuperar Contraseña
![Diagrama de Componentes - Recuperar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_Componentes_Recuperar_Contraseña.png)

[Fuente editable · Componentes Recuperar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/e1_m1_componentes_recuperar_contrasena.wsd)

---

## 11. Diccionario de Datos

A partir del análisis de los casos de uso (UC-01–UC-04), los requerimientos funcionales y no funcionales, y los diagramas de estados, se documentan las estructuras de datos utilizadas por el Módulo de Inicio de Sesión.

### 1. Entidad: Usuarios

**Descripción:** Información necesaria para identificar y autenticar a los usuarios del Sistema de Gestión Escolar.

| Nombre del campo | Tipo de dato | Longitud / Precisión | Restricciones | Valor por defecto | Descripción y Regla de negocio |
|---|---|---|---|---|---|
| idUsuario | Identificador | — | Identificación del usuario | — | Identificador compartido con el Módulo de Alumnos. |
| Correo | Cadena | — | Correo institucional registrado | — | Credencial utilizada para iniciar sesión y recuperar la contraseña (RF-01, RF-06). |
| Contrasena | Hash | — | No almacenar en texto plano | — | Credencial utilizada para validar la identidad del usuario (RNF-01). |
| rol | Categoría | — | Perfil asignado al usuario | — | Determina el panel correspondiente al usuario (UC-01). |
| Estado de cuenta | Estado | — | Habilitada, Bloqueada, EnRecuperacion, Deshabilitada | Habilitada al ingresar al módulo | Determina la situación de acceso de la cuenta (RF-02, UC-04). |
| intentosFallidos | Entero | — | Bloqueo al tercer intento fallido consecutivo | — | Contador que se reinicia después de una autenticación exitosa (RF-02, UC-01). |

### 2. Entidad: Sesiones

**Descripción:** Información utilizada para controlar las sesiones generadas después de una autenticación exitosa (RF-03, RF-04).

| Nombre del campo | Tipo de dato | Longitud / Precisión | Restricciones | Valor por defecto | Descripción y Regla de negocio |
|---|---|---|---|---|---|
| idSesion | Identificador | — | Único | — | Identifica la sesión y se invalida al cerrarla (UC-02). |
| Estado de sesión | Estado | — | Activa, Cerrada, Expirada | Activa al crearse | Estado de una sesión generada (RF-03, RF-04). |
| Tiempo de inactividad | Tiempo | Minutos | Límite de 15 minutos | — | Determina la expiración automática (RF-03). |
| Token de sesión | Token | — | Se invalida al cerrar sesión | — | Mantiene el acceso durante la sesión (RF-04). |

### 3. Entidad: TokensRecuperacion

**Descripción:** Información utilizada para recuperar la contraseña mediante correo institucional (RF-06).

| Nombre del campo | Tipo de dato | Longitud / Precisión | Restricciones | Valor por defecto | Descripción y Regla de negocio |
|---|---|---|---|---|---|
| Token de recuperación | Código | — | Único y temporal | — | Código enviado al correo registrado (UC-04). |
| Vigencia del token | Tiempo | — | Vigencia limitada | — | Se valida antes de restablecer la contraseña (UC-04). |

### 4. Entidad: BitacoraAcceso

**Descripción:** Registro histórico e inmutable de los eventos de autenticación (RF-07, RNF-03).

| Nombre del campo | Tipo de dato | Longitud / Precisión | Restricciones | Valor por defecto | Descripción y Regla de negocio |
|---|---|---|---|---|---|
| idRegistro | Identificador | — | Único | — | Identificador del evento de auditoría. |
| Fecha y hora | Temporal | — | Registro exacto | — | Momento en que ocurrió el evento. |
| Dirección IP | Dirección de red | — | IP de origen | — | Permite la trazabilidad del evento. |
| Tipo de evento | Categoría | — | Inicio de sesión, bloqueo, cierre, cambio o recuperación de contraseña | — | Clasifica la operación registrada. |
| exito | Booleano | — | Verdadero o falso | — | Resultado de la operación. |

> **Nota:** Los tipos de datos son conceptuales. Los guiones indican información no especificada en la documentación. Las denominaciones descriptivas no representan nombres físicos de columnas confirmados.

### Criterios de Calidad de Datos

* **Seguridad:** Almacenamiento de contraseñas mediante hash unidireccional, nunca en texto plano (RNF-01).
* **Privacidad:** No revelar si un correo está registrado durante la recuperación de contraseña (RNF-02).
* **Trazabilidad:** Registrar identificador único, fecha y hora, dirección IP, tipo de evento y resultado (RNF-03).
* **Consistencia:** Bloqueo al tercer intento fallido consecutivo y expiración de sesión tras 15 minutos de inactividad (RF-02, RF-03).
* **Validez:** Validar credenciales, contraseña actual y vigencia del token según las condiciones de cada caso de uso.

---

## 12. Autorización y Permisos del Módulo

Todos los perfiles heredan de la clase base `Usuario` las operaciones de autenticación y gestión de sesiones, sujetas a las precondiciones de cada caso de uso.

| Operación / Caso de Uso | Alumno | Profesor | Coordinador académico | Personal de control escolar | Administrador escolar | Directivo |
|---|---|---|---|---|---|---|
| UC-01: Iniciar sesión (RF-01) | Permitido | Permitido | Permitido | Permitido | Permitido | Permitido |
| UC-02: Cerrar sesión (RF-04) | Permitido | Permitido | Permitido | Permitido | Permitido | Permitido |
| UC-03: Cambiar contraseña (RF-05) | Permitido | Permitido | Permitido | Permitido | Permitido | Permitido |
| UC-04: Recuperar contraseña (RF-06) | Permitido | Permitido | Permitido | Permitido | Permitido | Permitido |

### Permisos según la autenticación

| Operación / Caso de Uso | Usuario con sesión activa | Usuario sin sesión activa |
|---|---|---|
| UC-01: Iniciar sesión | Denegado según precondición | Permitido con cuenta habilitada y credenciales válidas. |
| UC-02: Cerrar sesión | Permitido | Denegado |
| UC-03: Cambiar contraseña | Permitido previa validación de la contraseña actual. | Denegado |
| UC-04: Recuperar contraseña | No especificado | Permitido con cuenta habilitada y acceso al correo institucional registrado. |

### Restricciones de acceso

* Una cuenta bloqueada o deshabilitada no puede iniciar sesión.
* Una sesión cerrada o expirada no permite acceder al sistema.
* El cambio de contraseña requiere validar la contraseña actual.
* La recuperación de contraseña requiere validar el token enviado al correo institucional.
* El alta de cuentas, la asignación de roles y la reactivación administrativa corresponden a Gestión de Usuarios, operado por el Administrador escolar.

Los permisos específicos de las operaciones académicas y administrativas corresponden a cada módulo del sistema.

---

## 13. Integración con Otros Módulos

El Módulo de Inicio de Sesión proporciona la autenticación, identificación del usuario y gestión de sesiones necesarias para acceder a los módulos académicos y administrativos del Sistema de Gestión Escolar.

### Dependencias del módulo

| Módulo relacionado / Componente | Tipo de interacción | Datos intercambiados |
|---|---|---|
| Gestión de Usuarios | Dependencia funcional | Cuentas previamente registradas, credenciales, roles y estados de cuenta. |
| BD_Escolar | Consulta / Actualización | Usuarios, Sesiones, TokensRecuperacion y BitacoraAcceso. |
| ServicioCorreoSMTP | Envío | Correo institucional y token temporal de recuperación (UC-04). |

### Integración con los demás módulos

| Módulo relacionado | Tipo de interacción | Datos intercambiados |
|---|---|---|
| Alumnos (Equipo 1) | Herencia / Precondición | Usuario (idUsuario, correoInstitucional, activo), rol y sesión autenticada. |
| Periodo escolar (Equipo 2) | Autorización por actor, pendiente de confirmar | Identidad y rol del usuario. |
| Inscripciones (Equipo 2) | Autorización por actor, pendiente de confirmar | Identificación del Alumno y de los actores administrativos. |
| Profesores (Equipo 3) | Identificación / Precondición | Identidad del Profesor autenticado y vínculo entre cuenta y perfil. |
| Materias (Equipo 4) | Precondición | Sesión autenticada del usuario. |
| Calendario de exámenes (Equipo 5) | Autenticación / Autorización | Identidad y rol activo del usuario. |
| Asignación de aulas (Equipo 5) | Autorización por actor, pendiente de confirmar | Identidad y rol del usuario. |
| Registro de calificaciones (Equipo 6) | Precondición / Autorización | Sesión iniciada y rol del usuario. |
| Catálogo de exámenes (Equipo 6) | Precondición | Sesión iniciada del usuario. |

### Consideraciones de integración

* Inicio de Sesión depende de Gestión de Usuarios para disponer de cuentas previamente registradas. El equipo responsable está pendiente de confirmar.
* El Módulo de Alumnos utiliza los atributos heredados de `Usuario`. Debe unificarse la nomenclatura de `Correo` y `correoInstitucional`, así como la relación de `activo` con los estados de cuenta.
* El vínculo entre la cuenta de usuario y el perfil del Profesor deberá validarse entre los equipos 1 y 3.
* Las dependencias de autenticación de Periodo escolar, Inscripciones y Asignación de aulas se identificaron a partir de sus actores y permisos, por lo que requieren confirmación con los equipos correspondientes.
* Inicio de Sesión no requiere consultar los datos académicos de los demás módulos para validar las credenciales.

Cada módulo es responsable de aplicar sus propias reglas de negocio y permisos específicos, mientras que Inicio de Sesión proporciona la autenticación y gestión de sesiones del usuario.

---

## 11. Glosario de Términos

* **Autenticación:** Proceso mediante el cual el sistema verifica que las credenciales (`Correo` y `Contrasena`) proporcionadas por un `Usuario` coinciden con un registro válido y habilitado en `BD_Escolar`.
* **Bitácora de Acceso (`BitacoraAcceso`):** Registro histórico e inmutable de auditoría donde se almacenan todos los eventos críticos de seguridad (inicios de sesión exitosos o fallidos, cierres, bloqueos, cambios y recuperaciones de contraseña), incluyendo fecha, hora y dirección IP.
* **Bloqueo Preventivo:** Mecanismo de defensa que restringe temporalmente el acceso a una cuenta (cambiando su estado a `Bloqueada`) cuando se detectan tres (3) intentos fallidos consecutivos de inicio de sesión.
* **Credenciales:** Conjunto de datos confidenciales (`Correo` institucional y `Contrasena`) que identifican y validan a un usuario dentro del sistema escolar.
* **Expiración de Sesión:** Finalización automática de una sesión activa cuando transcurre el tiempo máximo permitido de inactividad (15 minutos), obligando al usuario a autenticarse nuevamente.
* **Hash Criptográfico:** Cadena alfanumérica de longitud fija generada mediante un algoritmo matemático unidireccional a partir de una contraseña en texto plano, garantizando que la clave original no pueda ser leída ni reconstruida desde la base de datos.
* **Sesión (`Sesion`):** Instancia temporal creada por el servidor tras una autenticación exitosa que mantiene el estado de acceso del usuario (`Activa`, `Cerrada` o `Expirada`) mientras navega entre los distintos módulos del sistema.
* **Token de Recuperación:** Código único y temporal con vigencia limitada enviado al correo electrónico registrado del usuario para autorizar el restablecimiento seguro de una contraseña olvidada.
* **Usuario (`Usuario`):** Entidad base generalizada en el diagrama de herencia del sistema que agrupa los atributos y métodos de autenticación compartidos por todos los perfiles institucionales (Alumnos, Profesores, Administradores, Coordinadores, Control Escolar y Directivos).

---

## 12. Abreviaturas y Acrónimos

| Abreviatura / Acrónimo | Significado | Contexto de Uso en el Módulo |
| :--- | :--- | :--- |
| **BD** | Base de Datos | Repositorio central de persistencia (`BD_Escolar`) donde residen las tablas `Usuarios`, `Sesiones`, `TokensRecuperacion` y `BitacoraAcceso`. |
| **CU / UC** | Caso de Uso (*Use Case*) | Identificador funcional de los procesos principales del módulo (`UC-01` a `UC-04`). |
| **ID** | Identificador Único | Clave primaria que distingue registros específicos (`idSesion`, `idRegistro`). |
| **IP** | Protocolo de Internet (*Internet Protocol*) | Dirección de red del dispositivo cliente registrada en `BitacoraAcceso` para trazabilidad de seguridad. |
| **RF** | Requerimiento Funcional | Especificación de comportamiento obligatorio del módulo (`RF-01` a `RF-07`). |
| **RNF** | Requerimiento No Funcional | Criterio de calidad, seguridad y privacidad del módulo (`RNF-01` a `RNF-03`). |
| **SMTP** | Protocolo Simple de Transferencia de Correo (*Simple Mail Transfer Protocol*) | Servicio utilizado por `ServicioCorreoSMTP` para enviar tokens temporales de recuperación de contraseña. |
| **UI** | Interfaz de Usuario (*User Interface*) | Componentes visuales de interacción (`VistaLogin`, `MenuNavegacion`, `VistaPerfilUsuario`, `VistaRecuperacionContrasena`). |
| **UML** | Lenguaje Unificado de Modelado (*Unified Modeling Language*) | Estándar empleado para construir los diagramas estructurales y de comportamiento del módulo. |

---

## 13. Referencias

- PlantUML Documentation. (2025). *PlantUML Language Reference Guide*. https://plantuml.com/
