---
titulo: "Inducción y recursión"
curso: "Matemáticas discretas"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Inducción y recursión

*Una ciudad tiene un número finito de barrios, de calles y de placas, y una computadora solo guarda bits. Para razonar sobre infinitos casos discretos hace falta una herramienta: la inducción, que demuestra el primero y que cada caso arrastra al siguiente. Su gemela, la recursión, define objetos y programas que se construyen a sí mismos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Lo discreto frente a lo continuo: por qué la computación vive en lo discreto

Una avenida, vista desde un avión, es una línea continua: entre dos puntos cualesquiera hay otro, y otro más, sin fin. Pero cuando la oficina de movilidad de una ciudad planifica el tránsito no piensa en infinitos puntos. Piensa en barrios, en cruces, en cuántas avenidas salen de cada uno y en cuántas placas le quedan por emitir. Esas cantidades se cuentan con los dedos, aunque los dedos no alcancen: son **discretas**.

> **Imagínalo así.** Piensa en una rampa y en una escalera que suben a la misma altura. En la rampa puedes pararte en cualquier punto; en la escalera, solo en un escalón. Para saber si llegas arriba por la escalera basta con dos cosas: poder subir al primer escalón y, desde cualquier escalón, poder subir al siguiente. Esa forma de razonar, escalón por escalón, es la inducción, y solo funciona porque la escalera es discreta.

La **matemática discreta** (*discrete mathematics*) estudia los objetos que se pueden separar y contar: los enteros, los conjuntos finitos, las cadenas de símbolos, los grafos. Se opone a la **matemática continua** (*continuous mathematics*) del cálculo, que trabaja con los números reales, los límites y las derivadas. La frontera no es un muro: la probabilidad y el análisis de algoritmos usan las dos. Pero la computación vive del lado discreto por una razón física: una computadora guarda bits, ceros y unos, y cualquier dato (un número, un texto, una imagen) es una sucesión finita de ellos. Hasta un número «real» como $\pi$ se guarda en un `float` de 64 bits, que solo puede tomar $2^{64}$ valores distintos.

Este curso recorre una sola ciudad: **Ciudad Ejemplo**, ficticia, con ocho barrios unidos por catorce avenidas. Cada capítulo le hace una pregunta distinta. ¿Cuántas placas de tres letras y tres dígitos se pueden emitir? ¿Se puede recorrer cada avenida una sola vez? ¿Cuál es la red de fibra más corta que une todos los barrios? Todas son preguntas discretas y todas se responden con un teorema demostrado.

*Diagrama: **Ciudad Ejemplo, la ciudad del curso.** Los ocho barrios son los círculos, con su inicial: Centro (C), Puerto (P), Mirador (M), La Vega (V), El Prado (D), San Rafael (R), Los Cedros (E) y Bellavista (B). Las catorce líneas grises son las avenidas principales, con su largo en kilómetros. La línea gruesa morada es la Línea 1 del metro, con cinco estaciones: Puerto, Centro, Mirador, San Rafael y Bellavista. El número junto a cada barrio es cuántas avenidas salen de él, su **grado**: C, M, V y R tienen 4; P, D, E y B tienen 3.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html#01-diagrama-1))

En el mapa no hay nada continuo: importa quién se conecta con quién y cuánto mide cada tramo, no la forma de la curva. Esa abstracción se llama **grafo** (*graph*) y es el tema de la parte 4 del curso. Antes hace falta la herramienta con que se demuestra casi todo lo que viene: la inducción.

## El principio de inducción y el buen orden de los naturales

La Línea 1 tiene cinco estaciones. ¿Cuántos boletos distintos de origen y destino se pueden vender, sin contar el sentido del viaje? Desde Puerto hay 4 destinos; desde Centro, 3 nuevos; desde Mirador, 2; desde San Rafael, 1. En total, $4+3+2+1 = 10$. Con $n+1$ estaciones serían $1 + 2 + \dots + n$. La fórmula del joven Gauss dice que esa suma vale $n(n+1)/2$: para $n = 4$, $4 \cdot 5 / 2 = 10$. Pero comprobar unos casos no demuestra nada sobre infinitos. Hace falta un principio.

Llamamos $\mathbb{N} = \{0, 1, 2, \dots\}$ a los **números naturales** (*natural numbers*), con el 0 incluido, como es costumbre en computación. Un **predicado** (*predicate*) $P(n)$ es una afirmación que depende de $n$ y que, para cada $n$, es verdadera o falsa.

**Teorema 1.1** (principio de inducción). Sea $P(n)$ un predicado sobre los naturales y sea $n_0 \in \mathbb{N}$. Si

1. **paso base** (*base case*): $P(n_0)$ es verdadero, y
2. **paso inductivo** (*inductive step*): para todo $k \ge n_0$, si $P(k)$ es verdadero, entonces $P(k+1)$ es verdadero,

entonces $P(n)$ es verdadero para todo $n \ge n_0$.

La suposición «$P(k)$ es verdadero» dentro del paso inductivo se llama **hipótesis inductiva** (*inductive hypothesis*). No es suponer lo que se quiere demostrar: es demostrar una implicación, «si vale para $k$, vale para $k+1$», para cada $k$.

