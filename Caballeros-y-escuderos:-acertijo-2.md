## Enunciado

> ### En la isla de los caballeros y los escuderos se encuentran dos habitantes: A y B. A dice, «O yo soy un escudero o en caso contrario dos más dos es igual a cinco». ¿Qué concluirías?

<br>

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/2/img/2.png)

## Descripción formal

> **En la isla de los caballeros y los escuderos se encuentran dos habitantes: A y B.**

Tenemos dos parámetros de entrada A y B.

<br>

> **A dice, «O yo soy un escudero o en caso contrario dos más dos es igual a cinco».**

A dice una única frase P [[(+info)|Caballeros-y-escuderos:-introducción#descripción-formal]]:

A ↔ P

Definimos la frase P como «O yo soy un escudero o en caso contrario dos más dos es igual a cinco». La frase será verdadera (1) cuando una de las dos condiciones sea verdadera. Claramente la segunda condición "dos más dos es igual a cinco" es falsa, un 0 lógico. Por lo tanto la ecuación es:

A: P = ¬A ∨ 0

<br>

> **¿Qué concluirías?**

## Circuito digital

**Entradas y salidas**

Añadimos las entradas **A y B** (conectadas a LED0 y LED1, respectivamente) y una señal de salida **S** (conectada a LED7) que se activará cuando el circuito encuentre una solución.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/2/img/2-0.png)

**A ↔ P**

La operación bicondicional se implementa mediante una **puerta XNOR** [[(+info)|Home#xnor]].

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/2/img/2-1.png)

**A: P = ¬A ∨ 0**

Vamos a representar la ecuación de disyunción entre ¬A,0 con una **puerta OR** [[(+info)|Home#or]].

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/2/img/2-2.png)

Incluimos una **puerta NOT** [[(+info)|Home#not]] para definir la subecuación ¬A.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/2/img/2-3.png)

Finalmente añadimos un **0 lógico** para representar la segunda codición de la frase.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/2/img/2-4.png)

[Descargar circuito final en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/2/2.ice)

## Resolución en FPGA

Para resolver el circuito añadimos un bloque que comprueba todas las posibilidades y encuentra la solución o soluciones correctas [[(+info)|Caballeros-y-escuderos:-introducción#circuito-de-pruebas]]. Sintetizamos este circuito en la FPGA.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/2/img/2_test.png)

[Descargar circuito de pruebas en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/2/2_test.ice)

## Solución

Al sintetizar y descargar el circuito contador llega al final con la señal **S apagada**.

| No existen soluciones |
|:-:|
| ![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/FPGA/icezum/n110.png) |

El enunciado es imposible ya que contiene una contradicción (A ↔ ¬A). Ningún habitante puede decir «Yo soy un escudero». Esto significa que **el enunciado está incorrectamente planteado**.

## Conclusiones

* Un **0 lógico** representa una **señal no activa**
* Una **contradicción (⊥)** es una **incompatibilidad entre dos o más proposiciones**

## Referencias

* Raymond Smuyllan, *¿Cómo se llama este libro? Capítulo 3: Caballeros y Escuderos* [30] (1989) Ediciones Cátedra, S.A. [\[1\]](https://es.wikipedia.org/wiki/Raymond_Smullyan)

## [[Siguiente acertijo >|caballeros-y-escuderos:-acertijo-3]]