# Sala: Conceptos básicos de la CLI de Linux (TryHackMe)

En la sala de hoy, donde aprendí el concepto de la CLI de Linux, fue como una 
simulación en la que era mi primer día de trabajo y tenía que empezar a 
familiarizarme con la terminal de Linux, con el sistema de archivos y demás. 
El supervisor que se suponía que me atendía me dejó una tarea que yo tenía que 
buscar dentro de la terminal.

## Moverme por el sistema de archivos

Me enseñó a moverme con unos comandos:

- `pwd` → para saber en qué carpeta estoy, es decir, dónde estoy ubicado.
- `ls` → para saber qué hay dentro de esa carpeta.
- `ls -l` → te muestra los detalles de las carpetas o archivos que se encuentran 
  dentro de la ubicación en la que estoy (permisos, tamaños, fechas).
- `ls -al` → además muestra los archivos ocultos que están donde estoy, los que 
  empiezan con un punto.
- `cd carpeta` → para moverme: entro a esa carpeta.
- `cd ..` → para subir un nivel.
- `cd` solo → me manda al principio, es decir, al home.

## Buscar y leer archivos

- `find ~ -name archivo.txt` → busca un archivo por nombre desde mi carpeta 
  personal (el `~` es el home).
- `cat archivo.txt` → para leer el contenido de texto de un archivo.

## Investigación del sistema (revisión rápida de la máquina)

Después hice una revisión rápida de la máquina con unos comandos:

- `whoami` → para averiguar con qué usuario estoy logueado.
- `uname -a` → para ver la versión del kernel, el nombre del host y la 
  arquitectura de la máquina. Ahí también se ve si la máquina está en la nube: 
  en mi caso era de Amazon (el sufijo `-aws`).
- `df -h` → para ver el espacio del disco. El `-h` lo hace legible para humanos: 
  en vez de mostrar todo en bytes, te lo pone en gigabytes y megabytes, más 
  fácil de leer.
- `cat /etc/os-release` → te muestra la distribución del sistema operativo. En 
  mi caso era Ubuntu 24.04.

## Mini desafío

Al final me pusieron un mini desafío sin paso a paso: tenía que encontrar un 
archivo que estaba oculto dentro de una carpeta de logs (una carpeta oculta), 
buscarlo con `find`, y leer su contenido con `cat` para después responder las 
preguntas. Lo resolví solo.

## Cierre

Siendo sincero, la terminal no me pareció intimidante porque ya tenía algo de 
base, pero fue un muy buen repaso para afianzar los comandos. Estas habilidades 
parecen sencillas, pero son la base de todo lo que viene: permisos, usuarios y 
grupos, procesos y, más adelante, herramientas de seguridad.
