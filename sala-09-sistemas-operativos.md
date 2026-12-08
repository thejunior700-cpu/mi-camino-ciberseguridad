# Introducción a los Sistemas Operativos (TryHackMe)

**Fecha:** 8 de diciembre de 2026
**Plataforma:** TryHackMe – Pre Security

## Qué es un sistema operativo (SO)
Es el software principal que coordina todo entre el usuario, las
aplicaciones y el hardware. Es como el "administrador invisible".
Funciona en capas: usuario → aplicaciones → sistema operativo →
hardware.

## Espacio del kernel vs espacio de usuario
- **Kernel:** tiene acceso directo y total al hardware, es
  privilegiado.
- **Espacio de usuario:** las apps corren acá, restringidas, y tienen
  que pedirle al kernel (hacer una "llamada al sistema") para que les
  dé permiso.

Esa separación da seguridad y estabilidad.

## Funciones del SO
Gestión de procesos, de memoria, de archivos, de usuarios y de
dispositivos.

## Seguridad del SO
Autenticación, permisos, aislamiento y protección del sistema.

## GUI vs CLI
- **GUI (interfaz gráfica):** ventanas, íconos, clics. Más visual y
  fácil.
- **CLI (línea de comandos):** texto, más rápida y precisa. La usan
  los usuarios técnicos (admins, analistas) por el control que da.

## Tipos de SO
- Escritorio (computadoras personales)
- Servidor
- Móvil
- Embebido (electrodomésticos, IoT)
- Virtual / nube (máquinas virtuales)

## La parte práctica
Usé el System Monitor en un Ubuntu MATE para ver:
- La versión: Ubuntu 24.04
- La memoria: 1.9 GiB
- El tipo de sistema de archivos: ext4

También navegué por las carpetas de Home para encontrar una bandera
(flag).

## Glosario
- *SO (sistema operativo)* = software que coordina usuario, apps y hardware
- *kernel* = núcleo del SO, con acceso total al hardware
- *llamada al sistema (system call)* = cuando una app le pide algo al kernel
- *GUI / CLI* = interfaz gráfica / línea de comandos
- *ext4* = un tipo de sistema de archivos de Linux
- *flag (bandera)* = código con formato THM{...} que prueba que completaste una tarea