*Diagrama: **La inducción como una fila de dominós.** Arriba, las fichas $n_0, n_0+1, n_0+2, \dots$ El paso base empuja la primera (①). El paso inductivo garantiza que cada ficha, al caer, tumba a la siguiente (②, la flecha que se repite). Abajo, la misma idea en lógica: de $P(n_0)$ y de $P(k) \Rightarrow P(k+1)$ se sigue $P(n_0+1)$, luego $P(n_0+2)$, y así para todo $n \ge n_0$ (③). A la derecha, los dos errores: sin paso base no cae ninguna ficha; con un hueco, donde el paso falla, la fila se detiene.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html#01-diagrama-2))

¿Por qué es cierto el principio? Se puede tomar como axioma (es uno de los axiomas que Giuseppe Peano propuso en 1889 para los naturales), pero también se deduce de otra propiedad que parece más evidente.

**Definición 1.2** (principio del buen orden). Todo subconjunto no vacío de $\mathbb{N}$ tiene un elemento mínimo.

El buen orden es lo que distingue a $\mathbb{N}$ de $\mathbb{Z}$ (los enteros negativos no tienen mínimo) y de los racionales positivos (el conjunto $\{1, 1/2, 1/3, \dots\}$ no tiene mínimo). La idea de la demostración que sigue es buscar el primer contraejemplo: si existiera, el anterior sería verdadero y lo arrastraría.

