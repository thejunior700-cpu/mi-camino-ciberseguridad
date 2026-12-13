# Detector de intentos de fuerza bruta

Un script en Python que analiza un log de inicios de sesión, cuenta los intentos 
fallidos por cada IP y marca como sospechosas las que superan un límite.

## ¿Qué problema resuelve?

Un ataque de fuerza bruta es cuando alguien prueba muchísimas contraseñas seguidas 
para entrar a una cuenta. Eso deja un rastro: un montón de inicios de sesión 
fallidos desde la misma IP. Este detector sirve para encontrar ese patrón 
automáticamente, en vez de revisar los logs a ojo uno por uno.

## ¿Cómo funciona?

Trabajamos con un log de prueba de 11 registros: 2 inicios de sesión exitosos y 
9 fallidos (8 de ellos concentrados en una sola IP).

La idea es que el detector separe e identifique las IPs según cómo actúan:

1. Lee el archivo de logs.
2. Se queda solo con las líneas de intentos FALLIDOS (ignora los exitosos).
3. Cuenta cuántos fallos tuvo cada IP.
4. Marca como sospechosa a la IP que supera el límite.

Por ejemplo: si una IP intentó iniciar sesión muchas veces y siempre falló, 
mientras que otras entraban al primer o segundo intento, la de muchos fallos se 
reconoce como amenaza. El límite lo defino yo (pueden ser 5, 10, etc.).

## El núcleo del detector

Esta es la parte clave: recorre el conteo de cada IP y marca las que superan el límite.

```python
for ip, cantidad in conteo.items():
    if cantidad >= LIMITE:
        print("ALERTA: " + ip + " - SOSPECHOSA")
```

## Lo que aprendí

Comandos de Python para leer y procesar archivos:

- `open()` y `with` para abrir el archivo.
- `.strip()` para limpiar el texto.
- `.split()` para partir cada línea en pedazos.
- Los **diccionarios** para contar (clave = IP, valor = cantidad de fallos).
- `.items()` para recorrer el diccionario.

Y el concepto clave de analista: el **umbral (LIMITE)** y su equilibrio **TP/FP**. 
Si lo pongo muy bajo, marco como ataque a usuarios que solo se equivocaron 
(falsos positivos). Si lo pongo muy alto, se me escapan ataques reales.

## Cómo usarlo

Se corre con:

    python3 detector.py

El script lee el archivo `registros.log` (que contiene los intentos de login) y 
muestra en pantalla qué IPs son sospechosas y cuáles están OK. El código con toda 
la lógica está en `detector.py`.

## Posibles mejoras a futuro

- Ampliar la cantidad y variedad de IPs en el log.
- Crear un segundo proyecto tipo "atacante vs defensor", donde uno genere los 
  ataques y el otro los detecte, para ver cómo interactúan y analizar la seguridad 
  desde los dos puntos de vista (ofensivo y defensivo).
