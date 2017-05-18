## Introducción

**¿Cómo podemos resolver un sencillo problema de lógica con una placa FPGA?**

El primer paso es traducir el problema de "texto humano" a descripciones formales basadas en _ceros_ y _unos_. Eso significa definir el problema en forma de **ecuaciones lógicas**. 

El segundo paso es representar estas ecuaciones lógicas en un circuito digital mediante **puertas lógicas** y los periféricos de la placa (botones, LEDs, ...) con los que poder hacer pruebas manualmente.

El último paso es añadir un **circuito de pruebas** que encuentre la solución, o soluciones, al problema planteado.

## Descripción del problema

> En una isla viven dos tipos de habitantes: los _escuderos_ y los _caballeros_. Los caballeros siempre dicen la verdad, y los escuderos siempre mienten. Un día se encuentran dos habitantes: A y B. Y se produce la siguiente conversación:
>
> A afirma: "¡Eres un escudero!" y B responde: "Eso es mentira".

Veamos cómo se puede definir este sencillo problema mediante lógica binaria. A partir de ahora hay que cambiar el chip y pensar en uno/cero, True/False:

## Ecuaciones lógicas

> En una isla viven dos tipos de habitantes:

¡Estupendo! Podemos asignar 0 a un tipo de habitante y 1 al otro.

> los _escuderos_ y los _caballeros_.

Vamos a definir que los _escuderos_ se representan con 0 y los _caballeros_ con 1.

> Los caballeros siempre dicen la verdad

Definimos que una frase es verdadera con 1 (y falsa con 0). Por lo tanto los caballeros (1) siempre dirán frases verdaderas (1).

> y los escuderos siempre mienten.

Por lo tanto los escuderos (0) siempre dirán frases falsas (0).

> Un día se encuentran dos habitantes: A y B.

Sabemos que tenemos dos "parámetros de entrada" A y B

> Y se produce la siguiente conversación:

¡Ahora vienen las ecuaciones!

> A afirma: "¡Eres un escudero!"

Definimos P como la frase "¡Eres un escudero!". Si la frase fuera verdadera P sería 1, si fuera falsa P sería 0.

Analizando la frase vemos que afirma que B es un escudero (0), es decir, que P es cierto (1) cuando B es 0. Y al contrario, P es falso (0) si B es 1. ¡P representa la operación de negación sobre B!. Es decir:

P = ¬B

> y B responde "Eso es mentira".

Definimos Q como la frase "Eso es mentira" dentro del contexto de la conversación. Igual que en el caso anterior, si Q es verdadera vale 1 y si es falsa vale 0.

Al analizar la frase se comprueba que está negando lo que dice A, que es P. Es decir:

Q = ¬P

Y ya hemos analizado el problema. Ahora llega el paso de representarlo en un circuito digital.

## Puertas lógicas






