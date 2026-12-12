---
titulo: "Funciones generadoras"
curso: "Matemáticas discretas"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Funciones generadoras

*Una sucesión infinita cabe en una sola expresión si se cuelga de las potencias de x. Con ese truco, contar formas de pagar el metro, repartir dados o equilibrar paréntesis se vuelve multiplicar polinomios, y resolver una recurrencia se vuelve despejar una ecuación.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html.

El material de Computación está en proceso de curado: puede tener errores.

## Una sucesión como tendedero de coeficientes

La máquina de pasajes de la Línea 1 del metro de Ciudad Ejemplo acepta monedas de 1, 2 y 5. El pasaje cuesta 10. ¿De cuántas maneras se puede pagar exacto, si solo importa cuántas monedas de cada tipo se echan y no el orden?

Se puede enumerar: dos de 5; una de 5 con cinco de 1, o con una de 2 y tres de 1, o con dos de 2 y una de 1; y así. Es fácil equivocarse, y la lista no dice nada sobre un pasaje de 37 o de 100. Hay una forma de hacer la cuenta sin enumerar, inventada por Abraham de Moivre en 1730 y llevada muy lejos por Euler: guardar cada respuesta como el coeficiente de una potencia de una variable $x$.

> **Imagínalo así.** Piensa en un tendedero con broches numerados 0, 1, 2, 3… En el broche $n$ cuelgas el número $a_n$. El tendedero no es una cuenta que se haga: es un lugar donde exhibir la sucesión completa, en orden, sin perder ninguna pieza. Herbert Wilf, que escribió el libro clásico del tema, usó esa misma imagen. La gracia es que este tendedero se puede sumar, multiplicar y derivar, y al hacerlo las piezas colgadas se reordenan solas.

**Definición 5.1** (función generadora ordinaria). La **función generadora ordinaria** (*ordinary generating function*) de la sucesión $(a_0,a_1,a_2,\dots)$ es la serie

$$
A(x)=\sum_{n\ge 0}a_n x^n = a_0+a_1x+a_2x^2+\cdots
$$

Escribimos $[x^n]A(x)=a_n$ para el **coeficiente** de $x^n$ en $A(x)$.

*Diagrama: **La sucesión colgada en el tendedero.** Arriba, los broches $x^0,x^1,\dots,x^{10}$ y en cada uno un coeficiente: las formas de pagar $0,1,\dots,10$ con monedas de 1, 2 y 5. Abajo, la misma información escrita de tres maneras: como lista, como serie y como fracción cerrada. La fracción ocupa una línea y contiene la lista entera.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#05-diagrama-1))

Tres ejemplos que vuelven en todo el capítulo:

- La sucesión constante $(1,1,1,\dots)$ tiene función generadora $1+x+x^2+\cdots$. Más abajo veremos que esa serie «es» $1/(1-x)$.
- La fila $n$ del triángulo de Pascal, $\binom n0,\binom n1,\dots,\binom nn$, tiene función generadora $(1+x)^n$: es el teorema del binomio del capítulo 2, leído al revés.
- La sucesión de formas de pagar con monedas de 1, 2 y 5 tendrá función generadora $\dfrac{1}{(1-x)(1-x^2)(1-x^5)}$, y la respuesta a la pregunta del metro será el coeficiente de $x^{10}$, que es 10.

La $x$ no es un número que vayamos a reemplazar. Es una etiqueta: el exponente dice en qué broche está cada coeficiente. Por eso nunca preguntamos si la serie converge, y por eso la teoría que sigue se llama de **series formales**.

## Series formales de potencias y sus operaciones

**Definición 5.2** (series formales). Una **serie formal de potencias** (*formal power series*) con coeficientes racionales es una sucesión $(a_n)_{n\ge0}$ escrita como $\sum_n a_nx^n$. El conjunto de todas se escribe $\mathbb Q[[x]]$. Dos series son iguales si tienen los mismos coeficientes, y se suman y multiplican así:

$$
\sum_n a_nx^n+\sum_n b_nx^n=\sum_n (a_n+b_n)x^n,
$$

$$
\Big(\sum_n a_nx^n\Big)\Big(\sum_n b_nx^n\Big)=\sum_n\Big(\sum_{k=0}^{n}a_kb_{n-k}\Big)x^n .\tag{5.1}
$$

El producto es el de los polinomios llevado al infinito: para obtener $x^n$ hay que elegir $x^k$ de un factor y $x^{n-k}$ del otro, de todas las formas posibles. La suma interior se llama **convolución** (*convolution*) de las dos sucesiones, y cada coeficiente del producto depende solo de una cantidad finita de coeficientes de los factores. Por eso no hace falta ninguna convergencia.

*Diagrama: **El producto de dos series es una convolución.** Una tabla con los coeficientes $a_0,\dots,a_4$ en las filas y $b_0,\dots,b_4$ en las columnas; cada casilla es un producto $a_kb_j$. Las casillas de un mismo color forman una diagonal $k+j=n$, y su suma es el coeficiente de $x^n$ en el producto. El coeficiente de $x^3$ (morado) junta cuatro casillas: $a_0b_3+a_1b_2+a_2b_1+a_3b_0$.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#05-diagrama-2))

Con estas operaciones, $\mathbb Q[[x]]$ es un anillo conmutativo: valen las leyes asociativa, conmutativa y distributiva, con el $0$ y el $1$ de siempre. La pregunta interesante es cuándo se puede dividir.

**Proposición 5.3** (inversas). Una serie $A(x)=\sum a_nx^n$ tiene inversa multiplicativa en $\mathbb Q[[x]]$ si y solo si $a_0\neq0$.

La idea: el producto $A(x)B(x)=1$ es un sistema de ecuaciones triangular, y se resuelve de arriba abajo siempre que se pueda dividir por $a_0$.

**Demostración · [Proposición 5.3](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-inversa).** Si $A(x)B(x)=1$, el coeficiente constante da $a_0b_0=1$, así que $a_0\neq0$.

