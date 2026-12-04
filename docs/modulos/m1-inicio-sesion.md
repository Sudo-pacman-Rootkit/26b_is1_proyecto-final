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

### Integración con el perfil docente

Inicio de sesión valida `idSesion` y entrega a Profesores la identidad autenticada mediante `idUsuario`, el identificador interno y estable de la cuenta, junto con los roles vigentes. Si la sesión es inválida o expiró, se rechaza la solicitud. El correo institucional se usa para autenticar y verificar la cuenta durante el alta, pero el vínculo se resuelve por `idUsuario` en cada operación.

**Alta del vínculo.** El Administrador escolar selecciona una cuenta institucional activa con rol Profesor y un registro docente activo. Verifica que correspondan a la misma persona antes de confirmar. Profesores guarda el vínculo entre `idUsuario` y el identificador interno del registro docente, con unicidad en ambos extremos. Si uno ya está asociado a otro registro o cuenta, se rechaza el alta completa. No se crea un vínculo automático por coincidencia de correo ni al iniciar sesión.

**Uso del vínculo.** Profesores comprueba el rol y el estado del registro en cada solicitud. CU-05 consulta solo el perfil de la cuenta autenticada. CU-06 permite modificar solo el teléfono de contacto. Si la cuenta carece de vínculo, el registro no existe o está dado de baja, ambas operaciones se rechazan. La baja conserva el vínculo y el historial y no modifica otros roles de la cuenta.

**Comprobación.** Verificar que un cambio de correo no rompa el vínculo, que un segundo vínculo con la misma cuenta o registro se rechace y que una sesión todavía válida no permita consultar ni actualizar un perfil dado de baja.

[Consultar las reglas del módulo de Profesores](m3-profesores.md#vínculo-y-permisos-del-perfil-docente).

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

Las fuentes enlazadas corresponden a las imágenes publicadas.

### Diagrama de Casos de Uso
* **Archivo fuente PlantUML:** [`e1_m1_iniciodesion_casos_uso.uml`](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dcu.wsd)

![Diagrama de Casos de Uso - Inicio de Sesión](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dcu.png)

---

### Especificación de Casos de Uso

#### CU-01: Iniciar Sesión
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

#### CU-02: Cerrar Sesión
* **Actor:** `Usuario`
* **Componente de Interfaz:** `MenuNavegacion`
* **Descripción:** Finaliza de manera segura la sesión activa del usuario actual.
* **Precondiciones:** El usuario debe contar con una `Sesion` en estado `Activa`.
* **Flujo Principal:**
  1. El `Usuario` despliega `MenuNavegacion` y selecciona el botón `"Cerrar sesión"`.
  2. `ControladorAutenticacion` invalida el identificador de sesión (`idSesion`) en `BD_Escolar`, cambiando su estado a `Cerrada`.
  3. Se registra el cierre en `BitacoraAcceso`.
  4. Se destruye el token local y se redirige al usuario a `VistaLogin`.

#### CU-03: Cambiar Contraseña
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

#### CU-04: Recuperar Contraseña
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

![Diagrama de Contexto Nivel 0 - Inicio de Sesión](../architecture/diagrams/nivel-0-contexto/e1_m1_Contexto_N0.png)

### Diagrama de Contexto Nivel 1

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-contexto.wsd)

![Diagrama de Contexto Nivel 1 - Inicio de Sesión](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-contexto.png)

---

## 6. Diagrama de Clases del Módulo

Modela la estructura estática del módulo, incluyendo los atributos y métodos de `Usuario`, la gestión de instancias en `Sesion`, la lógica central en `ControladorAutenticacion` y el historial de auditoría en `BitacoraAcceso`.


[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dcl.wsd)

![Diagrama de Clases - Inicio de Sesión](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dcl.png)

---

## 7. Diagramas de Estados

### 7.1 Estados de la Cuenta de Usuario
Modela el ciclo de vida de la cuenta dentro del alcance del módulo, iniciando en estado `Habilitada` (con los subestados `SinSesionActiva` y `ConSesionActiva`) y contemplando las transiciones hacia `Bloqueada`, `EnRecuperacion` y `Deshabilitada`.


[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-des-cuenta-usuario.wsd)

![Diagrama de Estados - Cuenta de Usuario](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-des-cuenta-usuario.png)

### 7.2 Estados de la Sesión de Usuario
Modela el ciclo de vida de una sesión individual desde el estado `SinSesion`, pasando por `Autenticando` y `Activa`, hasta su finalización en `Cerrada` o `Expirada`.


[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-des-sesion-usuario.wsd)

![Diagrama de Estados - Sesión de Usuario](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-des-sesion-usuario.png)

---

## 8. Diagramas de Secuencia

### 8.1 Secuencia CU-01: Iniciar Sesión

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu01.wsd)

![Diagrama de Secuencia - Iniciar Sesión](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu01.png)

### 8.2 Secuencia CU-02: Cerrar Sesión

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu02.wsd)

![Diagrama de Secuencia - Cerrar Sesión](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu02.png)

### 8.3 Secuencia CU-03: Cambiar Contraseña

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu03.wsd)

![Diagrama de Secuencia - Cambiar Contraseña](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu03.png)

### 8.4 Secuencia CU-04: Recuperar Contraseña

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu04.wsd)

![Diagrama de Secuencia - Recuperar Contraseña](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu04.png)

---

## 9. Diagramas de Actividades

### 9.1 Actividad CU-01: Iniciar Sesión

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu01.wsd)

![Diagrama de Actividades - Iniciar Sesión](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu01.png)

### 9.2 Actividad CU-02: Cerrar Sesión

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu02.wsd)

![Diagrama de Actividades - Cerrar Sesión](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu02.png)

### 9.3 Actividad CU-03: Cambiar Contraseña

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu03.wsd)

![Diagrama de Actividades - Cambiar Contraseña](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu03.png)

### 9.4 Actividad CU-04: Recuperar Contraseña

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu04.wsd)

![Diagrama de Actividades - Recuperar Contraseña](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu04.png)

---

## 10. Diagramas de Componentes

### 10.1 Componentes CU-01: Iniciar Sesión

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu01.wsd)

![Diagrama de Componentes - Iniciar Sesión](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu01.png)

### 10.2 Componentes CU-02: Cerrar Sesión

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu02.wsd)

![Diagrama de Componentes - Cerrar Sesión](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu02.png)

### 10.3 Componentes CU-03: Cambiar Contraseña

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu03.wsd)

![Diagrama de Componentes - Cambiar Contraseña](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu03.png)

### 10.4 Componentes CU-04: Recuperar Contraseña

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu04.wsd)

![Diagrama de Componentes - Recuperar Contraseña](../architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu04.png)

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
| **CU / UC** | Caso de Uso (*Use Case*) | Identificador funcional de los procesos principales del módulo (`CU-01` a `CU-04`). |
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
