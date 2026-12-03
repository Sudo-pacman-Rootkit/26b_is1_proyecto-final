@startuml
' ESTILO HOMOLOGADO EQUIPO 1
skinparam shadowing false
skinparam roundcorner 10
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam ArrowColor #1B365D
skinparam ArrowFontColor #1B365D
skinparam activity {
    BackgroundColor #DBEAFE
    BorderColor #1D4ED8
    FontColor #1E3A8A
    DiamondBackgroundColor #FEF3C7
    DiamondBorderColor #D97706
}

title Actividad - UC-04: Recuperar Contraseña

|Usuario|
start
:Acceder a VistaRecuperacionContrasena;
:Ingresar Correo institucional y presionar "Enviar código";

|Sistema|
:Buscar Correo en BD_Escolar;
if (¿Correo registrado y cuenta Habilitada?) then (Sí)
    :Cambiar estado de cuenta a "EnRecuperacion";
    :Generar y guardar token temporal con expiración;
    :Enviar código de verificación al Correo;
    |Usuario|
    :Ingresar código recibido y nueva contraseña;
    :Presionar botón "Restablecer contraseña";
    |Sistema|
    if (¿Token válido y vigente?) then (Sí)
        :Generar nuevo hash y actualizar Contrasena;
        :Restaurar estado de cuenta a "Habilitada";
        :Registrar recuperación en BitacoraAcceso;
        |Usuario|
        :Visualizar confirmación y volver a VistaLogin;
        stop
    else (No)
        |Usuario|
        :Visualizar error de código inválido o expirado;
        stop
    endif
else (No)
    |Usuario|
    :Visualizar mensaje informativo genérico;
    stop
endif
@enduml