Recíprocamente, supongamos $a_0\neq0$. Buscamos $B(x)=\sum b_nx^n$ con $[x^0](AB)=1$ y $[x^n](AB)=0$ para $n\ge1$. Por [(5.1)](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#eq:fg-producto) eso es

$$
a_0b_0=1,\qquad a_0b_n+a_1b_{n-1}+\cdots+a_nb_0=0\quad(n\ge1).
$$

La primera ecuación da $b_0=1/a_0$. Si ya conocemos $b_0,\dots,b_{n-1}$, la ecuación $n$ da

$$
b_n=-\frac{1}{a_0}\sum_{k=1}^{n}a_kb_{n-k},
$$

que está bien definido. Por inducción fuerte (capítulo 1) quedan determinados todos los $b_n$, y la serie $B$ así construida cumple $AB=1$. $\square$

∎

**Ejemplo 5.4** (la serie geométrica). Con $A(x)=1-x$ se obtiene $b_0=1$ y $b_n=b_{n-1}$, es decir, $b_n=1$ para todo $n$. Así,

$$
\frac{1}{1-x}=\sum_{n\ge0}x^n,\qquad\text{y en general}\qquad \frac{1}{1-cx}=\sum_{n\ge0}c^nx^n .\tag{5.2}
$$

En cambio, $x$ no tiene inversa: $1/x$ no es una serie de potencias.

Cada operación sobre la serie hace algo concreto con la sucesión. Conviene tener la tabla a mano:

| Operación sobre $A(x)$ | Efecto sobre $(a_n)$ |
|---|---|
| $x\,A(x)$ | corre todo un lugar a la derecha: $(0,a_0,a_1,\dots)$ |
| $\big(A(x)-a_0\big)/x$ | corre a la izquierda y pierde $a_0$: $(a_1,a_2,\dots)$ |
| $A(cx)$ | multiplica el término $n$ por $c^n$ |
| $x\,A'(x)$ | multiplica el término $n$ por $n$ (la derivada es formal: $\sum na_nx^{n-1}$) |
| $A(x)/(1-x)$ | sumas parciales: $(a_0,\ a_0+a_1,\ a_0+a_1+a_2,\dots)$ |

La última fila es [(5.1)](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#eq:fg-producto) con $b_n=1$. Aplicada $k$ veces a la serie geométrica da el resultado más usado del capítulo.

**Teorema 5.5** (potencias negativas de 1 − x). Para todo entero $k\ge1$,

$$
\frac{1}{(1-x)^k}=\sum_{n\ge0}\binom{n+k-1}{k-1}x^n .\tag{5.3}
$$

**Demostración · [Teorema 5.5](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-potencia-negativa).** $1/(1-x)^k$ es el producto de $k$ copias de $1+x+x^2+\cdots$. Al multiplicarlas, cada término $x^n$ del resultado sale de elegir $x^{e_1}$ en la primera copia, $x^{e_2}$ en la segunda, y así, con $e_1+e_2+\cdots+e_k=n$ y cada $e_i\ge0$. Como todos los coeficientes valen 1, el coeficiente de $x^n$ es el número de soluciones de esa ecuación en naturales. Por estrellas y barras (capítulo 2), son $n$ estrellas y $k-1$ barras en una fila de $n+k-1$ lugares: $\binom{n+k-1}{k-1}$. $\square$

∎

Una advertencia sobre la palabra «formal». Si la serie converge cerca de $0$, como $\sum x^n$ para $|x|<1$, la identidad de series coincide con una identidad de funciones, y eso permite usar el cálculo: derivar, sacar raíces, desarrollar en serie de Taylor. Una función analítica cerca de $0$ tiene una sola serie de Taylor, así que si dos expresiones coinciden como funciones en un intervalo alrededor de $0$, tienen los mismos coeficientes. Usaremos ese puente una vez, con los números de Catalan.

## Resolver recurrencias con funciones generadoras

El capítulo 4 resolvió las recurrencias lineales con la ecuación característica. Las funciones generadoras dan otro camino, más mecánico y que además funciona con recurrencias que la ecuación característica no ve, como la de Catalan. La receta tiene cinco pasos.

*Diagrama: **El método, de la recurrencia a la fórmula.** Cinco pasos en fila. ① Multiplicar la recurrencia por $x^n$ y sumar sobre todos los $n$ donde vale. ② Reconocer cada suma como $A(x)$ corrida (la tabla de operaciones). ③ Despejar $A(x)$: queda una fracción. ④ Partir la fracción en fracciones simples. ⑤ Leer el coeficiente de $x^n$ en cada fracción con la serie geométrica. Debajo, el ejemplo de las torres de Hanói recorre los cinco pasos.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#05-diagrama-3))

**Ejemplo 5.6** (las torres de Hanói). En el capítulo 1, mover $n$ discos cuesta $h_n=2h_{n-1}+1$ movimientos, con $h_0=0$. Sea $H(x)=\sum h_nx^n$.

① Multiplicamos por $x^n$ y sumamos para $n\ge1$: $\sum_{n\ge1}h_nx^n=2\sum_{n\ge1}h_{n-1}x^n+\sum_{n\ge1}x^n$.

② La izquierda es $H(x)-h_0=H(x)$. La primera suma de la derecha es $2xH(x)$ y la segunda, $x/(1-x)$.

③ $H(x)(1-2x)=\dfrac{x}{1-x}$, así que $H(x)=\dfrac{x}{(1-x)(1-2x)}$.

④ Buscamos $\dfrac{x}{(1-x)(1-2x)}=\dfrac{\alpha}{1-2x}+\dfrac{\beta}{1-x}$. Con denominador común, $x=\alpha(1-x)+\beta(1-2x)$. En $x=1$ sale $\beta=-1$; en $x=\tfrac12$ sale $\alpha=1$.

⑤ Por [(5.2)](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#eq:fg-geom), $h_n=[x^n]\Big(\dfrac{1}{1-2x}-\dfrac{1}{1-x}\Big)=2^n-1$.

El paso ③ revela algo general: el denominador $1-2x$ es la recurrencia misma, escrita al revés. Eso vale siempre.

**Proposición 5.7** (recurrencias lineales y fracciones). Sean $c_1,\dots,c_d$ números con $c_d\neq0$. Una sucesión cumple $a_n=c_1a_{n-1}+\cdots+c_da_{n-d}$ para todo $n\ge d$ si y solo si su función generadora es

$$
A(x)=\frac{P(x)}{Q(x)},\qquad Q(x)=1-c_1x-c_2x^2-\cdots-c_dx^d,
$$

con $P$ un polinomio de grado menor que $d$.

**Demostración · [Proposición 5.7](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-racional).** Calculemos el coeficiente de $x^n$ en $Q(x)A(x)$. Por [(5.1)](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#eq:fg-producto) es $a_n-c_1a_{n-1}-\cdots-c_da_{n-d}$, con la convención $a_m=0$ si $m<0$.

Si la recurrencia vale para $n\ge d$, esos coeficientes son $0$ desde $n=d$ en adelante, así que $Q(x)A(x)=P(x)$ es un polinomio de grado menor que $d$. Como $Q$ tiene término constante $1$, es invertible ([Proposición 5.3](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-inversa)) y $A=P/Q$.

Recíprocamente, si $A=P/Q$ con $\deg P<d$, entonces $QA=P$ y el coeficiente de $x^n$ de $QA$ es $0$ para $n\ge d$: esa es la recurrencia. $\square$

∎

Si $Q(x)=(1-r_1x)\cdots(1-r_dx)$, los $r_i$ son justo las raíces del polinomio característico $t^d-c_1t^{d-1}-\cdots-c_d$ del capítulo 4: basta cambiar $x$ por $1/t$ y multiplicar por $t^d$. Las dos teorías dicen lo mismo, y las fracciones parciales hacen el trabajo de las condiciones iniciales.

**Teorema 5.8** (fórmula de Binet). Los números de Fibonacci, $F_0=0$, $F_1=1$, $F_n=F_{n-1}+F_{n-2}$, cumplen

$$
F_n=\frac{\varphi^n-\psi^n}{\sqrt5},\qquad \varphi=\frac{1+\sqrt5}{2},\quad\psi=\frac{1-\sqrt5}{2}.
$$

**Demostración · [Teorema 5.8](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-binet).** Por la [Proposición 5.7](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-racional), $F(x)=P(x)/(1-x-x^2)$ con $P$ de grado menor que 2. Para hallar $P$ comparamos los dos primeros coeficientes de $(1-x-x^2)F(x)$: el constante es $F_0=0$ y el de $x$ es $F_1-F_0=1$. Así $P(x)=x$ y

$$
F(x)=\frac{x}{1-x-x^2}.
$$

Las raíces de $t^2-t-1$ son $\varphi$ y $\psi$, con $\varphi+\psi=1$ y $\varphi\psi=-1$; por eso $(1-\varphi x)(1-\psi x)=1-x-x^2$. Además $\varphi-\psi=\sqrt5$, y

$$
\frac{1}{1-\varphi x}-\frac{1}{1-\psi x}=\frac{(1-\psi x)-(1-\varphi x)}{(1-\varphi x)(1-\psi x)}=\frac{\sqrt5\,x}{1-x-x^2}.
$$

Luego $F(x)=\dfrac{1}{\sqrt5}\Big(\dfrac{1}{1-\varphi x}-\dfrac{1}{1-\psi x}\Big)$, y por [(5.2)](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#eq:fg-geom) el coeficiente de $x^n$ es $(\varphi^n-\psi^n)/\sqrt5$. $\square$

∎

Como $|\psi|<1$, el término $\psi^n/\sqrt5$ se achica enseguida: $F_n$ es el entero más cercano a $\varphi^n/\sqrt5$. La raíz de mayor módulo del denominador manda en el crecimiento, y esa observación es el comienzo de la **combinatoria analítica** (*analytic combinatorics*), que lee la velocidad de crecimiento de una sucesión en las singularidades de su función generadora.

> **Laboratorio interactivo: La división larga de series**
>
> Escribe el numerador y el denominador de una fracción $P(x)/Q(x)$ y mira cómo la división, paso a paso, va soltando los coeficientes de la serie. Debajo, la misma sucesión calculada con la recurrencia que se lee en $Q$. Prueba los ejemplos (Fibonacci, Hanói, potencias de 2) y después cambia un coeficiente del denominador.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#05-lab-3

### Práctica (en la terminal): De la serie a la fórmula con SymPy

Vas a crear la carpeta `discretas` con un entorno virtual y SymPy, la biblioteca de álgebra simbólica de Python, y a repetir las cuentas de esta sección: la serie de Fibonacci, sus fracciones parciales, la fórmula cerrada y el camino inverso, de unos términos a la función generadora. Necesitas Python 3.10 o más reciente. Si ya creaste la carpeta en otro capítulo, solo entra y activa el entorno.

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

1. Guarda este programa como `generadoras.py` dentro de `discretas`:

```
"""Funciones generadoras con SymPy: de la serie a la fórmula cerrada y de vuelta.

Uso: python generadoras.py
"""
from sympy import symbols, series, apart, simplify, sqrt, rsolve, Function, sequence, fibonacci

x, n = symbols("x n")

# 1. La función generadora de Fibonacci y sus primeros coeficientes
F = x / (1 - x - x**2)
print("Serie de x/(1-x-x^2):", series(F, x, 0, 12))

# 2. Fracciones parciales: las dos raíces de 1 - x - x^2 aparecen en el denominador
print("Fracciones parciales:", apart(F, x, full=True).doit())

# 3. La misma recurrencia resuelta por SymPy (método de la ecuación característica)
f = Function("f")
cerrada = rsolve(f(n) - f(n - 1) - f(n - 2), f(n), {f(0): 0, f(1): 1})
print("Fórmula cerrada:", simplify(cerrada))
print("F(20) con la fórmula:", simplify(cerrada.subs(n, 20)), "| con sympy.fibonacci:", fibonacci(20))

# 4. Al revés: de los primeros términos a la recurrencia y a la función generadora
torres = sequence(2**n - 1, (n, 0, 20))            # 0, 1, 3, 7, 15, ... (las torres de Hanói)
print("Recurrencia y función generadora de 2^n - 1:", torres.find_linear_recurrence(20, gfvar=x))

# 5. Catalan: la serie de (1 - sqrt(1 - 4x)) / (2x)
C = (1 - sqrt(1 - 4 * x)) / (2 * x)
print("Catalan:", series(C, x, 0, 9))
```

2. Córrelo:

```
# Windows
python generadoras.py

# macOS y Linux
python3 generadoras.py
```

3. Cambia en el punto 4 la sucesión por `3**n + n` y mira qué recurrencia encuentra.

**Qué observar:** la serie muestra los Fibonacci como coeficientes ($x+x^2+2x^3+3x^4+5x^5+\cdots$). Los denominadores de las fracciones parciales se anulan en $x=\frac{\sqrt5-1}{2}=1/\varphi$ y en $x=-\frac{1+\sqrt5}{2}=1/\psi$: son los recíprocos de las raíces características, como dice la [Proposición 5.7](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-racional). Para $2^n-1$, SymPy devuelve los coeficientes `[3, -2]` (es decir, $a_n=3a_{n-1}-2a_{n-2}$) y la fracción $x/((x-1)(2x-1))$, la misma de las torres de Hanói con otro signo arriba y abajo. La recurrencia de orden 2 aparece porque $2^n-1$ mezcla las raíces 1 y 2. La última línea anticipa la sección de Catalan.

## Contar con productos: monedas, dados y particiones de enteros

Las funciones generadoras brillan cuando un objeto se arma eligiendo piezas independientes. La regla es una sola.

**Proposición 5.9** (regla del producto). Supongamos que hay $a_k$ objetos de tipo $\mathcal A$ de peso $k$ y $b_j$ objetos de tipo $\mathcal B$ de peso $j$. El número de pares $(\alpha,\beta)$, con $\alpha$ de tipo $\mathcal A$, $\beta$ de tipo $\mathcal B$ y peso total $n$, es $[x^n]\,A(x)B(x)$.

**Demostración · [Proposición 5.9](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-regla-producto).** Los pares de peso total $n$ se reparten según el peso $k$ de su primera componente, con $0\le k\le n$. Para cada $k$ hay $a_k$ elecciones de $\alpha$ y $b_{n-k}$ de $\beta$, así que por las reglas de la suma y del producto (capítulo 2) son $\sum_{k=0}^na_kb_{n-k}$ pares. Por [(5.1)](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#eq:fg-producto), eso es $[x^n]A(x)B(x)$. $\square$

∎

Por inducción vale para cualquier número finito de factores, y también para un producto infinito $\prod_k(1+u_k(x))$ siempre que cada $u_k$ empiece en una potencia $x^{m_k}$ con $m_k\to\infty$. En ese caso cada coeficiente depende solo de los primeros factores, y el producto infinito tiene sentido como serie formal.

### Monedas

Volvamos al metro. Elegir las monedas de 1 es elegir cuántas echar, $0,1,2,\dots$; su peso es el monto que aportan. Su función generadora es $1+x+x^2+\cdots=1/(1-x)$. Las de 2 aportan montos $0,2,4,\dots$: $1/(1-x^2)$. Las de 5, $1/(1-x^5)$. Por la regla del producto,

$$
\sum_{n\ge0}(\text{formas de pagar }n)\,x^n=\frac{1}{(1-x)(1-x^2)(1-x^5)}
$$

$$
=1+x+2x^2+2x^3+3x^4+4x^5+\cdots+10x^{10}+\cdots
$$

Ahí está la respuesta: 10 formas de pagar el pasaje. Con la misma cuenta hay 29 formas de pagar 20.

*Diagrama: **Cada término del producto es una forma de pagar.** Tres filas, una por moneda, con sus potencias: $1,x,x^2,\dots$ para la de 1; $1,x^2,x^4,\dots$ para la de 2; $1,x^5,x^{10}$ para la de 5. Una forma de pagar 10 es elegir un término de cada fila cuyo exponente sume 10: $x^3\cdot x^2\cdot x^5$ es «tres de 1, una de 2 y una de 5». Las diez formas aparecen abajo, cada una con sus tres exponentes.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#05-diagrama-4))

Si el orden importara (la máquina registra la secuencia de monedas), contaríamos sucesiones y no multiconjuntos. Una sucesión de $m$ monedas tiene función generadora $(x+x^2+x^5)^m$, y sumando sobre $m$ con [(5.2)](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#eq:fg-geom) queda $1/(1-x-x^2-x^5)$, cuyo coeficiente de $x^{10}$ es 128. Multiconjunto o sucesión: es la misma diferencia entre combinaciones y permutaciones del capítulo 2, ahora en forma de serie.

> **Laboratorio interactivo: El cambio de monedas**
>
> Elige las denominaciones que acepta la máquina y el monto a pagar. Mira cada factor $1/(1-x^m)$ como una fila de potencias, el producto truncado y, resaltado, el coeficiente que responde la pregunta. Para montos pequeños aparece la lista de todas las formas. Compara con el conteo cuando el orden importa.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#05-lab-1

### Dados

Un dado común tiene función generadora $x+x^2+\cdots+x^6$: una cara de cada valor. Por la regla del producto, la distribución de la suma de dos dados está en

$$
(x+x^2+\cdots+x^6)^2=x^2+2x^3+3x^4+4x^5+5x^6+6x^7+5x^8+\cdots+x^{12}.
$$

¿Hay otros dos dados, con caras de números positivos, que den exactamente la misma distribución? Factoricemos: $x+\cdots+x^6=x(1+x)(1+x+x^2)(1-x+x^2)$. El cuadrado tiene cada factor dos veces, y podemos repartirlos de otra manera entre dos dados, con dos condiciones: cada dado debe tener 6 caras (su polinomio vale 6 en $x=1$) y ninguna cara 0 (cada uno se lleva una $x$). El factor $1-x+x^2$ vale 1 en $x=1$, así que se puede mover. La única alternativa es

$$
x(1+x)(1+x+x^2)=x+2x^2+2x^3+x^4,
$$

$$
x(1+x)(1+x+x^2)(1-x+x^2)^2=x+x^3+x^4+x^5+x^6+x^8 :
$$

un dado con caras 1, 2, 2, 3, 3, 4 y otro con 1, 3, 4, 5, 6, 8. Son los **dados de Sicherman**, que George Sicherman encontró y Martin Gardner publicó en 1978. La factorización única de polinomios convierte un rompecabezas en una cuenta.

### Particiones de enteros

Una **partición** (*partition*) de $n$ es una forma de escribirlo como suma de enteros positivos sin importar el orden: $4=3+1=2+2=2+1+1=1+1+1+1$. Hay 5, y se escribe $p(4)=5$. Una partición es elegir cuántas partes de tamaño 1, cuántas de tamaño 2, y así: es pagar $n$ con monedas de todas las denominaciones. Por la regla del producto,

$$
\sum_{n\ge0}p(n)\,x^n=\prod_{k\ge1}\frac{1}{1-x^k}.
$$

La sucesión crece muy rápido: $p(10)=42$ y $p(100)=190.569.292$. No hay fórmula cerrada sencilla, pero sí una identidad que Euler demostró en 1748 con un par de líneas.

**Teorema 5.10** (Euler). Para todo $n$, el número de particiones de $n$ en partes **distintas** es igual al número de particiones de $n$ en partes **impares**.

Por ejemplo, para $n=6$: en partes distintas, $6$, $5+1$, $4+2$, $3+2+1$; en partes impares, $5+1$, $3+3$, $3+1+1+1$, $1+1+1+1+1+1$. Son 4 y 4.

**Demostración · [Teorema 5.10](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-euler-particiones).** En una partición en partes distintas, cada tamaño $k$ aparece 0 o 1 veces, así que su función generadora es $\prod_{k\ge1}(1+x^k)$. En una en partes impares, cada tamaño impar aparece cualquier número de veces: $\prod_{k\ge1}\frac{1}{1-x^{2k-1}}$. Como $1+x^k=\dfrac{1-x^{2k}}{1-x^k}$,

$$
\prod_{k\ge1}(1+x^k)=\prod_{k\ge1}\frac{1-x^{2k}}{1-x^k}=\frac{(1-x^2)(1-x^4)(1-x^6)\cdots}{(1-x)(1-x^2)(1-x^3)(1-x^4)\cdots}=\prod_{k\ge1}\frac{1}{1-x^{2k-1}} .
$$

Todo factor de exponente par de arriba se cancela con el de abajo y quedan los impares. Para que la cancelación sea legítima basta mirar un coeficiente fijo $x^n$: solo intervienen los factores con $k\le n$, que son finitos, y en un producto finito la cancelación es álgebra de fracciones. Las dos funciones generadoras son iguales y tienen los mismos coeficientes. $\square$

∎

La demostración no dice cuál partición impar le corresponde a cada partición distinta. Hay una biyección explícita, de James Glaisher (1883): en una partición en partes impares, si una parte $m$ aparece dos veces, se juntan en una parte $2m$, y se repite hasta que no queden partes iguales. El laboratorio la ejecuta.

> **Laboratorio interactivo: Partes distintas y partes impares**
>
> Elige $n$ y recorre sus particiones en partes impares. Cada una se dibuja como una escalera de cajas y, al lado, se transforma paso a paso en una partición en partes distintas juntando las partes repetidas. Los contadores de abajo muestran que las dos listas tienen el mismo largo.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#05-lab-4

### Práctica (en la terminal): Contar multiplicando listas

Vas a multiplicar polinomios representados como listas de Python, sin ninguna biblioteca, para contar formas de pagar, comprobar los dados de Sicherman y verificar el teorema de Euler hasta 30. Entra a `discretas` y activa el entorno, como en la práctica anterior.

1. Guarda este programa como `productos.py`:

```
"""Contar multiplicando polinomios: monedas, dados y particiones.

Un polinomio es una lista de coeficientes: p[k] es el coeficiente de x^k. Sin bibliotecas.
Uso: python productos.py
"""
N = 30                                    # solo interesan los coeficientes hasta x^N

def mult(p, q):
    """Producto de dos polinomios truncado en x^N (la convolución de sus coeficientes)."""
    r = [0] * (N + 1)
    for i, a in enumerate(p):
        if a:
            for j, b in enumerate(q[: N + 1 - i]):
                r[i + j] += a * b
    return r

def geometrica(paso):
    """1 + x^paso + x^(2 paso) + ... = 1 / (1 - x^paso), truncada."""
    return [1 if k % paso == 0 else 0 for k in range(N + 1)]

# 1. Monedas de 1, 2 y 5: de cuántas formas se paga cada monto
monedas = [1] + [0] * N
for m in (1, 2, 5):
    monedas = mult(monedas, geometrica(m))
print("Formas de pagar 0..20 con 1, 2 y 5:", monedas[:21])

# 2. Dos dados comunes y los dados de Sicherman
comun = [0, 1, 1, 1, 1, 1, 1]                       # x + x^2 + ... + x^6
dado_a = [0, 1, 2, 2, 1]                            # caras 1, 2, 2, 3, 3, 4
dado_b = [0, 1, 0, 1, 1, 1, 1, 0, 1]                # caras 1, 3, 4, 5, 6, 8
print("Sumas con dos dados comunes:", mult(comun, comun)[2:13])
print("Sumas con los de Sicherman: ", mult(dado_a, dado_b)[2:13])

# 3. Particiones en partes distintas y en partes impares (Euler, 1748)
distintas = [1] + [0] * N
impares = [1] + [0] * N
for k in range(1, N + 1):
    distintas = mult(distintas, [1] + [0] * (k - 1) + [1])       # (1 + x^k)
    if k % 2 == 1:
        impares = mult(impares, geometrica(k))                   # 1 / (1 - x^k)
print("Partes distintas:", distintas[:16])
print("Partes impares:  ", impares[:16])
print("¿Iguales hasta", N, "?", distintas == impares)
```

2. Córrelo:

```
# Windows
python productos.py

# macOS y Linux
python3 productos.py
```

3. Agrega la moneda de 10 a la tupla `(1, 2, 5)` y busca cuántas formas hay de pagar 20.

**Qué observar:** la lista de monedas empieza `1, 1, 2, 2, 3, 4, 5, 6, 7, 8, 10` (el pasaje de 10 se paga de 10 formas) y llega a 29 en el monto 20. Las dos líneas de dados son idénticas: `1, 2, 3, 4, 5, 6, 5, 4, 3, 2, 1` para las sumas 2 a 12. Las dos sucesiones de particiones coinciden término a término y la última línea dice `True`. La función `mult` es la convolución [(5.1)](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#eq:fg-producto) escrita como dos ciclos; `numpy.convolve` hace lo mismo, y para polinomios enormes se usa la transformada rápida de Fourier, que multiplica en tiempo $O(N\log N)$ en lugar de $O(N^2)$.

## Los números de Catalan: paréntesis, árboles binarios y triangulaciones

Un intérprete de expresiones recibe $a\cdot b\cdot c\cdot d$ y tiene que decidir en qué orden multiplicar. Con cuatro factores hay cinco formas de poner los paréntesis: $((ab)c)d$, $(a(bc))d$, $(ab)(cd)$, $a((bc)d)$ y $a(b(cd))$. Contar estas formas lleva a contar cadenas de paréntesis que abren y cierran bien, y al final de la sección veremos por qué son el mismo problema.

**Definición 5.11** (números de Catalan). Una cadena de $n$ paréntesis que abren y $n$ que cierran está **balanceada** si, leída de izquierda a derecha, nunca se han cerrado más paréntesis de los que se abrieron. El **número de Catalan** $C_n$ es la cantidad de cadenas balanceadas con $n$ pares. Por convenio $C_0=1$ (la cadena vacía).

Para $n=3$ son cinco: `((()))`, `(()())`, `(())()`, `()(())` y `()()()`. Los primeros valores son $1,1,2,5,14,42,132,429,1430$. Llevan el nombre de Eugène Catalan, que los estudió en 1838, aunque Euler ya los había contado en 1751 como triangulaciones de polígonos y el matemático mongol Minggatu los había usado en China en la década de 1730.

**Lema 5.12** (la recurrencia de Catalan). Para todo $n\ge0$,

$$
C_{n+1}=\sum_{k=0}^{n}C_k\,C_{n-k}.
$$

**Demostración · [Lema 5.12](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-catalan-rec).** Sea $w$ una cadena balanceada con $n+1$ pares. Empieza con un `(`. Sea `)` el paréntesis que lo cierra: el primer lugar donde la cuenta «abiertos menos cerrados» vuelve a 0. Entonces $w=(\,u\,)\,v$, donde $u$ está balanceada (entre esos dos paréntesis la cuenta nunca baja de 1) y $v$ también. Si $u$ tiene $k$ pares, $v$ tiene $n-k$.

Al revés, dadas $u$ con $k$ pares y $v$ con $n-k$, la cadena $(\,u\,)\,v$ está balanceada y tiene $n+1$ pares, y la descomposición de arriba la devuelve a $(u,v)$. Es una biyección entre las cadenas de $n+1$ pares y los pares $(u,v)$ con $k=0,\dots,n$, y por las reglas de la suma y del producto hay $\sum_kC_kC_{n-k}$. $\square$

∎

Esta recurrencia no es lineal con coeficientes constantes: cada término depende de todos los anteriores, multiplicados entre sí. La ecuación característica no sirve, pero la función generadora sí.

**Teorema 5.13** (fórmula de los números de Catalan)

$$
C_n=\frac{1}{n+1}\binom{2n}{n}\qquad\text{para todo }n\ge0.
$$

La idea: la recurrencia dice que la serie $C(x)$ cumple una ecuación de segundo grado; se despeja con la fórmula de siempre y la raíz cuadrada se desarrolla con el binomio de Newton.

**Demostración · [Teorema 5.13](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-catalan-formula).** Sea $C(x)=\sum_{n\ge0}C_nx^n$. La suma del [Lema 5.12](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-catalan-rec) es el coeficiente de $x^n$ en $C(x)^2$, así que

$$
C(x)=1+\sum_{n\ge0}C_{n+1}x^{n+1}=1+x\,C(x)^2 .\tag{5.4}
$$

Hay una sola serie formal que cumple [(5.4)](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#eq:fg-catalan): el coeficiente de $x^{n+1}$ de la derecha usa solo $C_0,\dots,C_n$, así que la ecuación determina los coeficientes uno por uno.

Consideremos la función $g(x)=\dfrac{1-\sqrt{1-4x}}{2x}$ para $0<|x|<\tfrac14$. Por el binomio de Newton, $\sqrt{1-4x}=\sum_{n\ge0}\binom{1/2}{n}(-4x)^n$ converge en ese intervalo. Calculemos esos coeficientes para $n\ge1$:

$$
\binom{1/2}{n}=\frac{\tfrac12\big(\tfrac12-1\big)\cdots\big(\tfrac12-n+1\big)}{n!}=\frac{(-1)^{n-1}\,1\cdot3\cdot5\cdots(2n-3)}{2^n\,n!}.
$$

Como $1\cdot3\cdots(2n-3)=\dfrac{(2n-2)!}{2^{n-1}(n-1)!}$, multiplicando por $(-4)^n$ queda

$$
\binom{1/2}{n}(-4)^n=-\frac{2\,(2n-2)!}{n!\,(n-1)!}=-\frac{2}{n}\binom{2n-2}{n-1}.
$$

Así $\sqrt{1-4x}=1-\sum_{n\ge1}\frac2n\binom{2n-2}{n-1}x^n$, y

$$
g(x)=\sum_{n\ge1}\frac1n\binom{2n-2}{n-1}x^{n-1}=\sum_{m\ge0}\frac{1}{m+1}\binom{2m}{m}x^m .
$$

Esta serie converge para $|x|<\tfrac14$ y $g$ cumple $x\,g^2-g+1=0$, porque es una raíz de esa ecuación de segundo grado. Dos series convergentes que coinciden como funciones tienen los mismos coeficientes, así que la serie de $g$ también cumple [(5.4)](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#eq:fg-catalan) como serie formal. Por la unicidad, es $C(x)$, y su coeficiente $m$ es $\frac{1}{m+1}\binom{2m}{m}$. $\square$

∎

La otra raíz, $\big(1+\sqrt{1-4x}\big)/(2x)$, se descarta porque tiene un término $1/x$: no es una serie de potencias. Y el $4$ de $\sqrt{1-4x}$ dice cuánto crecen: $C_n$ se comporta como $4^n/(n^{3/2}\sqrt\pi)$.

*Diagrama: **Los cinco objetos de Catalan para $n=3$, en cuatro disfraces.** Cinco columnas, una por objeto, y cuatro filas que se corresponden: la cadena de paréntesis; el árbol binario con 3 nodos internos; la triangulación del pentágono; y el camino en la cuadrícula de $3\times3$ que nunca cruza la diagonal. Cada `(` es un paso hacia el este del camino y cada `)`, un paso hacia el norte. La descomposición $(\,u\,)\,v$ se ve en las cuatro filas: subárbol izquierdo y derecho, polígono a cada lado del triángulo de la base, camino antes y después del primer regreso a la diagonal.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#05-diagrama-5))

La misma recurrencia aparece en muchos lugares, y eso basta para probar que todos se cuentan con $C_n$:

- **Árboles binarios** (*binary trees*) con $n$ nodos. Un árbol binario es vacío o es una raíz con un subárbol izquierdo y uno derecho; si el izquierdo tiene $k$ nodos, el derecho tiene $n-1-k$. Es la recurrencia. Para la computación significa que hay $C_n$ formas distintas de un árbol binario de búsqueda con $n$ claves.
- **Triangulaciones** de un polígono convexo de $n+2$ vértices con diagonales que no se cruzan. El lado de la base pertenece a un solo triángulo, cuyo tercer vértice parte el resto en dos polígonos más chicos.
- **Caminos de Dyck** (*Dyck paths*): en una cuadrícula de calles como la del capítulo 2, los caminos más cortos de una esquina a la opuesta de un cuadrado $n\times n$ que nunca cruzan la diagonal. En el capítulo 2 había $\binom{2n}{n}$ caminos sin restricción; la restricción deja uno de cada $n+1$.
- Las formas de poner paréntesis a un producto de $n+1$ factores: la última multiplicación parte los factores en un grupo izquierdo y uno derecho, como la raíz de un árbol. Elegir el orden de multiplicación de una cadena de matrices es un problema clásico de programación dinámica, que está en [Algoritmos](https://aaramirez.github.io/algoritmos/temario.html); la cantidad de órdenes que ese algoritmo evita revisar uno por uno es un número de Catalan.

> **Laboratorio interactivo: Catalan en cuatro disfraces**
>
> Elige $n$ de 1 a 5 y recorre los $C_n$ objetos con los botones. Los cuatro dibujos (paréntesis, árbol binario, triangulación del polígono de $n+2$ lados y camino en la cuadrícula) son el mismo objeto visto de cuatro maneras: al cambiar uno cambian todos. Mira cómo la primera pareja de paréntesis decide la raíz del árbol, el triángulo de la base y el primer regreso del camino a la diagonal.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#05-lab-2

## Funciones generadoras exponenciales

Las funciones generadoras ordinarias cuentan objetos cuyas piezas son intercambiables, como las monedas. Cuando las piezas tienen nombre propio, como las letras de una placa o los barrios de la ciudad, conviene otra versión.

**Definición 5.14** (función generadora exponencial). La **función generadora exponencial** (*exponential generating function*) de $(a_n)$ es

$$
\hat A(x)=\sum_{n\ge0}a_n\frac{x^n}{n!}.
$$

La sucesión $(1,1,1,\dots)$ tiene función generadora exponencial $e^x=\sum x^n/n!$, y la de las permutaciones, $a_n=n!$, es $\sum x^n=1/(1-x)$. El factorial del denominador cambia la forma de multiplicar.

**Proposición 5.15** (producto de funciones exponenciales)

$$
\hat A(x)\,\hat B(x)=\sum_{n\ge0}\Big(\sum_{k=0}^{n}\binom nk a_kb_{n-k}\Big)\frac{x^n}{n!}.
$$

**Demostración · [Proposición 5.15](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-producto-exp).** Por [(5.1)](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#eq:fg-producto), el coeficiente de $x^n$ en el producto es $\sum_k\frac{a_k}{k!}\frac{b_{n-k}}{(n-k)!}$. Multiplicando y dividiendo por $n!$ queda $\frac1{n!}\sum_k\frac{n!}{k!\,(n-k)!}a_kb_{n-k}=\frac1{n!}\sum_k\binom nka_kb_{n-k}$. $\square$

∎

El $\binom nk$ tiene un significado: para armar un objeto sobre $n$ posiciones con una parte de tipo $\mathcal A$ y otra de tipo $\mathcal B$, primero se eligen las $k$ posiciones que van a la parte $\mathcal A$. Las exponenciales cuentan objetos **etiquetados** (*labelled*), donde importa qué etiqueta va dónde.

*Diagrama: **Ordinaria o exponencial.** A la izquierda, objetos sin etiquetas: tres monedas de 1 y dos de 2 son una sola forma de pagar 7, y se cuentan con $A(x)B(x)$. A la derecha, objetos con etiquetas: las posiciones 1 a 5 de una palabra se reparten entre dos tipos de letra, y hay $\binom52=10$ formas de elegir dónde van las de un tipo; se cuentan con $\hat A(x)\hat B(x)$. Abajo, las series de referencia de cada lado.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#05-diagrama-6))

**Ejemplo 5.16** (placas con un número par de vocales). ¿Cuántas de las $26^3=17.576$ combinaciones de tres letras de una placa de Ciudad Ejemplo tienen un número par de vocales? Una palabra es una sucesión de posiciones, cada una con una letra; las posiciones se reparten entre las que llevan vocal y las que llevan consonante. Si hay $j$ posiciones con vocal, hay $5^j$ formas de llenarlas, y solo valen los $j$ pares:

$$
\sum_{j\text{ par}}5^j\frac{x^j}{j!}=\frac{e^{5x}+e^{-5x}}{2}.
$$

Las consonantes son 21 y pueden aparecer cualquier número de veces: $\sum 21^j x^j/j!=e^{21x}$. Por la [Proposición 5.15](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-producto-exp), las palabras de largo $n$ con un número par de vocales tienen función generadora exponencial

$$
\frac{e^{5x}+e^{-5x}}{2}\,e^{21x}=\frac{e^{26x}+e^{16x}}{2},
$$

y como $e^{cx}=\sum c^nx^n/n!$, su número es $\dfrac{26^n+16^n}{2}$. Para $n=3$: $(17.576+4.096)/2=10.836$. Se comprueba a mano: $21^3=9.261$ sin vocales más $3\cdot5^2\cdot21=1.575$ con dos vocales.

El mismo razonamiento da los **desarreglos** del capítulo 3, las permutaciones sin puntos fijos. Toda permutación de $n$ elementos se parte de una sola manera en sus puntos fijos y un desarreglo del resto. Los puntos fijos se cuentan con $e^x$ (una forma para cada conjunto), así que si $\hat D(x)$ es la función de los desarreglos,

$$
e^x\,\hat D(x)=\frac{1}{1-x},\qquad \hat D(x)=\frac{e^{-x}}{1-x},\qquad D_n=n!\sum_{k=0}^{n}\frac{(-1)^k}{k!},
$$

la misma fórmula que en el capítulo 3 salió de la inclusión-exclusión, ahora con una división de series. De forma parecida, el número de maneras de partir un conjunto de $n$ elementos en bloques, el **número de Bell** $B_n$, tiene función generadora exponencial $e^{e^x-1}$. El capítulo 6 lo necesita: hay $B_8=4.140$ maneras de agrupar los 8 barrios de la ciudad.

Las funciones generadoras no son solo una técnica de pizarra. Son el lenguaje del análisis de algoritmos desde el primer volumen de *The Art of Computer Programming* de Donald Knuth (1968), que las usa para calcular cuántas comparaciones hace un algoritmo en promedio. En probabilidad, la **función generadora de probabilidad** (*probability generating function*) $\sum_k P(X=k)x^k$ es la misma idea, y en procesamiento de señales la transformada Z es una función generadora escrita en $1/z$. Los sistemas de álgebra computacional como SymPy, Mathematica o Maple tienen funciones para desarrollar series y adivinar recurrencias, y la teoría que hay detrás de las series como álgebra está en [Combinatoria algebraica](https://aaramirez.github.io/mate-combinatoria-algebraica/temario.html).

> **En la práctica.** **La enciclopedia de las sucesiones.** Cuando un conteo da $1, 2, 5, 14, 42$, lo primero que hace hoy cualquier investigador es buscar esos números en la **OEIS** (*On-Line Encyclopedia of Integer Sequences*), la base de datos que Neil Sloane empezó a juntar en fichas en 1964 y que hoy tiene más de 370.000 sucesiones. Cada entrada trae la función generadora cuando se conoce, la recurrencia, las fórmulas, el código para calcularla y los artículos donde aparece. Los Catalan son la A000108; las particiones, la A000041. La OEIS es libre y se consulta sin registro en oeis.org, y su búsqueda reconoce también las sucesiones con una función generadora racional, como hace `find_linear_recurrence` en la primera práctica.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Escribe en forma cerrada la función generadora ordinaria de $a_n=3^n+n$.

**Pista.** Usa [(5.2)](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#eq:fg-geom) y la fila de la tabla que multiplica por $n$.

**Solución.** $\sum3^nx^n=\frac{1}{1-3x}$ y $\sum nx^n=x\frac{d}{dx}\frac{1}{1-x}=\frac{x}{(1-x)^2}$. La suma es $\frac{1}{1-3x}+\frac{x}{(1-x)^2}$.

**Ejercicio 5.2** ★☆☆. ¿De cuántas formas se pagan 12 con monedas de 2 y de 5, sin importar el orden? Escribe la función generadora y verifica enumerando.

**Pista.** Es el coeficiente de $x^{12}$ en $\frac{1}{(1-x^2)(1-x^5)}$: busca $2a+5b=12$.

**Solución.** $2a+5b=12$ con $a,b\ge0$: $(6,0)$ y $(1,2)$. Son 2 formas.

**Ejercicio 5.3** ★★☆. Resuelve con funciones generadoras $a_n=5a_{n-1}-6a_{n-2}$, con $a_0=1$ y $a_1=4$.

**Pista.** $Q(x)=1-5x+6x^2=(1-2x)(1-3x)$ y $P(x)=a_0+(a_1-5a_0)x$.

**Solución.** $A(x)=\frac{1-x}{(1-2x)(1-3x)}=\frac{2}{1-3x}-\frac{1}{1-2x}$, así que $a_n=2\cdot3^n-2^n$. Comprobación: $a_0=1$, $a_1=4$, $a_2=14=5\cdot4-6\cdot1$.

**Ejercicio 5.4** ★★☆. Demuestra que el número de soluciones de $e_1+e_2+e_3=n$ con $e_1,e_2\ge0$ y $e_3\in\{0,1\}$ es $\binom{n+1}{1}+\binom{n}{1}=2n+1$ para $n\ge1$.

**Pista.** La función generadora es $\frac{1+x}{(1-x)^2}$. Usa el [Teorema 5.5](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-potencia-negativa) con $k=2$.

**Solución.** $\frac{1}{(1-x)^2}=\sum(n+1)x^n$, y multiplicar por $1+x$ suma ese coeficiente con el anterior: $(n+1)+n=2n+1$.

**Ejercicio 5.5** ★★☆. Demuestra que el número de particiones de $n$ en las que **ninguna parte aparece más de dos veces** es igual al número de particiones de $n$ sin partes divisibles por 3.

**Pista.** Imita la demostración del [Teorema 5.10](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-euler-particiones) con $1+x^k+x^{2k}=\frac{1-x^{3k}}{1-x^k}$.

**Solución.** La primera función generadora es $\prod_k(1+x^k+x^{2k})=\prod_k\frac{1-x^{3k}}{1-x^k}$. Los factores de arriba cancelan los de abajo con exponente múltiplo de 3 y queda $\prod_{3\nmid k}\frac{1}{1-x^k}$, que es la de las particiones sin partes múltiplos de 3.

**Ejercicio 5.6** ★★★. Un camino de Dyck de largo $2n$ se descompone según su **último** regreso a la diagonal antes del final. Escribe la recurrencia que sale y explica por qué da los mismos números que el [Lema 5.12](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-catalan-rec).

**Pista.** Si el último regreso antes del final ocurre en el paso $2k$, lo que sigue es un camino que no toca la diagonal salvo en sus extremos.

**Solución.** El camino es $v\,(\,u\,)$ con $v$ de $k$ pares y $u$ de $n-1-k$: $C_n=\sum_{k=0}^{n-1}C_kC_{n-1-k}$. Es la misma suma del [Lema 5.12](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html#fg-catalan-rec) con los factores en otro orden, así que la sucesión y su función generadora son las mismas.

**Ejercicio 5.7** ★★★. Usa la función generadora exponencial para contar las palabras de largo $n$ sobre $\{A,B,C\}$ en las que $A$ y $B$ aparecen un número par de veces cada una.

**Pista.** El factor de cada letra con apariciones pares es $\cosh x=\frac{e^x+e^{-x}}{2}$; el de $C$, $e^x$.

**Solución.** $\cosh^2x\cdot e^x=\frac{(e^{2x}+2+e^{-2x})e^x}{4}=\frac{e^{3x}+2e^x+e^{-x}}{4}$. El número es $\frac{3^n+2+(-1)^n}{4}$. Para $n=2$ da $3$: $AA$, $BB$, $CC$.

## Con la IA

### Prompt para la IA: Revisar una demostración

```
Te paso mi demostración de que $\prod_k(1+x^k)$ es la función generadora de las particiones en partes distintas. Revisa si justifiqué bien que el producto infinito tiene sentido como serie formal y señala cualquier paso que no esté demostrado, sin reescribirla entera.
```

### Prompt para la IA: Otro objeto de Catalan

```
Dame un objeto que se cuente con los números de Catalan y que no sea paréntesis, árboles binarios, triangulaciones ni caminos de Dyck. Explícame la descomposición que produce la recurrencia $C_{n+1}=\sum C_kC_{n-k}$ y pídeme que dibuje los 5 objetos de $n=3$ antes de mostrármelos.
```

## La idea clave

Una función generadora cuelga una sucesión de las potencias de $x$ y la convierte en un objeto algebraico. Sumar series suma sucesiones; multiplicarlas hace una convolución, y la convolución es exactamente lo que cuenta los objetos que se arman con piezas independientes: monedas, caras de dados, partes de una partición. Una recurrencia lineal se vuelve una fracción cuyo denominador es la recurrencia al revés, y las fracciones parciales dan la fórmula cerrada. Cuando la recurrencia no es lineal, como la de Catalan, la serie cumple una ecuación algebraica que se despeja. Y si las piezas llevan etiquetas, la versión exponencial reparte las posiciones con coeficientes binomiales. En todos los casos el método es el mismo: **convertir un problema de conteo en álgebra de series y leer la respuesta en los coeficientes**.

## Pruébate

### Pruébate

- **¿Qué sucesión tiene función generadora $\frac{1}{1-2x}$?**
  Respuesta: Las potencias de 2: $1,2,4,8,\dots$, por la serie geométrica con $c=2$.
- **¿Por qué $1-x$ tiene inversa en las series formales y $x$ no?**
  Respuesta: Porque una serie es invertible si y solo si su término constante no es 0. El de $1-x$ es 1; el de $x$ es 0, y $1/x$ no es una serie de potencias.
- **¿Qué cuenta el coeficiente de $x^{10}$ en $\frac{1}{(1-x)(1-x^2)(1-x^5)}$?**
  Respuesta: Las formas de pagar 10 con monedas de 1, 2 y 5 sin importar el orden: son 10.
- **Si $a_n=4a_{n-1}-4a_{n-2}$, ¿qué denominador tiene su función generadora?**
  Respuesta: $1-4x+4x^2=(1-2x)^2$. La raíz doble anuncia términos de la forma $(\alpha+\beta n)2^n$.
- **¿Cuántas cadenas balanceadas hay con 4 pares de paréntesis?**
  Respuesta: $C_4=\frac15\binom84=14$.
- **¿Cuándo conviene una función generadora exponencial en lugar de una ordinaria?**
  Respuesta: Cuando los objetos tienen etiquetas o posiciones distinguibles (palabras, permutaciones, conjuntos de barrios), porque el producto exponencial elige con $\binom nk$ qué etiquetas van a cada parte.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la fórmula asintótica de Hardy y Ramanujan para $p(n)$ y qué tan cerca queda de $p(100)$?
   Pista: busca «Hardy Ramanujan partition asymptotic formula 1918».
2. ¿Qué dice el teorema del número pentagonal de Euler y cómo permite calcular $p(n)$ con una recurrencia?
   Pista: busca «pentagonal number theorem partition recurrence».
3. ¿Cómo multiplica la transformada rápida de Fourier dos polinomios en tiempo $O(N\log N)$?
   Pista: busca «FFT polynomial multiplication convolution».
4. ¿Qué es el principio de reflexión de André y cómo demuestra la fórmula de Catalan sin funciones generadoras?
   Pista: busca «reflection principle Catalan numbers André».
5. ¿Qué es la función generadora de momentos de una variable aleatoria y qué relación tiene con la exponencial de este capítulo?
   Pista: busca «moment generating function vs probability generating function».

## Para saber más

### Para saber más

- [Generating function](https://en.wikipedia.org/wiki/Generating_function) · los tipos de funciones generadoras, con ejemplos y la referencia al libro generatingfunctionology de Herbert Wilf (el de la imagen del tendedero), en inglés
- [Analytic Combinatorics](https://algo.inria.fr/flajolet/Publications/book.pdf) · el libro de Philippe Flajolet y Robert Sedgewick (2009), gratuito en PDF, en inglés
- [OEIS, A000108](https://oeis.org/A000108) · la ficha de los números de Catalan en la enciclopedia de sucesiones, en inglés
- [SymPy: series](https://docs.sympy.org/latest/modules/series/series.html) · la documentación del desarrollo en series de SymPy, en inglés
