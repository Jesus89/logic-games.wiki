## Enunciado

> ### En la isla de los caballeros y los escuderos se encuentran dos habitantes: A y B.<br>A dice, «O yo soy un escudero o en caso contrario dos más dos es igual a cinco». ¿Qué concluirías?

<br>

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/2/img/2.png)

## Descripción formal

Definimos Escudero = 0 y Caballero = 1 [(+info)](TODO).

<br>

> **En la isla de los caballeros y los escuderos se encuentran dos habitantes: A y B.**

Tenemos dos parámetros de entrada A y B.

<br>

> **A dice, «O yo soy un escudero o en caso contrario dos más dos es igual a cinco».**

A dice una única frase P, por lo tanto, basado en el contexto del acertijo de deduce que [(+info)](TODO):

A ↔ P

Definimos la frase P como «O yo soy un escudero o en caso contrario dos más dos es igual a cinco». La frase será verdadera (1) cuando una de las dos condiciones sea verdadera. Claramente la segunda condición "dos más dos es igual a cinco" es falsa, un 0 lógico. Por lo tanto la ecuación es:

A: P = ¬A ∨ 0

## Circuito digital

**Entradas y salidas**

En el problema tenemos dos entradas (personajes) representados por **A y B**. Asociamos las entradas a los LEDs LED0 y LED1 respectivamente para visualizar el estado. Además, añadimos una señal **S** conectada al LED7 que se activará cuando el circuito encuentre una solución.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/2/img/2-0.png)

**A ↔ P**

La operación bicondicional se implementa mediante una **puerta XNOR** [(+info)](TODO). En esta puerta asocia al personaje con su frase.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/2/img/2-1.png)

**A: P = ¬A ∨ 0**

Vamos a representar la ecuación de disyunción entre ¬A,0 con una **puerta OR** [(+info)](TODO).

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/2/img/2-2.png)

Incluimos una **puerta NOT** para definir la subecuación ¬A.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/2/img/2-3.png)

Finalmente añadimos un **0 lógico** para representar la segunda codición de la frase.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/2/img/2-4.png)

[Descargar circuito final en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/2/2.ice)

## Resolución en FPGA

Para resolver el circuito añadimos un bloque que comprueba todas las posibilidades y encuentra la solución o soluciones correctas [(+info)](TODO). Sintetizamos este circuito en la FPGA.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/2/img/2_test.png)

[Descargar circuito de pruebas en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/2/2_test.ice)

## Solución

Al sintetizar y descargar el circuito el contador llega al final con la señal **S** (LED7) apagado.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/1/img/1_fpga.png)

El enunciado es imposible ya que contiene una contradicción (P=¬A). Ningún habitante puede decir «Yo soy un escudero». Esto significa que **el enunciado está mal planteado**.

## Conclusiones

* Un **0 lógico** representa una **señal no activa**
* Una **contradicción (⊥)** es una **incompatibilidad entre dos o más proposiciones**

## Referencias

* Raymond Smuyllan, *¿Cómo se llama este libro? Capítulo 3: Caballeros y Escuderos* [30] (1989) Ediciones Cátedra, S.A. [\[1\]](https://es.wikipedia.org/wiki/Raymond_Smullyan)