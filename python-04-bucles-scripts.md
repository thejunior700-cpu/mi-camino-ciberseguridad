# Python – Bucles (for) y mi primer script en archivo

**Fecha:** 8 de diciembre de 2026
**Recurso:** Python 3 (intérprete y archivo con nano)

## Bucle for
El bucle `for` repite una acción varias veces. Con `range(5)` repite
del 0 al 4.

    for numero in range(5):
        print("Intento numero", numero)

En ciberseguridad sirve, por ejemplo, para recorrer una lista de
alertas y ver cuántos intentos de infiltración hubo.

## Recorrer una lista
Una lista son varios valores guardados entre corchetes `[ ]`. El `for`
los recorre uno por uno.

    usuarios = ["admin", "juan", "root", "invitado"]
    for usuario in usuarios:
        print("Usuario encontrado:", usuario)

## for + if
Combinando `for` con `if`, recorro una lista y tomo una decisión en
cada elemento. Ejemplo: un detector de intentos de login fallidos.

    intentos = [1, 3, 8, 2, 10]
    for cantidad in intentos:
        if cantidad >= 5:
            print("Alerta: cuenta con", cantidad, "intentos fallidos")
        else:
            print("Normal:", cantidad, "intentos")

## La sangría anidada (cajas dentro de cajas)
- `for` → nivel 0 (sin sangría), la caja grande
- `if` / `else` → nivel 1 (1 Tab), dentro del for y alineados entre sí
- `print` → nivel 2 (2 Tabs), dentro del if o del else

## Mi primer script en archivo
En vez de escribir en el intérprete, escribí el programa en un archivo:
1. `nano deteccion.py` → abre el editor
2. Escribo el código
3. Guardar: Ctrl + O, después Enter
4. Salir: Ctrl + X
5. Ejecutar: `python3 deteccion.py`

## Glosario
- *bucle (for)* = repite una acción varias veces
- *range(n)* = genera números del 0 al n-1
- *lista* = varios valores entre corchetes [ ]
- *sangría anidada* = niveles de Tab según qué va dentro de qué
- *nano* = editor de texto en la terminal
- *script* = programa guardado en un archivo .py
