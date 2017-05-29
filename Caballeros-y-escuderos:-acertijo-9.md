## Enunciado

> ### En la isla de los caballeros y los escuderos se encuentran tres habitantes: A, B y C. A dice «Todos nosotros somos escuderos». B continúa diciendo «Uno de nosotros, y sólo uno es un caballero». ¿Qué son A, B, C?

<br>

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/9/img/9.png)

## Descripción formal

> **En la isla de los caballeros y los escuderos se encuentran tres habitantes: A, B y C.**

Tenemos tres parámetros de entrada: A, B y C.

<br>

> **A dice «Todos nosotros somos escuderos».**

A dice una única frase P [[(+info)|Caballeros-y-escuderos:-introducción#descripción-formal]]:

A ↔ P

La frase P se puede representar de dos maneras:

* «Todos nosotros somos escuderos»: ¬A ∧ ¬B ∧ ¬C
* «No hay ningún caballero»: ¬(A ∨ B ∨ C)

De nuevo aparece una de las **Leyes de De Morgan** [[(+info)|Home#leyes-de-de-morgan]]: por lo que la ecuación se puede representar de la siguiente forma:

A: P = ¬A ∧ ¬B ∧ ¬C = ¬(A ∨ B ∨ C)

<br>

> **B continúa diciendo «Uno de nosotros, y sólo uno es un caballero».**

B dice una única frase Q [[(+info)|Caballeros-y-escuderos:-introducción#descripción-formal]]:

B ↔ Q

En esta frase Q, B asegura que sólo hay un caballero entre ellos. Es decir, el caballero puede ser o A o B o C:

B: Q = (A ∧ ¬B ∧ ¬C) ∨ (¬A ∧ B ∧ ¬C) ∨ (¬A ∧ ¬B ∧ C)

<br>

Deben ser coherentes ambas sentencias:

A ↔ P ∧ B ↔ Q

<br>

> **¿Qué son A, B, C?**

## Circuito digital

**Entradas y salidas**

Añadimos las entradas **A, B y C** (conectadas a LED0, LED1 y LED2, respectivamente) y una señal de salida **S** (conectada al LED7) que se activará cuando el circuito encuentre una solución.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/9/img/9-0.png)

**A ↔ P**
<br>
**B ↔ Q**

Como tenemos dos operaciones bicondicionales utilizaremos **dos puertas XNOR** [[(+info)|Home#xnor]].

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/9/img/9-1.png)

**A ↔ P ∧ B ↔ Q**

Esta ecuación se representa mediante una **puerta AND** [[(+info)|Home#and]].

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/9/img/9-2.png)

**A: P = ¬A ∧ ¬B ∧ ¬C = ¬(A ∨ B ∨ C)**

La frase P se puede representar de dos formas. Vamos a utilizar la más simplificada empleando una **puerta NOR** [[(+info)|Home#xnor]] de 3 bit.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/9/img/9-3.png)

**B: Q = (A ∧ ¬B ∧ ¬C) ∨ (¬A ∧ B ∧ ¬C) ∨ (¬A ∧ ¬B ∧ C)**

La sentencia Q se representa con un **bloque ONE 1** [[(+info)|Caballeros-y-escuderos:-acertijo-8#circuito-digital]].

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/9/img/9-4.png)

[Descargar circuito en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/9/9.ice)

## Resolución en FPGA

Para resolver el circuito añadimos un bloque que comprueba todas las posibilidades y encuentra la solución o soluciones correctas [[(+info)|Caballeros-y-escuderos:-introducción#circuito-de-pruebas]]. Sintetizamos este circuito en la FPGA.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/9/img/9_test.png)

[Descargar circuito de pruebas en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/9/9_test.ice)

## Solución

Al sintetizar y descargar el circuito aparece una única solución (0, 1, 0).

| (0, 1, 0) |
|:-:|
| ![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/FPGA/icezum/010.png) |

Tenemos que (A, B, C) = (0, 1, 0), luego **A es un escudero, B es un caballero y C es otro escudero**.

## Conclusiones

* Una **[[puerta NOR|Home#nor]]** sólo se activa si **todas sus entradas valen 0**
* Una **puerta NOR de 3 bit** tiene el mismo comportamiento que una **NOR de 2 bit**

## Referencias

* Raymond Smuyllan, *¿Cómo se llama este libro? Capítulo 3: Caballeros y Escuderos* [31] (1989) Ediciones Cátedra, S.A. [\[1\]](https://es.wikipedia.org/wiki/Raymond_Smullyan)

## [[Siguiente acertijo >|caballeros-y-escuderos:-acertijo-10]]