## Enunciado

> ### En la isla de los caballeros y los escuderos se encuentran dos habitantes: A y B. A dice: «Uno al menos de nosotros es escudero». ¿Qué son A y B?

<br>

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/4/img/4.png)

## Descripción formal

> **En la isla de los caballeros y los escuderos se encuentran dos habitantes: A y B.**

Tenemos dos parámetros de entrada A y B.

<br>

> **A dice: «Uno al menos de nosotros es escudero».**

A dice una única frase P [[(+info)|Caballeros-y-escuderos:-introducción#descripción-formal]]:

A ↔ P

La sentencia P se puede expresar de dos formas equivalentes:

* «O A es escudero o B es escudero»: ¬A ∨ ¬B
* «A y B no son ambos caballeros»: ¬(A ∧ B)

Esta relación en álgebra binaria es de hecho una de las **Leyes de De Morgan**. Estas leyes indican que:

* *¬(A ∧ B) ↔ ¬A ∨ ¬B*
* *¬(A ∨ B) ↔ ¬A ∧ ¬B*

Por lo tanto podemos definir P de dos formas:

A: P = ¬A ∨ ¬B = ¬(A ∧ B)

<br>

> **¿Qué son A y B?**

## Circuito digital

**Entradas y salidas**

Añadimos las entradas **A y B** (conectadas a LED0 y LED1, respectivamente) y una señal de salida **S** (conectada a LED7) que se activará cuando el circuito encuentre una solución.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/4/img/4'-0.png)

**A ↔ P**

La operación bicondicional se implementa mediante una **puerta XNOR** [[(+info)|Home#xnor]].

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/4/img/4'-1.png)

**A: P = ¬A ∨ ¬B = ¬(A ∧ B)**

La primera sentencia se representa con una **puerta OR** [[(+info)|Home#or]] y **dos puertas NOT** [[(+info)|Home#not]].

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/4/img/4'-2.png)

[Descargar circuito en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/4/4'.ice)

También podemos representar la segunda sentencia equivalente, en este caso con una **puerta NAND** [[(+info)|Home#nand]].

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/4/img/4-2.png)

[Descargar circuito en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/4/4.ice)

## Resolución en FPGA

Para resolver el circuito añadimos un bloque que comprueba todas las posibilidades y encuentra la solución o soluciones correctas [[(+info)|Caballeros-y-escuderos:-introducción#circuito-de-pruebas]]. Sintetizamos este circuito en la FPGA.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/4/img/4_test.png)

[Descargar circuito de pruebas en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/4/4_test.ice)

## Solución

Al sintetizar y descargar el circuito obtenemos una única solución (1, 0).

| (1, 0) |
|:-:|
| ![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/FPGA/icezum/010.png) |

Por lo tanto tenemos que (A, B) = (1, 0). **A es caballero y B es escudero**.

## Conclusiones

* Una **[[puerta NAND|Home#nand]]** permite determinar si **al menos una entrada vale 0**
* Las **[[Leyes de De Morgan|Home#leyes-de-de-morgan]]** indican que:

  * *¬(A ∧ B) ↔ ¬A ∨ ¬B*
  * *¬(A ∨ B) ↔ ¬A ∧ ¬B*

## Referencias

* Raymond Smuyllan, *¿Cómo se llama este libro? Capítulo 3: Caballeros y Escuderos* [28] (1989) Ediciones Cátedra, S.A. [\[1\]](https://es.wikipedia.org/wiki/Raymond_Smullyan)

## [[Siguiente acertijo >|caballeros-y-escuderos:-acertijo-5]]