## Enunciado

> ### En la isla de los caballeros y los escuderos se encuentran tres habitantes: A, B y C. A dice «B es un escudero» y B dice «A y C son del mismo tipo». ¿Qué es C?

<br>

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/6/img/6.png)

## Descripción formal

> **En la isla de los caballeros y los escuderos se encuentran tres habitantes: A, B y C.**

Tenemos tres parámetros de entrada: A, B y C.

<br>

> **A dice «B es un escudero»**

A dice una única frase P [[(+info)|Caballeros-y-escuderos:-introducción#descripción-formal]]:

A ↔ P

La sentencia P afirma que B es un escudero (0). Por lo tanto:

A: P = ¬B

<br>

> **y**

Deben ser coherentes ambas sentencias:

A ↔ P ∧ B ↔ Q

<br>

> **B dice «A y C son del mismo tipo».**

B dice una única frase Q [[(+info)|Caballeros-y-escuderos:-introducción#descripción-formal]]:

B ↔ Q

La sentencia Q afirma que A y C son del mismo tipo:

B: Q = (A ↔ C)

<br>

> **¿Qué es C?**

## Circuito digital

**Entradas y salidas**

Añadimos las entradas **A, B y C** (conectadas a LED0, LED1 y LED2, respectivamente) y una señal de salida **S** (conectada al LED7) que se activará cuando el circuito encuentre una solución.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/6/img/6-0.png)

**A ↔ P**
<br>
**B ↔ Q**

Como tenemos dos operaciones bicondicionales utilizaremos **dos puerta XNOR** [[(+info)|Home#xnor]].

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/6/img/6-1.png)

**A ↔ P ∧ B ↔ Q**

Para encontrar una solución válida ambas sentencias deben ser coherentes. La forma de asegurar esto es mediante una **puerta AND** [[(+info)|Home#and]].

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/6/img/6-2.png)

**A: P = ¬B**

La sentencia P se representa con una **puerta NOT** [[(+info)|Home#not]] sobre la señal B.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/6/img/6-3.png)

**B: Q = (A ↔ C)**

La sentencia Q se representa con una **puerta XNOR** [[(+info)|Home#xnor]] entre las señales A y C.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/6/img/6-4.png)

[Descargar circuito en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/6/6.ice)

## Resolución en FPGA

Para resolver el circuito añadimos un bloque que comprueba todas las posibilidades y encuentra la solución o soluciones correctas [[(+info)|Caballeros-y-escuderos:-introducción#circuito-de-pruebas]]. Sintetizamos este circuito en la FPGA.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/6/img/6_test.png)

[Descargar circuito de pruebas en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/6/6_test.ice)

## Solución

Al sintetizar y descargar el circuito obtenemos dos soluciones válidas:

| (1, 0, 0) |
|:-:|
| ![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/FPGA/icezum/100.png) |

| (0, 1, 0) |
|:-:|
| ![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/FPGA/icezum/010.png) |

Tenemos que (A, B, C) = (?, ?, 0). No podemos determinar qué son A y B pero sí sabemos que **C es un escudero**.

## Conclusiones

* Para **n sentencias** utilizamos **n puertas XNOR**
* Una **[[puerta AND|Home#and]]** permite validar que **todas las señales valen 1**

## Referencias

* Raymond Smuyllan, *¿Cómo se llama este libro? Capítulo 3: Caballeros y Escuderos* [34] (1989) Ediciones Cátedra, S.A. [\[1\]](https://es.wikipedia.org/wiki/Raymond_Smullyan)

## [[Siguiente acertijo >|caballeros-y-escuderos:-acertijo-7]]