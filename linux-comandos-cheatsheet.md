# Cheat-sheet: comandos de Linux (terminal)

Referencia de los comandos que aprendí practicando en Bandit
(OverTheWire). Organizados por para qué sirven.

## Orientarme (dónde estoy y qué hay)
| Comando | Qué hace |
|---------|----------|
| `pwd` | Muestra la carpeta actual (print working directory) |
| `ls` | Lista archivos y carpetas |
| `ls -a` | Lista también los ocultos (empiezan con `.`) |
| `ls -l` | Formato largo: permisos, dueño, tamaño, fecha |
| `cd carpeta` | Entra a una carpeta |
| `cd ..` | Sube un nivel (carpeta padre) |
| `cd ~` o `cd` | Va a mi carpeta personal (home) |
| `cd -` | Vuelve a la carpeta anterior |

## Leer archivos
| Comando | Qué hace |
|---------|----------|
| `cat archivo` | Muestra el contenido de un archivo |
| `cat ./-archivo` | Lee un archivo cuyo nombre empieza con `-` |
| `cat "con espacios"` | Lee un archivo con espacios en el nombre |
| `file archivo` | Dice de qué tipo es (texto, datos binarios, etc.) |

## Buscar
| Comando | Qué hace |
|---------|----------|
| `find / -size 33c` | Busca archivos de un tamaño exacto (en bytes) |
| `find / -name "*.txt"` | Busca por nombre (con comodín `*`) |
| `find / -user X -group Y` | Busca por dueño y grupo |
| `... 2>/dev/null` | Esconde los errores de "permiso denegado" |
| `grep palabra archivo` | Busca un texto DENTRO de un archivo |

## Procesar y combinar texto
| Comando | Qué hace |
|---------|----------|
| `comando1 \| comando2` | Pipe: pasa la salida de uno al siguiente |
| `sort` | Ordena las líneas |
| `uniq -u` | Muestra solo las líneas que NO se repiten |
| `strings archivo` | Saca el texto legible de un archivo binario |

## Conexión remota
| Comando | Qué hace |
|---------|----------|
| `ssh user@servidor -p 2220` | Conectarse a un servidor remoto |
| `exit` | Cerrar la sesión y volver a mi máquina |

## Atajos y símbolos útiles
| Elemento | Qué hace |
|----------|----------|
| Tecla **Tab** | Autocompleta nombres (evita errores de tipeo) |
| **Ctrl + C** | Cancela un comando trabado |
| `.` | La carpeta actual |
| `..` | La carpeta de arriba (padre) |
| `./` | "En esta carpeta" |
| `*` | Comodín: "cualquier cosa" |
| `\|` | Pipe: conecta comandos |

## Ejemplos combinados reales
    strings data.txt | grep =        # texto legible que tenga "="
    sort data.txt | uniq -u          # la única línea que no se repite
    find / -user bandit7 -size 33c 2>/dev/null   # buscar por dueño y tamaño
