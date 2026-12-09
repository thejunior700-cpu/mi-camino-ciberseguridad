# Procesamiento de texto y codificaciones (Linux)

Comandos para leer datos que están ocultos, en binario o codificados.
Muy usados en seguridad, porque los atacantes esconden comandos o datos
en codificaciones para que no se vean a simple vista, y el analista los
tiene que decodificar.

## strings — sacar texto de un binario
Extrae solo el texto legible de un archivo que tiene datos binarios
(basura ilegible).

    strings data.txt
    strings data.txt | grep =    # combinado: texto legible que tenga "="

## base64 — codificar / decodificar
Base64 es una forma de representar datos como texto (letras, números y
a veces `=` al final). NO es encriptación: cualquiera lo revierte, solo
es una forma de "disfrazar" datos. Se ve así: `aG9sYQ==`.

    base64 -d data.txt     # -d = decode (decodificar)
    echo "hola" | base64   # codificar (para probar)

## tr — traducir / sustituir caracteres
Cambia unos caracteres por otros. Estructura: `tr 'grupo1' 'grupo2'`
(cada carácter del grupo1 se cambia por el del grupo2).

    tr 'A-Z' 'a-z'                      # mayúsculas a minúsculas
    tr -d ' '                           # borra los espacios (-d = delete)

### ROT13 con tr
ROT13 es un cifrado simple que rota cada letra 13 lugares (A→N, B→O...).
Aplicarlo dos veces devuelve el original.

    cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'

El `'A-Za-z'` son "todas las letras"; el `'N-ZA-Mn-za-m'` es la rotación
de 13 (fijo para ROT13).

## Idea clave
- **Codificar** (Base64, ROT13) NO es lo mismo que **encriptar**: la
  codificación se revierte fácil, no da seguridad real.
- Como analista, cuando veo texto raro o "disfrazado", pruebo
  decodificarlo (base64, ROT13) para ver qué dice de verdad.

## Glosario
- *strings* = extrae texto legible de un binario
- *base64 / base64 -d* = codificar / decodificar en Base64
- *tr* = traducir o sustituir caracteres
- *ROT13* = cifrado que rota las letras 13 lugares
- *codificar vs encriptar* = disfrazar datos (reversible) vs protegerlos de verdad
