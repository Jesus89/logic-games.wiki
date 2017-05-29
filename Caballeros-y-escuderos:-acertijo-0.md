## Enunciado

> ### En la isla de los caballeros y los escuderos se encuentran dos habitantes: A y B. A dice «B es un escudero». ¿Qué podemos determinar?

<br>

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/0/img/0.png)

## Descripción formal

> **En la isla de los caballeros y los escuderos se encuentran dos habitantes: A y B.**

Tenemos dos parámetros de entrada A y B.

<br>

> **A dice «B es un escudero».**

A dice una única frase P [[(+info)|Caballeros-y-escuderos:-introducción#descripción-formal]]:

A ↔ P

Definimos la frase P como «B es un escudero». Si la frase fuera verdadera (1), B sería un escudero (0). Y al contrario, si P fuera falsa (0), B no sería un escudero, sino un caballero (1). Esto significa que la frase de A se define como la operación de negación sobre B, es decir:

A: P = ¬B

<br>

> **¿Qué podemos determinar?**

## Circuito digital

**Entradas y salidas**

Añadimos las entradas **A y B** (conectadas a LED0 y LED1, respectivamente) y una señal de salida **S** (conectada a LED7) que se activará cuando el circuito encuentre una solución.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/0/img/0-0.png)

**A ↔ P**

La operación bicondicional se implementa mediante una **puerta XNOR** [[(+info)|Home#xnor]]. Con esta puerta podemos determinar si un escudero (0) miente (0) o si un caballero (1) dice la verdad (1), o lo que es lo mismo, si la frase dicha por cada habitante es coherente y no genera contradicciones.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/0/img/0-1.png)

**A: P = ¬B**

Vamos a representar la ecuación de negación con una **puerta NOT** [[(+info)|Home#not]].

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/0/img/0-2.png)

[Descargar circuito final en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/0/0.ice)

## Resolución en FPGA

Para resolver el circuito le añadimos un bloque que comprueba todas las posibilidades y encuentra la solución o soluciones correctas [[(+info)|Caballeros-y-escuderos:-introducción#circuito-de-pruebas]]. Sintetizamos este circuito en la FPGA.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/0/img/0_test.png)

[Descargar circuito de pruebas en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/0/0_test.ice)

## Solución

Al sintetizar y descargar el circuito aparece una solución válida (0, 1). Pulsando el botón Next (SW2) se encuentra otra solución válida (1, 0). Al pulsar de nuevo llega al final sin encontrar más soluciones.

Por lo tanto tenemos dos soluciones posibles:

| (0, 1) |
|:-:|
| ![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/FPGA/icezum/010.png) |

| (1, 0) |
|:-:|
| ![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/FPGA/icezum/100.png) |

* (A, B) = (0, 1). A es escudero y B es caballero
* (A, B) = (1, 0). A es caballero y B es escudero

En base a estos resultados lo único que podemos afirmar es que **A y B son de distinto tipo**.

## Conclusiones

* Una **[[puerta XNOR|Home#xnor]]** es un **comparador de igualdad**
* Una **[[puerta NOT|Home#not]]** es un **inversor de la señal de entrada**

## Referencias

* Raymond Smuyllan, *¿Cómo se llama este libro? Capítulo 3: Caballeros y Escuderos* (1989) Ediciones Cátedra, S.A. [\[1\]](https://es.wikipedia.org/wiki/Raymond_Smullyan)

## [[Siguiente acertijo >|caballeros-y-escuderos:-acertijo-1]]