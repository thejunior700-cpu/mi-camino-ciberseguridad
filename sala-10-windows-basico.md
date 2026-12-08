# Conceptos básicos de Windows (TryHackMe)

**Fecha:** 8 de diciembre de 2026
**Plataforma:** TryHackMe – Pre Security (módulo Sistemas Operativos)

## De qué trató
Vimos lo básico del sistema operativo Windows, explorando un Windows
Server 2019 como un empleado en su primer día.

## Tipos de cuenta
- **Invitado:** acceso mínimo.
- **Estándar:** uso diario.
- **Administrador:** control total del sistema.

## Escritorio y barra de tareas
- **Escritorio:** el área de trabajo principal.
- **Barra de tareas:** da acceso a las apps, el menú Inicio, la
  búsqueda, el reloj y las notificaciones.

## Herramientas integradas
Explorador de archivos, Bloc de notas, Calculadora, etc.

## Información del sistema
En "Acerca de tu PC" (Configuración) vi el nombre del equipo, la RAM
y la versión de Windows.

## Gestión de archivos
Windows usa una estructura de carpetas jerárquica, y el Explorador de
archivos sirve para navegarla. La ruta se ve así: `C:\Users\` — con
**barra invertida** `\`, distinto de Linux, que usa la barra normal
`/` (ej. `/home/user`).

## Instalar, actualizar y desinstalar apps
- **Microsoft Store:** la opción más segura y controlada.
- **Desde internet:** descargando archivos `.exe` o `.msi`.
- **Windows Update:** para actualizar el sistema.
- **Desinstalar:** desde el Panel de control.

## Configuración vs Panel de control
- **Configuración:** la app moderna.
- **Panel de control:** la interfaz vieja, que todavía se usa para
  cosas específicas.

## Administrador de tareas
Sirve para ver los procesos, el rendimiento (CPU, memoria), los
usuarios conectados, etc.

## Seguridad nativa de Windows
- **Seguridad de Windows (Defender):** antivirus con protección contra
  virus, firewall y control de apps. Hice un escaneo que detectó un
  archivo de prueba (EICAR).
- **Firewall de Windows Defender:** controla el tráfico de red, con
  perfiles Dominio, Privado y Público.

## Glosario
- *cuenta (invitado/estándar/administrador)* = niveles de permiso de usuario
- *Explorador de archivos* = herramienta para navegar carpetas en Windows
- *Configuración / Panel de control* = interfaces para ajustar el sistema
- *Administrador de tareas* = ver procesos y rendimiento
- *EICAR* = archivo de prueba inofensivo para testear antivirus
- *perfiles de firewall* = Dominio, Privado, Público