**Demostración · [Teorema 1.1](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html#c1-induccion).** Supongamos que se cumplen el paso base y el paso inductivo, y que aun así existe algún $n \ge n_0$ con $P(n)$ falso. Entonces el conjunto

$$
C = \{\, n \in \mathbb{N} : n \ge n_0 \text{ y } P(n) \text{ es falso} \,\}
$$

no es vacío y, por el buen orden, tiene un mínimo $m$. Como $P(n_0)$ es verdadero, $m \ne n_0$, así que $m > n_0$ y $k = m - 1$ cumple $k \ge n_0$. Como $k < m$ y $m$ es el mínimo de $C$, $k \notin C$: $P(k)$ es verdadero. Por el paso inductivo, $P(k+1) = P(m)$ es verdadero, lo que contradice $m \in C$. Luego $C$ es vacío y $P(n)$ vale para todo $n \ge n_0$. $\blacksquare$

∎

**Teorema 1.3** (suma de Gauss). Para todo $n \ge 1$,

$$
1 + 2 + \dots + n = \sum_{i=1}^{n} i = \frac{n(n+1)}{2}.\tag{1.1}
$$

**Demostración · [Teorema 1.3](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html#c1-gauss).** Sea $P(n)$ la igualdad [(1.1)](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html#eq:c1-gauss). **Paso base**, $n = 1$: el lado izquierdo es $1$ y el derecho, $1 \cdot 2 / 2 = 1$. **Paso inductivo**: sea $k \ge 1$ y supongamos $P(k)$, es decir, $\sum_{i=1}^{k} i = k(k+1)/2$. Entonces

$$
\sum_{i=1}^{k+1} i = \Big(\sum_{i=1}^{k} i\Big) + (k+1) = \frac{k(k+1)}{2} + (k+1) = \frac{(k+1)(k+2)}{2},
$$

que es $P(k+1)$. Por el principio de inducción, $P(n)$ vale para todo $n \ge 1$. $\blacksquare$

∎

Con la fórmula, una línea de metro de 20 estaciones tiene $19 \cdot 20 / 2 = 190$ pares de origen y destino. El paso base no tiene por qué ser 0 o 1, y a veces el paso inductivo solo funciona desde cierto punto en adelante.

**Ejemplo 1.4** (una base que no es la primera). Afirmamos que $2^n \ge n^2$ para todo $n \ge 4$. **Base**: $2^4 = 16 \ge 16 = 4^2$. **Paso**: sea $k \ge 4$ con $2^k \ge k^2$. Entonces $2^{k+1} = 2 \cdot 2^k \ge 2k^2$, y basta ver que $2k^2 \ge (k+1)^2$, es decir, $k^2 - 2k - 1 \ge 0$, que vale para $k \ge 3$ porque $k^2 - 2k - 1 = (k-1)^2 - 2 \ge 4 - 2 > 0$. Ojo: la desigualdad también vale para $n = 0, 1, 2$, pero es falsa para $n = 3$ ($8 < 9$). La inducción desde 4 no dice nada de los casos anteriores.

> **Laboratorio interactivo: La fila de dominós: mueve el paso base y el paso inductivo y mira cuándo caen todas las fichas**
>
> Elige qué ficha empuja el paso base y dónde falla el paso inductivo (un hueco en la fila), y pulsa «Empujar». Prueba también los enunciados de la lista: debajo de cada ficha aparece si la afirmación es verdadera para ese $n$, y la lectura explica qué parte de la demostración falla.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html#01-lab-1

Comprobar muchos casos no reemplaza a la demostración. El polinomio $n^2 + n + 41$, que estudió Euler, da un número primo para $n = 0, 1, \dots, 39$: cuarenta casos seguidos. Para $n = 40$ da $1681 = 41^2$. Ninguna cantidad de ejemplos habría dado el paso inductivo, que no existe.

### Práctica (en la terminal): Crea la carpeta del curso y comprueba, sin confundirlo con demostrar

Vas a crear la carpeta `discretas` con un entorno virtual de Python y la biblioteca de álgebra simbólica **SymPy**, que las prácticas del curso usan para hacer el álgebra de los pasos inductivos. Necesitas Python 3.10 o más reciente.

```
# Windows
mkdir $HOME\discretas
cd $HOME\discretas
python -m venv .venv
.venv\Scripts\activate
pip install sympy

# macOS y Linux
mkdir -p ~/discretas
cd ~/discretas
python3 -m venv .venv
source .venv/bin/activate
pip install sympy
```

1. Guarda este programa como `induccion.py` dentro de `discretas`:

```
"""Comprobar no es demostrar: la suma de Gauss y el polinomio de Euler.

Uso: python induccion.py
"""
from sympy import symbols, simplify, summation, factor, factorint, isprime

# 1. Comprobar la fórmula en algunos casos (no demuestra nada sobre todos)
for n in [1, 4, 19, 100, 10_000]:
    print(f"n = {n:>6}: suma = {sum(range(1, n + 1)):>10}, n(n+1)/2 = {n * (n + 1) // 2:>10}")

# 2. El paso inductivo es álgebra: S(k) + (k + 1) - S(k + 1) debe dar 0
k, i = symbols("k i", integer=True, positive=True)
S = lambda m: m * (m + 1) / 2
print("S(k) + (k+1) - S(k+1) =", simplify(S(k) + (k + 1) - S(k + 1)))
print("SymPy suma 1 + ... + k:", factor(summation(i, (i, 1, k))))

# 3. Cuarenta casos seguidos que engañan
primero = next(n for n in range(100) if not isprime(n * n + n + 41))
print("n^2 + n + 41 es primo para n = 0 ...", primero - 1, "y falla en n =", primero)
print("Para n = 40 vale", 40 * 40 + 40 + 41, "con factores", factorint(40 * 40 + 40 + 41))
primos = [n for n in range(60) if isprime(n * n + n + 41)]
print("De 0 a 59 es primo en", len(primos), "casos")
```

2. Córrelo:

```
# Windows
python induccion.py

# macOS y Linux
python3 induccion.py
```

**Qué observar:** las cinco comprobaciones coinciden, pero son cinco casos de infinitos. La línea del paso inductivo da `0`: SymPy hizo el álgebra de la demostración de [Teorema 1.3](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html#c1-gauss) para un $k$ cualquiera, y eso sí vale para todos. `summation` devuelve `k*(k + 1)/2`. El polinomio de Euler es primo de 0 a 39, falla en 40 con $1681 = 41^2$ (`factorint` lo muestra como `{41: 2}`) y, de 0 a 59, acierta en 55 casos: muchos aciertos no hacen una demostración.

## Inducción fuerte: suponer todos los casos anteriores

El metro de Ciudad Ejemplo vende recargas en fichas de 3 y de 5 créditos. ¿Qué montos se pueden recargar exactamente? El 8 ($3+5$), el 9 ($3+3+3$), el 10 ($5+5$), el 11 ($3+3+5$)… pero no el 7. Para ir de un monto al siguiente, la inducción común no ayuda: saber pagar 10 no dice cómo pagar 11. Lo que sí ayuda es saber pagar 8: se le agrega una ficha de 3. Hace falta poder mirar más atrás.

**Teorema 1.5** (inducción fuerte). Sea $P(n)$ un predicado y $n_0 \in \mathbb{N}$. Si para todo $k \ge n_0$ vale

$$
\big(P(n_0) \wedge P(n_0+1) \wedge \dots \wedge P(k-1)\big) \;\Rightarrow\; P(k),
$$

entonces $P(n)$ vale para todo $n \ge n_0$.

En la **inducción fuerte** o completa (*strong induction*) la hipótesis inductiva supone **todos** los casos anteriores, no solo el último. No hay un paso base aparte: para $k = n_0$ la conjunción de la izquierda es vacía (no hay casos anteriores), así que la hipótesis exige demostrar $P(n_0)$ sin ayuda. En la práctica, los primeros casos se demuestran a mano y los demás con la hipótesis. La idea de la demostración es que la inducción fuerte es la común aplicada a un predicado más grande: «vale todo hasta $n$».

**Demostración · [Teorema 1.5](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html#c1-fuerte).** Sea $Q(n)$ el predicado «$P(m)$ vale para todo $m$ con $n_0 \le m \le n$». Demostramos $Q(n)$ para todo $n \ge n_0$ por inducción común. **Base**: con $k = n_0$, la hipótesis del teorema es vacía, así que $P(n_0)$ vale, y eso es $Q(n_0)$. **Paso**: si vale $Q(k)$, entonces valen $P(n_0), \dots, P(k)$; por la hipótesis del teorema aplicada a $k+1$, vale $P(k+1)$, y con eso $Q(k+1)$. Como $Q(n)$ implica $P(n)$, terminamos. $\blacksquare$

∎

**Proposición 1.6** (recargas con fichas de 3 y de 5). Todo monto $n \ge 8$ se puede pagar con fichas de 3 y de 5.

**Demostración · [Proposición 1.6](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html#c1-fichas).** Por inducción fuerte con $n_0 = 8$. Si $n \in \{8, 9, 10\}$: $8 = 3 + 5$, $9 = 3+3+3$ y $10 = 5+5$. Si $n \ge 11$: entonces $8 \le n - 3 < n$ y, por la hipótesis inductiva, $n - 3$ se paga con fichas de 3 y de 5; agregando una ficha de 3 se paga $n$. $\blacksquare$

∎

*Diagrama: **Inducción común frente a inducción fuerte.** Arriba, la común: para demostrar el caso 11 se usa solo el 10 (una flecha). Abajo, la fuerte, con las recargas de 3 y 5 créditos: los casos 8, 9 y 10 se resuelven a mano (en verde); desde el 11, cada caso salta tres hacia atrás, al que ya se sabe pagar, y le agrega una ficha de 3. El 7 queda tachado: no se puede, y por eso la demostración empieza en 8.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html#01-diagrama-3))

El mismo esquema demuestra que todo entero $n \ge 2$ es un producto de primos: si $n$ es primo, ya está; si no, $n = ab$ con $2 \le a, b < n$, y por la hipótesis fuerte $a$ y $b$ son productos de primos. Saber $P(n-1)$ no habría servido, porque $a$ y $b$ pueden estar lejos de $n$. La unicidad de esa factorización se demuestra en el capítulo de teoría de números.

## Definiciones recursivas: sucesiones, conjuntos y cadenas

La inducción demuestra propiedades de todos los naturales; la **recursión** (*recursion*) define objetos para todos los naturales con la misma estructura: un caso base y una regla que construye el caso siguiente a partir de los anteriores.

**Definición 1.7** (sucesión definida por recursión). Una sucesión $(a_n)_{n \ge 0}$ está **definida por recursión** cuando se dan sus primeros valores y una regla que calcula $a_n$ a partir de $a_0, \dots, a_{n-1}$.

El **factorial** se define por $0! = 1$ y $n! = n \cdot (n-1)!$ para $n \ge 1$. La **sucesión de Fibonacci**, por $F_0 = 0$, $F_1 = 1$ y $F_n = F_{n-1} + F_{n-2}$ para $n \ge 2$: $0, 1, 1, 2, 3, 5, 8, 13, \dots$ Que estas definiciones definan algo, es decir, que exista una y solo una sucesión que las cumpla, se demuestra por inducción fuerte: cada término queda determinado por los anteriores. Y las propiedades de una sucesión recursiva se demuestran con la misma inducción que la define.

**Ejemplo 1.8** (una cota para Fibonacci). $F_n < 2^n$ para todo $n \ge 0$. Por inducción fuerte: $F_0 = 0 < 1$ y $F_1 = 1 < 2$; para $n \ge 2$, $F_n = F_{n-1} + F_{n-2} < 2^{n-1} + 2^{n-2} < 2^{n-1} + 2^{n-1} = 2^n$. El paso usa los **dos** casos anteriores: es inducción fuerte.

La recursión también define **conjuntos**. Una **definición recursiva de un conjunto** (*recursive definition*) tiene tres partes: los elementos base, las reglas que construyen elementos nuevos a partir de otros ya construidos, y una cláusula de cierre: nada más pertenece al conjunto. El ejemplo más importante en computación son las cadenas.

**Definición 1.9** (cadenas sobre un alfabeto). Sea $\Sigma$ un conjunto finito, el **alfabeto** (*alphabet*). El conjunto $\Sigma^*$ de las **cadenas** (*strings*) sobre $\Sigma$ se define así: (1) la **cadena vacía** $\varepsilon$ está en $\Sigma^*$; (2) si $w \in \Sigma^*$ y $a \in \Sigma$, entonces $wa \in \Sigma^*$; (3) nada más está en $\Sigma^*$.

Una placa de Ciudad Ejemplo, como `MVR-207`, es una cadena de longitud 6 (sin contar el guion) sobre el alfabeto de las 26 letras y los 10 dígitos, con una forma fija. La **longitud** se define también por recursión: $|\varepsilon| = 0$ y $|wa| = |w| + 1$. Y la **concatenación** $u \cdot v$, que pega dos cadenas, se define por recursión sobre la segunda: $u \cdot \varepsilon = u$ y $u \cdot (wa) = (u \cdot w)a$.

Fíjate en que $\mathbb{N}$ mismo tiene una definición recursiva: el 0 es natural y, si $n$ es natural, su sucesor $n+1$ también. Una cadena sobre un alfabeto de una sola letra, $\Sigma = \{|\}$, es un natural escrito con palotes. La inducción sobre los naturales es el caso más simple de una idea más general.

## Inducción estructural sobre listas y árboles

Si un conjunto se construye con reglas, sus propiedades se demuestran siguiendo las mismas reglas. Es la **inducción estructural** (*structural induction*): se demuestra la propiedad para los elementos base y se demuestra que cada regla la conserva. Como todo elemento se obtiene de los base aplicando reglas un número finito de veces, la propiedad vale para todos (formalmente, es inducción común sobre el número de reglas aplicadas).

**Proposición 1.10** (longitud de una concatenación). Para todas las cadenas $u, v \in \Sigma^*$, $|u \cdot v| = |u| + |v|$.

**Demostración · [Proposición 1.10](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html#c1-longitud).** Fijamos $u$ y hacemos inducción estructural sobre $v$. **Base**, $v = \varepsilon$: $|u \cdot \varepsilon| = |u| = |u| + 0 = |u| + |\varepsilon|$. **Regla**, $v = wa$, suponiendo $|u \cdot w| = |u| + |w|$: $|u \cdot (wa)| = |(u \cdot w)a| = |u \cdot w| + 1 = |u| + |w| + 1 = |u| + |wa|$. Cada igualdad usa una definición o la hipótesis. $\blacksquare$

∎

Las listas de Python, de Haskell o de Lisp tienen la misma estructura: una lista es vacía o es un elemento seguido de otra lista. Los árboles son el siguiente paso.

**Definición 1.11** (árbol binario lleno). El conjunto de los **árboles binarios llenos** (*full binary trees*) se define así: (1) un solo vértice es un árbol binario lleno; (2) si $T_1$ y $T_2$ son árboles binarios llenos, el árbol que tiene una raíz nueva con $T_1$ como subárbol izquierdo y $T_2$ como subárbol derecho también lo es; (3) nada más lo es.

En un árbol así, cada vértice tiene cero hijos (es una **hoja**, *leaf*) o exactamente dos (es un **vértice interno**). Son los árboles de las expresiones aritméticas: en $(3+5) \cdot 2$, las hojas son los números y los vértices internos, las operaciones.

**Teorema 1.12** (hojas e internos). En todo árbol binario lleno $T$, el número de hojas $h(T)$ y el de vértices internos $i(T)$ cumplen $h(T) = i(T) + 1$.

**Demostración · [Teorema 1.12](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html#c1-hojas).** Por inducción estructural. **Base**: un solo vértice es una hoja y no hay internos: $h = 1 = 0 + 1$. **Regla**: si $T$ tiene raíz nueva con subárboles $T_1$ y $T_2$, que cumplen $h(T_j) = i(T_j) + 1$, entonces las hojas de $T$ son las de $T_1$ más las de $T_2$, y los internos son los de $T_1$, los de $T_2$ y la raíz:

$$
h(T) = h(T_1) + h(T_2) = i(T_1) + 1 + i(T_2) + 1 = \big(i(T_1) + i(T_2) + 1\big) + 1 = i(T) + 1. \quad\blacksquare
$$

∎

*Diagrama: **Un árbol binario lleno, construido por sus reglas.** A la izquierda, la regla: una raíz nueva junta dos árboles ya construidos. A la derecha, el árbol de la expresión $(3+5) \cdot (7-2) + 4$, construido de abajo arriba: las hojas (los números, en verde) y los vértices internos (las operaciones, en morado). Tiene 5 hojas y 4 internos, como dice el teorema. La inducción estructural sigue el mismo camino: si la propiedad vale para los dos subárboles, vale para el árbol que los junta.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html#01-diagrama-4))

La consecuencia es útil: una expresión con $n$ operaciones binarias tiene exactamente $n+1$ operandos, y un torneo de eliminación directa con 8 equipos (8 hojas) juega 7 partidos (7 vértices internos), sin importar cómo se arme el cuadro.

## Errores clásicos: la demostración de que todos los caballos son del mismo color

Una demostración por inducción tiene pocas piezas, y por eso sus errores son fáciles de cometer y difíciles de ver. El más famoso es una «demostración» atribuida a George Pólya.

**Ejemplo 1.13** (todos los caballos son del mismo color). **Afirmación falsa**: en todo conjunto de $n \ge 1$ caballos, todos son del mismo color. **«Base»**: un caballo es de su propio color. **«Paso»**: tomemos $k+1$ caballos y numerémoslos $1, \dots, k+1$. Los caballos $1, \dots, k$ son $k$, así que por hipótesis son de un mismo color; los caballos $2, \dots, k+1$ también son $k$, así que también son de un mismo color. Como los dos grupos comparten caballos, todos son del mismo color.

¿Dónde está el error? El paso inductivo debe valer para **todo** $k \ge 1$, y falla en $k = 1$: con $k + 1 = 2$ caballos, el primer grupo es $\{1\}$ y el segundo es $\{2\}$, y no comparten ningún caballo. El argumento «comparten caballos» es correcto para $k \ge 2$, pero el dominó que falta es justo el que une la ficha 1 con la 2, y sin él no cae ninguna de las siguientes.

*Diagrama: **Dónde se rompe la demostración de los caballos.** A la izquierda, $k + 1 = 4$: los grupos $\{1,2,3\}$ y $\{2,3,4\}$ se solapan en los caballos 2 y 3, y el color pasa de un grupo al otro. A la derecha, $k + 1 = 2$: los grupos $\{1\}$ y $\{2\}$ no se tocan, y nada obliga a que los dos caballos sean del mismo color. Abajo, la fila de dominós: la ficha 1 cae (el paso base es correcto), pero entre la 1 y la 2 hay un hueco.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html#01-diagrama-5))

Hay otros errores frecuentes:

- **Olvidar el paso base.** «Si $n = n + 1$, sumando 1 queda $n + 1 = n + 2$»: el paso inductivo es impecable y la afirmación es falsa, porque no hay un primer caso verdadero.
- **Usar en el paso un caso que no está demostrado.** En inducción fuerte con varios casos base (como las fichas de 3 y 5), si el paso usa $n - 3$, hay que verificar a mano todos los casos donde $n - 3$ cae por debajo de la base.
- **Demostrar la recíproca.** Partir de $P(k+1)$ y llegar a algo verdadero no demuestra $P(k+1)$: hay que ir de $P(k)$ a $P(k+1)$.
- **Cambiar el enunciado a mitad de camino.** La hipótesis inductiva es exactamente $P(k)$; si el paso necesita algo más fuerte, hay que **fortalecer** el enunciado y demostrar el más fuerte (es lo que hace la inducción fuerte con $Q(n)$).

## De la recursión al programa: la correspondencia con las funciones recursivas

Una definición recursiva se traduce casi palabra por palabra en un programa. El factorial en Python es

```
def factorial(n):
    if n == 0:          # caso base
        return 1
    return n * factorial(n - 1)   # regla recursiva
```

y la demostración de que el programa es correcto es una inducción sobre $n$: devuelve $0!$ en el caso base y, si `factorial(n - 1)` devuelve $(n-1)!$, `factorial(n)` devuelve $n \cdot (n-1)! = n!$. Además, el programa **termina** porque cada llamada recibe un argumento natural menor: por el buen orden, no hay una cadena infinita decreciente de naturales. Las dos preguntas sobre todo programa recursivo, si es correcto y si termina, se responden con inducción y con buen orden.

El ejemplo clásico son las **torres de Hanói**, el rompecabezas que el matemático francés Édouard Lucas publicó en 1883: tres postes y $n$ discos de tamaños distintos, apilados en el primero. Hay que pasarlos al tercero moviendo un disco a la vez y sin poner nunca uno grande sobre uno chico. La solución recursiva es: mover los $n-1$ discos de arriba al poste auxiliar, mover el disco grande al destino y volver a poner los $n-1$ encima.

*Diagrama: **El árbol de llamadas de `hanoi(3)`.** Cada caja es una llamada a la función, con cuántos discos mueve y de qué poste a cuál. La llamada de 3 discos hace dos llamadas de 2 y, entre ellas, mueve el disco 3 (en ámbar). Cada llamada de 2 hace dos de 1, y cada llamada de 1 mueve un disco. Leídos de izquierda a derecha, los siete movimientos ámbar son la solución: $2^3 - 1 = 7$. La pila de llamadas (*call stack*) llega a 3 niveles, uno por disco.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html#01-diagrama-6))

**Teorema 1.14** (torres de Hanói). El mínimo número de movimientos para pasar $n$ discos de un poste a otro es $H_n = 2^n - 1$.

La idea de la demostración tiene dos mitades: el algoritmo recursivo usa $2^n - 1$ movimientos (una cota superior), y ningún método puede usar menos (una cota inferior), porque el disco más grande obliga a mover dos veces la torre de los $n - 1$.

**Demostración · [Teorema 1.14](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html#c1-hanoi).** Sea $M_n$ el mínimo. **Cota superior.** El algoritmo recursivo usa $A_0 = 0$ y $A_n = 2A_{n-1} + 1$ movimientos. Por inducción, $A_n = 2^n - 1$: vale para $n = 0$ y, si $A_{k} = 2^{k} - 1$, entonces $A_{k+1} = 2(2^k - 1) + 1 = 2^{k+1} - 1$. Así que $M_n \le 2^n - 1$.

**Cota inferior.** Por inducción, $M_n \ge 2^n - 1$. Para $n = 0$ es $0 \ge 0$. Sea $n \ge 1$ y supongamos $M_{n-1} \ge 2^{n-1} - 1$. En cualquier solución, el disco más grande se mueve al menos una vez. Fijémonos en su primer movimiento: en ese momento los otros $n - 1$ discos están todos en el tercer poste (no pueden estar debajo de él ni en el poste al que va), así que antes hubo que llevar una torre de $n - 1$ discos de un poste a otro, al menos $M_{n-1}$ movimientos. Después de su último movimiento, el grande está en el destino y los $n - 1$ discos, en otro poste, deben volver encima: al menos $M_{n-1}$ más. Con el movimiento del grande,

$$
M_n \ge 2M_{n-1} + 1 \ge 2(2^{n-1} - 1) + 1 = 2^n - 1.
$$

Las dos cotas dan $M_n = 2^n - 1$. $\blacksquare$

∎

La leyenda que acompañaba al juego hablaba de 64 discos de oro en un templo, y del fin del mundo cuando los monjes terminaran. Con un movimiento por segundo harían falta $2^{64} - 1 = 18.446.744.073.709.551.615$ segundos: unos 585 mil millones de años.

> **Laboratorio interactivo: Las torres de Hanói: resuelve con 3 a 8 discos y compara los movimientos con la fórmula 2ⁿ − 1**
>
> Mueve los discos tocando primero el poste de origen y después el de destino (o con los botones A, B y C). El contador compara tus movimientos con el mínimo $2^n - 1$. Pulsa «Resolver» para ver la solución recursiva paso a paso, y sube el número de discos para ver cómo se duplica el trabajo.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html#01-lab-2

### Práctica (en la terminal): Hanói en Python: la recursión, la fórmula y el límite de la pila

Vas a generar los movimientos de Hanói con una función recursiva, a comparar su número con $2^n - 1$ y a chocar con el límite de recursión de Python. Entra a la carpeta `discretas` y activa el entorno, como en la práctica anterior (`cd` y `activate`).

1. Guarda este programa como `hanoi.py`:

```
"""Las torres de Hanói: la recursión como programa y la fórmula 2^n - 1.

Uso: python hanoi.py
"""
import sys
import time

def hanoi(n, origen="A", auxiliar="B", destino="C", movs=None):
    """Lista de movimientos (disco, de, a) para pasar n discos de origen a destino."""
    if movs is None:
        movs = []
    if n == 0:                                     # caso base: nada que mover
        return movs
    hanoi(n - 1, origen, destino, auxiliar, movs)  # los n-1 de arriba, al auxiliar
    movs.append((n, origen, destino))              # el disco grande, a su lugar
    hanoi(n - 1, auxiliar, origen, destino, movs)  # los n-1, encima del grande
    return movs

print("3 discos:", "  ".join(f"{d}:{a}->{b}" for d, a, b in hanoi(3)))
for n in (1, 2, 3, 8, 16, 20):
    t0 = time.perf_counter()
    m = len(hanoi(n))
    ms = (time.perf_counter() - t0) * 1000
    print(f"{n:>2} discos: {m:>8} movimientos, 2^n - 1 = {2**n - 1:>8}  ({ms:7.1f} ms)")

def profundidad(n):
    return 0 if n == 0 else 1 + profundidad(n - 1)

print("Límite de recursión de Python:", sys.getrecursionlimit())
print("profundidad(900) =", profundidad(900))
try:
    profundidad(5000)
except RecursionError as e:
    print("profundidad(5000) -> RecursionError:", e)
```

2. Córrelo:

```
# Windows
python hanoi.py

# macOS y Linux
python3 hanoi.py
```

**Qué observar:** con 3 discos salen los siete movimientos del árbol de llamadas, y el disco 3 se mueve en el centro. En todas las filas el número de movimientos es $2^n - 1$, y el tiempo se duplica, más o menos, con cada disco: con 20 discos son más de un millón de movimientos. La profundidad de la recursión de Hanói es solo $n$, pero `profundidad(5000)` choca con el límite de 1000 llamadas anidadas que Python fija por omisión para no agotar la pila: la recursión tiene un costo de memoria que la inducción no tiene.

Esta correspondencia entre recursión e inducción está en el corazón de la tecnología actual. Los compiladores e intérpretes representan el programa como un árbol de sintaxis y lo recorren con funciones recursivas, una por regla de la gramática. Los formatos JSON y XML son definiciones recursivas: un valor puede contener listas y objetos que contienen valores. Y los **asistentes de demostración** (*proof assistants*) como Lean, Rocq (antes Coq) e Isabelle definen los naturales, las listas y los árboles por recursión y generan automáticamente el principio de inducción de cada tipo. Los lenguajes funcionales, como Haskell, se estudian en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/temario.html), y las funciones recursivas como modelo de cómputo, en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html).

> **Un caso real.** CompCert es un compilador del lenguaje C cuya corrección está demostrada formalmente en el asistente Coq: el código de máquina que produce hace lo mismo que el programa fuente. El proyecto, que dirige Xavier Leroy desde mediados de los años 2000, se usa en la industria aeronáutica y en otros sistemas críticos. Casi todas sus demostraciones son inducciones estructurales sobre los árboles de sintaxis de los programas, como la de las hojas de este capítulo, pero con miles de casos. En 2011, un estudio que buscaba errores en compiladores de C con programas generados al azar (Csmith) encontró cientos de errores en GCC y en LLVM, y ninguno en la parte demostrada de CompCert.

> **En la práctica.** **Comprobar y demostrar en un equipo de software.** Las pruebas automáticas de un programa (*tests*) son comprobaciones: verifican unos casos, como la primera práctica. Las herramientas de **pruebas basadas en propiedades** (*property-based testing*), como Hypothesis en Python o QuickCheck en Haskell, generan cientos de casos al azar y buscan un contraejemplo, que es el método del polinomio de Euler hecho en serio. Cuando un error sería demasiado caro (un compilador, el núcleo de un sistema operativo, un protocolo criptográfico) se pasa a la demostración formal con un asistente: el núcleo seL4 se verificó en Isabelle en 2009.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Demuestra por inducción que $1 + 3 + 5 + \dots + (2n - 1) = n^2$ para todo $n \ge 1$.

**Pista.** En el paso, el término que se agrega es $2(k+1) - 1 = 2k + 1$.

**Solución.** Base: $1 = 1^2$. Paso: si $1 + \dots + (2k-1) = k^2$, sumando $2k+1$ queda $k^2 + 2k + 1 = (k+1)^2$.

**Ejercicio 1.2** ★☆☆. Demuestra que $3$ divide a $n^3 - n$ para todo $n \ge 0$.

**Pista.** Calcula $(k+1)^3 - (k+1) - (k^3 - k)$.

**Solución.** Base: $0^3 - 0 = 0$. La diferencia es $3k^2 + 3k$, múltiplo de 3; si $3 \mid k^3 - k$, entonces $(k+1)^3 - (k+1) = (k^3 - k) + 3(k^2 + k)$ es múltiplo de 3.

**Ejercicio 1.3** ★★☆. ¿Qué montos de recarga se pueden pagar con fichas de 4 y de 7 créditos? Encuentra el mayor monto imposible y demuestra que todos los mayores son posibles.

**Pista.** Revisa los montos de 1 a 20 y busca cuatro posibles seguidos.

**Solución.** El mayor imposible es 17. Los montos 18, 19, 20 y 21 son posibles ($18 = 4 + 7 + 7$, $19 = 4 \cdot 3 + 7$, $20 = 4 \cdot 5$, $21 = 7 \cdot 3$). Por inducción fuerte, si $n \ge 22$, $n - 4 \ge 18$ es posible y se agrega una ficha de 4. En general, con fichas coprimas $a$ y $b$, el mayor imposible es $ab - a - b$.

**Ejercicio 1.4** ★★☆. Demuestra por inducción fuerte que $F_n \ge \varphi^{n-2}$ para todo $n \ge 1$, donde $\varphi = (1 + \sqrt 5)/2$ cumple $\varphi^2 = \varphi + 1$.

**Pista.** Casos base $n = 1$ y $n = 2$. En el paso, $\varphi^{n-3} + \varphi^{n-4} = \varphi^{n-4}(\varphi + 1)$.

**Solución.** $F_1 = 1 \ge \varphi^{-1}$ y $F_2 = 1 = \varphi^0$. Para $n \ge 3$: $F_n = F_{n-1} + F_{n-2} \ge \varphi^{n-3} + \varphi^{n-4} = \varphi^{n-4}(\varphi + 1) = \varphi^{n-4}\varphi^2 = \varphi^{n-2}$.

**Ejercicio 1.5** ★★★. Define la **altura** de un árbol binario lleno por recursión ($0$ para un vértice; $1 + \max(\text{altura}(T_1), \text{altura}(T_2))$ para una raíz con dos subárboles) y demuestra por inducción estructural que un árbol de altura $a$ tiene a lo sumo $2^a$ hojas.

**Pista.** Las hojas del árbol son las de $T_1$ más las de $T_2$, y cada subárbol tiene altura a lo sumo $a - 1$.

**Solución.** Base: un vértice tiene altura 0 y $1 = 2^0$ hojas. Regla: si $T$ tiene altura $a$, sus subárboles tienen altura $\le a - 1$, así que a lo sumo $2^{a-1}$ hojas cada uno, y $T$ tiene a lo sumo $2 \cdot 2^{a-1} = 2^a$.

## La idea clave

La inducción convierte un problema infinito en dos finitos: demostrar el primer caso y demostrar que cada caso arrastra al siguiente. Funciona porque los naturales están bien ordenados: si hubiera un contraejemplo, habría un primer contraejemplo, y el caso anterior lo arrastraría. La inducción fuerte supone todos los casos anteriores; la estructural sigue las reglas con que se construyen las cadenas, las listas y los árboles. La recursión es la misma idea usada para definir: un caso base y una regla, como en el factorial, Fibonacci o las torres de Hanói, cuyo mínimo de $2^n - 1$ movimientos se demuestra con una cota superior y una inferior. Para demostrar algo de todos los casos, basta demostrar el primero y que cada caso arrastra al siguiente.

## Pruébate

### Pruébate

- **¿Qué dos cosas hay que demostrar en una inducción común?**
  Respuesta: El paso base, $P(n_0)$, y el paso inductivo: que para todo $k \ge n_0$, $P(k)$ implica $P(k+1)$.
- **¿Qué principio se usa para demostrar que la inducción funciona?**
  Respuesta: El buen orden: todo conjunto no vacío de naturales tiene un mínimo. Si hubiera contraejemplos, el menor de ellos tendría un anterior verdadero que lo arrastraría.
- **¿Cuándo conviene la inducción fuerte?**
  Respuesta: Cuando el caso $n$ depende de casos lejanos, no solo de $n - 1$: las fichas de 3 y 5 usan $n - 3$, y la factorización en primos usa dos factores cualesquiera menores que $n$.
- **¿Dónde falla la demostración de los caballos?**
  Respuesta: En el paso de 1 a 2: los grupos $\{1\}$ y $\{2\}$ no comparten caballos, así que el color no se transmite.
- **Un árbol binario lleno tiene 12 vértices internos. ¿Cuántas hojas tiene?**
  Respuesta: 13, porque las hojas son siempre los internos más uno.
- **¿Por qué termina una función recursiva cuyo argumento natural baja en cada llamada?**
  Respuesta: Porque no existe una sucesión infinita estrictamente decreciente de naturales: el conjunto de sus valores tendría un mínimo, del que no se podría bajar.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los axiomas de Peano y cuál de ellos es el principio de inducción?
   Pista: busca «axiomas de Peano 1889 inducción».
2. ¿Qué es la inducción transfinita y sobre qué conjuntos funciona en lugar de los naturales?
   Pista: busca «inducción transfinita ordinales».
3. ¿Por qué Python no optimiza la recursión de cola y qué lenguajes sí lo hacen?
   Pista: busca «tail call optimization Python Guido».
4. ¿Qué es la función de Ackermann y por qué no se puede definir solo con recursión primitiva?
   Pista: busca «función de Ackermann recursión primitiva».
5. ¿Cómo genera Lean el principio de inducción de un tipo de datos que defines tú?
   Pista: busca «Lean 4 inductive types recursor».

## Para saber más

### Para saber más

- [Mathematics for Computer Science](https://courses.csail.mit.edu/6.042/spring18/mcs.pdf) · el libro de Lehman, Leighton y Meyer del MIT, gratuito, con capítulos sobre inducción y tipos de datos recursivos, en inglés
- [Discrete Mathematics: An Open Introduction](https://discrete.openmathbooks.org/dmoi3.html) · el libro abierto de Oscar Levin, con la inducción en el capítulo 2, en inglés
- [Natural Number Game](https://adam.math.hhu.de/#/g/leanprover-community/nng4) · demuestra por inducción las propiedades de la suma y el producto en Lean, en el navegador, en inglés
- [CompCert](https://compcert.org/) · el compilador de C verificado del caso real, en inglés
- [Sucesión A000225 en la OEIS](https://oeis.org/A000225) · la sucesión 2^n - 1 de Hanói y sus otras apariciones, en inglés
