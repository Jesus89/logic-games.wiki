## Enunciado

> ### En la isla de los caballeros y los escuderos se encuentran tres habitantes: A, B y C. A dice, «B y C son del mismo tipo». Alguien pregunta entonces a C, «¿Son A y B del mismo tipo?». ¿Qué responde C?

<br>

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/5/img/5.png)

## Descripción formal

> **En la isla de los caballeros y los escuderos se encuentran tres habitantes: A, B y C.**

Tenemos tres parámetros de entrada A, B y C.

<br>

> **A dice, «B y C son del mismo tipo».**

A dice una única frase P [[(+info)|Caballeros-y-escuderos:-introducción#descripción-formal]]:

A ↔ P

La sentencia P afirma que B y C son del mismo tipo: son ambos caballeros (1) o ambos escuderos (0). Por lo tanto:

A: P = (B ↔ C)

<br>

> **Alguien pregunta entonces a C, «¿Son A y B del mismo tipo?». ¿Qué responde C?**

Si A y B fueran del mismo tipo y C fuera caballero o si A y B fueran de distinto y C fuera un escudero debería responder «Sí». En los casos contrarios respondería «No». Veamos qué podemos determinar.

## Circuito digital

**Entradas y salidas**

Añadimos las entradas **A, B y C** (conectadas a LED0, LED1 y LED2, respectivamente) y una señal de salida **S** (conectada al LED7) que se activará cuando el circuito encuentre una solución.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/5/img/5-0.png)

**A ↔ P**

La operación bicondicional se implementa mediante una **puerta XNOR** [[(+info)|Home#xnor]].

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/5/img/5-1.png)

**A: P = (B ↔ C)**

La sentencia P indica otra relación bicondicional, entre B y C, por lo que utilizaremos otra **puerta XNOR**.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/5/img/5-2.png)

[Descargar circuito en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/5/5.ice)

## Resolución en FPGA

Para resolver el circuito añadimos un bloque que comprueba todas las posibilidades y encuentra la solución o soluciones correctas [[(+info)|Caballeros-y-escuderos:-introducción#circuito-de-pruebas]]. Sintetizamos este circuito en la FPGA.

![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/5/img/5_test.png)

[Descargar circuito de pruebas en Icestudio](https://github.com/Jesus89/logic-games/blob/master/knights-and-knaves/5/5_test.ice)

## Solución

Al sintetizar y descargar el circuito obtenemos cuatro soluciones distintas (accedemos a ellas pulsando el botón Next):

| (1, 0, 0) |
|:-:|
| ![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/FPGA/icezum/100.png) |

| (0, 1, 0) |
|:-:|
| ![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/FPGA/icezum/010.png) |

| (0, 0, 1) |
|:-:|
| ![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/FPGA/icezum/001.png) |

| (1, 1, 1) |
|:-:|
| ![](https://github.com/Jesus89/logic-games/raw/master/knights-and-knaves/FPGA/icezum/111.png) |

Deducimos que si C es escudero: (1, 0, 0) (0, 1, 0), A y B son de distinto tipo. Si C es caballero: (0, 0, 1) (1, 1, 1), A y B son ambos escuderos o ambos caballeros, por lo que a la pregunta «¿Son A y B del mismo tipo?», **C respondería siempre  «Sí»**.

## Conclusiones

* Una **[[puerta XNOR|Home#xnor]]** permite determinar si **dos señales son iguales**

## Referencias

* Raymond Smuyllan, *¿Cómo se llama este libro? Capítulo 3: Caballeros y Escuderos* [35] (1989) Ediciones Cátedra, S.A. [\[1\]](https://es.wikipedia.org/wiki/Raymond_Smullyan)

## [[Siguiente acertijo >|caballeros-y-escuderos:-acertijo-6]]