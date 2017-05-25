## Enunciado

> ### En la isla de los caballeros y los escuderos se encuentran dos habitantes: A y B.<br>En este caso la sentencia de A es, «Yo soy escudero, pero B no lo es». ¿Qué son A y B?

<br>

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/3/img/3.png)

## Descripción formal

> **En la isla de los caballeros y los escuderos se encuentran dos habitantes: A y B.**

Tenemos dos parámetros de entrada A y B.

<br>

> **En este caso la sentencia de A es, «Yo soy escudero, pero B no lo es».**

A dice una única frase P, por lo tanto, basado en el contexto del acertijo de deduce que [(+info)](TODO):

A ↔ P

Definimos la frase P como «Yo soy escudero, pero B no lo es». La frase será verdadera (1) cuando ambas condiciones sean verdaderas al mismo tiempo. Esta ecuación es:

A: P = ¬A ∧ B

## Circuito digital

**Entradas y salidas**

En el problema tenemos dos entradas (personajes) representados por **A y B**. Asociamos las entradas a los LEDs LED0 y LED1 respectivamente para visualizar el estado. Además, añadimos una señal **S** conectada al LED7 que se activará cuando el circuito encuentre una solución.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/3/img/3-0.png)

**A ↔ P**

La operación bicondicional se implementa mediante una **puerta XNOR** [(+info)](TODO). En esta puerta se asocia al personaje con su frase.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/3/img/3-1.png)

**A: P = ¬A ∧ B**

Vamos a representar la ecuación de conjunción entre ¬A,B con una **puerta AND** [(+info)](TODO).

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/3/img/3-2.png)

Finalmente incluimos una **puerta NOT** para definir la subecuación ¬A.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/3/img/3-3.png)

[Descargar circuito final en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/3/3.ice)

## Resolución en FPGA

Para resolver el circuito añadimos un bloque que comprueba todas las posibilidades y encuentra la solución o soluciones correctas [(+info)](TODO). Sintetizamos este circuito en la FPGA.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/3/img/3_test.png)

[Descargar circuito de pruebas en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/3/3_test.ice)

## Solución

Al sintetizar y descargar el circuito aparece una solución en (0,0). Pulsando Next se llega al final sin encontrar nuevas soluciones por lo que la solución (0,0) es única.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/3/img/3_fpga.png)

Por lo tanto tenemos que (A,B) = (0,0). **A y B son escuderos**.

## Conclusiones

* Una **puerta AND** permite determinar si **todas las señales son activas**

## Referencias

* Raymond Smuyllan, *¿Cómo se llama este libro? Capítulo 3: Caballeros y Escuderos* [33] (1989) Ediciones Cátedra, S.A. [\[1\]](https://es.wikipedia.org/wiki/Raymond_Smullyan)