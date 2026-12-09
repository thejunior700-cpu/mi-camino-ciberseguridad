# Python – Bucle while

**Fecha:** 9 de diciembre de 2026
**Recurso:** Python 3 (intérprete)

## Qué aprendí
El `while` es una instrucción que repite mientras una condición sea
verdadera. Es útil cuando no sé de antemano cuántas vueltas van a ser
(a diferencia del `for`, que es para una cantidad definida).

## El contador
Le pongo un contador: una variable que voy sumando en cada vuelta.

    intentos = intentos + 1

Esto hace que en algún momento la condición se vuelva falsa y el bucle
pare.

## Bucle infinito
Si la condición nunca cambia, el bucle se repite para siempre (bucle
infinito). Se corta con Ctrl+C, pero es mejor evitarlo asegurándose de
que la condición pueda volverse falsa.

## for vs while
- **for:** para una cantidad definida de veces.
- **while:** mientras se cumpla una condición.

## El ejemplo
Un mini-simulador de bloqueo de cuenta tras 3 intentos de login:

    intentos = 0
    while intentos < 3:
        print("Intento de login...")
        intentos = intentos + 1
    print("Cuenta bloqueada despues de 3 intentos")

## Glosario
- *while* = repite mientras una condición sea verdadera
- *contador* = variable que voy sumando en cada vuelta
- *bucle infinito* = cuando la condición nunca se vuelve falsa (se corta con Ctrl+C)
