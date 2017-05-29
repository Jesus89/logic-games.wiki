## Enunciado

> ### En la isla de los caballeros y los escuderos se encuentran dos habitantes: A y B. Supóngase que A dice, «O yo soy un escudero o B es un caballero». ¿Qué son A y B?

<br>

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/1/img/1.png)

## Descripción formal

> **En la isla de los caballeros y los escuderos se encuentran dos habitantes: A y B.**

Tenemos dos parámetros de entrada A y B.

<br>

> **Supóngase que A dice, «O yo soy un escudero o B es un caballero».**

A dice una única frase P [[(+info)|Caballeros-y-escuderos:-introducción#descripción-formal]]:

A ↔ P

Definimos la frase P como «O yo soy un escudero o B es un caballero». La frase será verdadera (1) cuando una de las dos condiciones, o las dos sean verdadera. Por tanto P será 1 cuando *A sea un escudero* **o** *B sea un caballero*:

A: P = ¬A ∨ B

<br>

> **¿Qué son A y B?**

## Circuito digital

**Entradas y salidas**

Añadimos las entradas **A y B** (conectadas a LED0 y LED1, respectivamente) y una señal de salida **S** (conectada a LED7) que se activará cuando el circuito encuentre una solución.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/1/img/1-0.png)

**A ↔ P**

La operación bicondicional se implementa mediante una **puerta XNOR** [[(+info)|Home#xnor]].

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/1/img/1-1.png)

**A: P = ¬A ∨ B**

Vamos a representar la ecuación de disyunción entre ¬A,B con una **puerta OR** [[(+info)|Home#or]].

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/1/img/1-2.png)

También incluimos una **puerta NOT** [[(+info)|Home#not]] para definir la subecuación ¬A.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/1/img/1-3.png)

[Descargar circuito final en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/1/1.ice)

## Resolución en FPGA

Para resolver el circuito añadimos un bloque que comprueba todas las posibilidades y encuentra la solución o soluciones correctas [[(+info)|Caballeros-y-escuderos:-introducción#circuito-de-pruebas]]. Sintetizamos este circuito en la FPGA.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/1/img/1_test.png)

[Descargar circuito de pruebas en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/1/1_test.ice)

## Solución

Al sintetizar y descargar el circuito aparece una única solución:

| (1, 1) |
|:-:|
| ![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/FPGA/icezum/110.png) |

Por lo tanto tenemos que (A, B) = (1, 1), es decir, **A y B son caballeros**.

## Conclusiones

* Una **[[puerta OR|Home#or]]** permite determinar si **al menos una señal vale 1**

## Referencias

* Raymond Smuyllan, *¿Cómo se llama este libro? Capítulo 3: Caballeros y Escuderos* [29] (1989) Ediciones Cátedra, S.A. [\[1\]](https://es.wikipedia.org/wiki/Raymond_Smullyan)

## [[Siguiente acertijo >|caballeros-y-escuderos:-acertijo-2]]