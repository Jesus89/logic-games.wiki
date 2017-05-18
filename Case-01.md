## Intro

**¿Cómo podemos resolver un sencillo problema de lógica con una placa FPGA?**

El primer paso es traducir el problema de "texto humano" a descripciones formales basadas en _ceros_ y _unos_. Eso significa definir el problema en forma de **ecuaciones lógicas**. 

El segundo paso es representar estas ecuaciones lógicas en un circuito digital mediante **puertas lógicas** y los periféricos de la placa (botones, leds, ...) con los que poder hacer pruebas manualmente.

El último paso es añadir un **circuito de pruebas** que encuentre la solución, o soluciones, al problema planteado.

## Descripción del problema

> En una isla viven dos tipos de habitantes. Los _escuderos_ y los _caballeros_. Los caballeros siempre dicen la verdad, y los escuderos siempre mienten. Un día se encuentran dos habitantes: A y B. Y se produce la siguiente conversación:
>
> A afirma: "¡Eres un escudero!" y B responde "Eso es mentira".

Veamos cómo se puede traducir la definición de este sencillo problema a lógica binaria. A partir de ahora hay que cambiar el chip y pensar en uno/cero, True/False:

## Ecuaciones lógicas






