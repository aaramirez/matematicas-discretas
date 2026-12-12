---
titulo: "Divisibilidad, primos y el algoritmo de Euclides"
curso: "Matemáticas discretas"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Divisibilidad, primos y el algoritmo de Euclides

*Las 17.576.000 placas de Ciudad Ejemplo se escriben como 2⁶ · 5³ · 13³, y esa escritura es única. Este capítulo demuestra por qué, cuenta los primos con la criba de Eratóstenes y calcula el máximo común divisor sin factorizar nada, con un algoritmo de hace 2.300 años que da muy pocos pasos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html.

El material de Computación está en proceso de curado: puede tener errores.

## Divisibilidad y el algoritmo de la división

La oficina de tránsito de Ciudad Ejemplo reparte las placas en lotes. Hay 26³ · 10³ = 17.576.000 placas posibles (el capítulo 2 las contó con la regla del producto). Si las reparte en lotes de 1.000, no sobra ninguna: 17.576.000 = 17.576 · 1.000. Si las reparte en lotes de 7.000, sobran 6.000. Esa diferencia, sobrar o no sobrar, es el tema de este capítulo y del siguiente: la **teoría de números** (*number theory*), la parte de la matemática que estudia los enteros y sus divisiones.

> **Imagínalo así.** Piensa en guardar huevos en cartones de 12. Con 60 huevos, llenas 5 cartones y no sobra nada: 12 divide a 60. Con 64, llenas 5 y sobran 4. El número de cartones llenos es el cociente y los huevos sueltos son el resto. Nunca sobran 12 o más, porque con 12 sueltos llenarías otro cartón.

**Definición 12.1** (divisibilidad). Sean $a, b \in \mathbb{Z}$. Decimos que $a$ **divide** a $b$ (*a divides b*), y escribimos $a \mid b$, si existe un entero $k$ con $b = ka$. Entonces $a$ es un **divisor** (*divisor*) de $b$ y $b$ es un **múltiplo** (*multiple*) de $a$.

Así, $7 \mid 21$ porque $21 = 3 \cdot 7$, y $7 \nmid 22$. Todo entero divide a $0$, porque $0 = 0 \cdot a$; en cambio, $0$ solo divide a $0$. Las propiedades que siguen se usan en todo el capítulo, casi siempre sin nombrarlas.

**Proposición 12.2** (propiedades de la divisibilidad). Para enteros $a, b, c, x, y$:

1. Si $a \mid b$ y $b \mid c$, entonces $a \mid c$.
2. Si $a \mid b$ y $a \mid c$, entonces $a \mid bx + cy$.
3. Si $a \mid b$ y $b \neq 0$, entonces $|a| \le |b|$.

**Demostración · [Proposición 12.2](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#prop-divide).** (1) Si $b = ka$ y $c = lb$, entonces $c = (lk)a$. (2) Si $b = ka$ y $c = la$, entonces $bx + cy = (kx + ly)a$. (3) Si $b = ka$ con $b \ne 0$, entonces $k \ne 0$, así que $|k| \ge 1$ y $|b| = |k|\,|a| \ge |a|$.

∎

La propiedad 2 dice que los múltiplos de $a$ son cerrados bajo sumas y restas con coeficientes enteros. Es la pieza que hace funcionar el algoritmo de Euclides.

**Teorema 12.3** (algoritmo de la división). Sean $a, b \in \mathbb{Z}$ con $b > 0$. Existen enteros únicos $q$ y $r$ con

$$
a = qb + r, \qquad 0 \le r < b.\tag{12.1}
$$

$q$ se llama **cociente** (*quotient*) y $r$, **resto** (*remainder*).

La idea de la demostración: el resto es el menor de los números $a - qb$ que no son negativos, y el principio del buen orden del capítulo 1 garantiza que ese menor existe.

**Demostración · [Teorema 12.3](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#teo-division).** *Existencia.* Sea $S = \{a - kb : k \in \mathbb{Z},\ a - kb \ge 0\}$. $S$ no es vacío: con $k = -|a|$ queda $a + |a|b \ge a + |a| \ge 0$, porque $b \ge 1$. Por el principio del buen orden, $S$ tiene un mínimo $r = a - qb$. Por construcción $r \ge 0$. Si fuera $r \ge b$, el número $r - b = a - (q+1)b$ también estaría en $S$ y sería menor que $r$, lo que contradice que $r$ es el mínimo. Luego $0 \le r < b$.

*Unicidad.* Si $a = qb + r = q'b + r'$ con $0 \le r, r' < b$, restando queda $(q - q')b = r' - r$. Entonces $b$ divide a $r' - r$, y $|r' - r| < b$. Por la propiedad 3 de [Proposición 12.2](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#prop-divide), el único múltiplo de $b$ con valor absoluto menor que $b$ es $0$: $r = r'$, y entonces $q = q'$.

∎

*Diagrama: **El algoritmo de la división en la recta.** Los múltiplos de $b = 5$ parten la recta entera en tramos de largo 5. Para $a = 23$, el múltiplo más grande que no se pasa es $4 \cdot 5 = 20$ y el resto es 3; para $a = -17$, es $-4 \cdot 5 = -20$ y el resto es 3, no $-2$. El resto siempre es la distancia desde el múltiplo de la izquierda, entre 0 y $b - 1$.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#12-diagrama-1))

El caso negativo de la figura tiene consecuencias prácticas. En Python, `-17 // 5` da `-4` y `-17 % 5` da `3`, exactamente como en [(12.1)](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#eq:division): Python redondea el cociente hacia abajo (*floor division*). En C, C++, Java y JavaScript, el cociente se trunca hacia cero, `-17 / 5` da `-3` y `-17 % 5` da `-2`. Un programa que calcula el día de la semana de una fecha anterior a 1970 con `%` en JavaScript puede obtener un resto negativo y fallar. La definición matemática es la de Python, y conviene recordarlo al traducir fórmulas a código.

## Números primos: infinitud (Euclides) y la criba de Eratóstenes

**Definición 12.4** (número primo). Un entero $p > 1$ es **primo** (*prime*) si sus únicos divisores positivos son $1$ y $p$. Un entero $n > 1$ que no es primo es **compuesto** (*composite*): se escribe $n = ab$ con $1 < a, b < n$.

Los primeros primos son 2, 3, 5, 7, 11, 13, 17, 19, 23 y 29. El 1 no es primo por convención: si lo fuera, la factorización de la sección siguiente dejaría de ser única ($6 = 2 \cdot 3 = 1 \cdot 2 \cdot 3$).

**Lema 12.5**. Todo entero $n > 1$ tiene un divisor primo.

**Demostración · [Lema 12.5](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#lema-factor-primo).** Entre los divisores de $n$ mayores que 1 (hay al menos uno, $n$ mismo) tomamos el menor, $p$, que existe por el buen orden. Si $p$ fuera compuesto, $p = ab$ con $1 < a < p$, y $a$ sería un divisor de $n$ (por la propiedad 1 de [Proposición 12.2](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#prop-divide)) mayor que 1 y menor que $p$. Contradicción: $p$ es primo.

∎

¿Cuántos primos hay? Euclides respondió hacia el año 300 a. C., en la proposición 20 del libro IX de los *Elementos*, con un argumento que sigue siendo un modelo de demostración por contradicción.

**Teorema 12.6** (Euclides). Hay infinitos números primos.

**Demostración · [Teorema 12.6](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#teo-euclides-infinitos).** Supongamos que hay finitos, $p_1, p_2, \dots, p_k$, y sea $N = p_1 p_2 \cdots p_k + 1$. Por el [Lema 12.5](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#lema-factor-primo), $N > 1$ tiene un divisor primo $p$, que debe ser uno de los $p_i$. Entonces $p$ divide a $N$ y a $p_1 \cdots p_k$, y por la propiedad 2 de [Proposición 12.2](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#prop-divide) divide a su diferencia, $N - p_1 \cdots p_k = 1$. Pero ningún primo divide a 1. Luego la lista no estaba completa.

∎

*Diagrama: **La demostración de Euclides como una máquina.** Se entra con cualquier lista finita de primos, se multiplica, se suma 1 y se busca un factor primo de ese número. Ese primo no puede estar en la lista, porque dejaría resto 1 al dividir. El ejemplo con 2, 3, 5, 7, 11 y 13 da 30.031 = 59 · 509: dos primos que la lista no tenía. Ojo: $N$ no tiene por qué ser primo; lo nuevo es su factor.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#12-diagrama-2))

El ejemplo de la figura corrige un error frecuente: la demostración **no** dice que $p_1 \cdots p_k + 1$ sea primo. Con los seis primeros primos sale 30.031, que es compuesto. Dice que tiene un factor primo fuera de la lista.

### La criba de Eratóstenes

Para listar los primos hasta $n$ no hace falta probar divisores uno por uno. Eratóstenes de Cirene, en el siglo III a. C., propuso tachar: se escriben los números de 2 a $n$; el primero sin tachar, 2, es primo, y se tachan sus múltiplos; el siguiente sin tachar, 3, es primo, y se tachan los suyos; y así. Lo que queda sin tachar son los primos.

Dos detalles hacen rápida la **criba de Eratóstenes** (*sieve of Eratosthenes*). Primero, los múltiplos de $p$ se tachan desde $p^2$, porque los menores, $2p, 3p, \dots, (p-1)p$, ya se tacharon con un primo más chico. Segundo, basta cribar con los primos $p \le \sqrt{n}$: un compuesto $m = ab \le n$ con $a \le b$ cumple $a^2 \le ab \le n$, así que tiene un factor primo menor o igual que $\sqrt{n}$ y ya quedó tachado. El trabajo total es proporcional a $n \log \log n$, casi lineal.

> **Laboratorio interactivo: La criba de Eratóstenes animada: tacha múltiplos y mira quedar los primos**
>
> Pulsa «Siguiente primo» y mira cómo se tachan los múltiplos desde $p^2$, con un color por primo. Fíjate en el aviso cuando $p^2$ supera a $n$: desde ahí ya no se tacha nada nuevo. Después mueve $n$ y compara $\pi(n)$, el número de primos hasta $n$, con la aproximación $n / \ln n$.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#12-lab-1

Contar los primos lleva a uno de los resultados centrales de la matemática. Si $\pi(n)$ es el número de primos menores o iguales que $n$, entonces $\pi(100) = 25$, $\pi(1.000) = 168$ y $\pi(10^6) = 78.498$. El **teorema de los números primos** (*prime number theorem*), demostrado en 1896 por Jacques Hadamard y Charles de la Vallée Poussin, dice que $\pi(n) \sim n / \ln n$: cerca de $n$, más o menos uno de cada $\ln n$ números es primo. Su demostración usa análisis complejo y está en [Teoría de números analítica](https://aaramirez.github.io/mate-teoria-de-numeros-analitica/temario.html).

### Práctica (en la terminal): Primos y factorizaciones con Python y SymPy

Vas a programar la criba, contar primos y factorizar con SymPy, la biblioteca de matemática simbólica de Python. Crea una carpeta para las prácticas del curso con su entorno virtual (si ya la tienes de otro capítulo, solo entra y actívala):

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

1. Guarda este programa como `primos.py`:

```
"""La criba de Eratostenes y la factorizacion de las placas de Ciudad Ejemplo."""
import math
import time
from sympy import factorint, primepi, nextprime

def criba(n):
    """Lista de primos <= n: tacha los multiplos de cada primo desde p*p."""
    es_primo = bytearray([1]) * (n + 1)
    es_primo[0:2] = b"\x00\x00"
    for p in range(2, math.isqrt(n) + 1):
        if es_primo[p]:
            es_primo[p * p :: p] = bytes(len(range(p * p, n + 1, p)))
    return [i for i in range(n + 1) if es_primo[i]]

for n in (100, 1_000, 1_000_000):
    t = time.perf_counter()
    cuantos = len(criba(n))
    ms = (time.perf_counter() - t) * 1000
    print(f"pi({n:>9,}) = {cuantos:>6,}  (SymPy: {primepi(n)})  n/ln n = {n / math.log(n):>9,.0f}  [{ms:.0f} ms]")

print("Placas:", factorint(26**3 * 10**3))
print("2*3*5*7*11*13 + 1 =", 2*3*5*7*11*13 + 1, "=", factorint(2*3*5*7*11*13 + 1))
print("Primer primo despues de 10^12:", nextprime(10**12))
```

2. Córrelo:

```
# Windows
python primos.py

# macOS y Linux
python3 primos.py
```

**Qué observar:** la criba y SymPy coinciden: 25, 168 y 78.498 primos. La aproximación $n/\ln n$ se queda corta (72.382 para un millón), pero el cociente entre las dos se acerca a 1 a medida que $n$ crece, como dice el teorema de los números primos. La criba de un millón tarda una fracción de segundo. Las placas se factorizan como `{2: 6, 5: 3, 13: 3}` y 30.031 como `{59: 1, 509: 1}`, el ejemplo de la figura de Euclides. Los milisegundos dependen de tu computadora.

## El teorema fundamental de la aritmética, demostrado

Cada número de placas tiene una «receta» de primos: 17.576.000 = 2⁶ · 5³ · 13³. El teorema fundamental dice que esa receta existe siempre y es una sola, salvo el orden. Que exista es fácil; que sea única es lo profundo. En otros sistemas de números falla: entre los números de la forma $a + b\sqrt{-5}$, el 6 se escribe como $2 \cdot 3$ y como $(1 + \sqrt{-5})(1 - \sqrt{-5})$, y ninguno de esos cuatro factores se puede partir más.

**Teorema 12.7** (teorema fundamental de la aritmética). Todo entero $n > 1$ se escribe como un producto de primos

$$
n = p_1 p_2 \cdots p_r, \qquad p_1 \le p_2 \le \dots \le p_r,
$$

y esa escritura es única: si también $n = q_1 \cdots q_s$ con primos $q_1 \le \dots \le q_s$, entonces $r = s$ y $p_i = q_i$ para todo $i$.

Para la existencia basta la inducción fuerte del capítulo 1. Para la unicidad usamos un argumento de mínimo contraejemplo que no necesita nada de las secciones siguientes; en la sección de Bézout veremos la otra ruta clásica, con el lema de Euclides.

**Demostración · [Teorema 12.7](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#teo-tfa).** *Existencia*, por inducción fuerte sobre $n$. Si $n$ es primo, es un producto de un solo primo. Si no, $n = ab$ con $1 < a, b < n$; por hipótesis inductiva $a$ y $b$ son productos de primos, y juntando los dos productos (y ordenando) se obtiene uno para $n$.

*Unicidad.* Supongamos que hay enteros con dos factorizaciones distintas y sea $n$ el menor, por el buen orden: $n = p_1 \cdots p_r = q_1 \cdots q_s$, distintas como listas ordenadas.

Ningún primo aparece en las dos listas: si $p_i = q_j$, cancelándolo quedaría un número menor que $n$, mayor que 1 (porque las listas restantes son distintas, no pueden ser ambas vacías) y con dos factorizaciones distintas. En particular $n$ no es primo (un primo tiene la factorización $n = n$ y ninguna otra, por la definición), así que $r, s \ge 2$. Podemos suponer $p_1 < q_1$.

Sea $m = n - p_1 q_2 \cdots q_s = (q_1 - p_1)\, q_2 \cdots q_s$. Como $q_1 > p_1$, se tiene $0 < m < n$. Además $p_1 \mid n$ y $p_1 \mid p_1 q_2 \cdots q_s$, así que $p_1 \mid m$: escribiendo $m = p_1 k$ y factorizando $k$, obtenemos una factorización de $m$ que contiene a $p_1$. Por otra parte, factorizando $q_1 - p_1$ (si es mayor que 1) y agregando $q_2, \dots, q_s$ obtenemos otra factorización de $m$. Como $m < n$, la factorización de $m$ es única, así que $p_1$ aparece también en la segunda. No es ningún $q_j$, porque ningún primo está en las dos listas; luego $p_1$ divide a $q_1 - p_1$, y entonces $p_1 \mid q_1$. Como $q_1$ es primo y $1 < p_1 < q_1$, eso es imposible. Ningún entero tiene dos factorizaciones.

∎

*Diagrama: **El árbol de factores de las placas.** Cada nodo se parte en dos factores hasta que todas las hojas son primas. Por la izquierda, 17.576.000 se parte como 26³ · 10³; por la derecha, como 17.576 · 1.000. Los dos árboles terminan en las mismas hojas: seis 2, tres 5 y tres 13. El teorema fundamental garantiza que cualquier otra manera de partir llega a lo mismo.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#12-diagrama-3))

La factorización ordena muchos cálculos. Si $n = \prod p_i^{a_i}$, los divisores de $n$ son exactamente los $\prod p_i^{b_i}$ con $0 \le b_i \le a_i$, así que $n$ tiene $\prod (a_i + 1)$ divisores: 17.576.000 tiene $7 \cdot 4 \cdot 4 = 112$. El máximo común divisor de dos números es el producto de los primos comunes con el menor exponente.

Ese método sirve para números chicos y es inútil para números grandes. Factorizar es difícil: con los mejores algoritmos conocidos, como la **criba general del cuerpo de números** (*general number field sieve*), el récord público es RSA-250, un número de 250 cifras factorizado en 2020 con unos 2.700 años-núcleo de cómputo. Multiplicar dos primos de 300 cifras toma microsegundos; deshacer el producto, por lo que se sabe, es inalcanzable. Esa asimetría es la base de RSA, que se adelanta en el capítulo 13 y se estudia en [Criptografía](https://aaramirez.github.io/criptografia/temario.html). Por eso lo que sigue importa tanto: el máximo común divisor se puede calcular **sin factorizar**.

## El máximo común divisor y el algoritmo de Euclides

**Definición 12.8** (máximo común divisor). Sean $a, b$ enteros no ambos nulos. Su **máximo común divisor** (*greatest common divisor*, gcd), $\gcd(a, b)$, es el mayor entero positivo que divide a los dos. Si $\gcd(a, b) = 1$, $a$ y $b$ son **coprimos** (*coprime*) o primos entre sí.

Un problema de la plaza del Centro lo vuelve concreto. La plaza es un rectángulo de 1.071 por 462 decímetros y se quiere cubrir con baldosas cuadradas iguales, lo más grandes posible y sin cortar ninguna. El lado de la baldosa tiene que dividir a 1.071 y a 462: es $\gcd(1.071, 462)$. Euclides propuso, en las proposiciones 1 y 2 del libro VII de los *Elementos*, cortar cuadrados: del rectángulo de 1.071 × 462 se sacan dos cuadrados de 462 y queda uno de 462 × 147; de ese se sacan tres de 147 y queda uno de 147 × 21; y 21 cabe exactamente siete veces en 147. La baldosa mide 21.

*Diagrama: **Euclides como cortar cuadrados.** El rectángulo de 1.071 × 462 se cubre con 2 cuadrados de 462 (azul), luego 3 de 147 (morado) y luego 7 de 21 (verde), dibujados a escala. Cada cociente es el número de cuadrados de un color y cada resto es el lado corto del rectángulo que sobra. El último cuadrado que cubre sin sobrante, el de 21, es el máximo común divisor: cabe exactamente en todos los anteriores.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#12-diagrama-4))

El corte de cuadrados es una cadena de divisiones con resto. El lema que la justifica es corto.

**Lema 12.9**. Si $a = qb + r$, entonces $\gcd(a, b) = \gcd(b, r)$.

**Demostración · [Lema 12.9](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#lema-euclides-paso).** Basta ver que $a, b$ y $b, r$ tienen los mismos divisores comunes. Si $d \mid a$ y $d \mid b$, entonces $d \mid a - qb = r$. Si $d \mid b$ y $d \mid r$, entonces $d \mid qb + r = a$. Los dos conjuntos de divisores comunes son iguales, así que su máximo también.

∎

**Teorema 12.10** (algoritmo de Euclides). Sean $a \ge b > 0$. Se definen $r_0 = a$, $r_1 = b$ y, mientras $r_{i} \ne 0$, $r_{i-1} = q_i r_i + r_{i+1}$ con $0 \le r_{i+1} < r_i$. La sucesión de restos llega a $0$ en un paso $n$, y $\gcd(a, b) = r_n$, el último resto no nulo.

**Demostración · [Teorema 12.10](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#teo-euclides-alg).** Los restos son enteros con $r_1 > r_2 > \dots \ge 0$; una sucesión estrictamente decreciente de naturales es finita, así que algún $r_{n+1} = 0$. Por el [Lema 12.9](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#lema-euclides-paso), $\gcd(r_{i-1}, r_i) = \gcd(r_i, r_{i+1})$ en cada paso, de modo que $\gcd(a, b) = \gcd(r_{n}, r_{n+1}) = \gcd(r_n, 0) = r_n$.

∎

Con la plaza: $1.071 = 2 \cdot 462 + 147$, $462 = 3 \cdot 147 + 21$, $147 = 7 \cdot 21 + 0$. Tres divisiones, ninguna factorización. En código cabe en tres líneas:

```
def mcd(a, b):
    while b:
        a, b = b, a % b
    return a
```

Es lo que hace `math.gcd` de Python, con mejoras para números enormes. El **mínimo común múltiplo** (*least common multiple*, lcm) sale del máximo común divisor sin más trabajo: $\operatorname{lcm}(a, b) = ab / \gcd(a, b)$ para $a, b > 0$, porque en la factorización uno toma el menor exponente de cada primo y el otro el mayor. Python lo trae como `math.lcm`.

## Euclides extendido y la identidad de Bézout

Euclides da más que el máximo común divisor. Si se recorre la cadena de divisiones hacia atrás, el 21 de la plaza se escribe con 1.071 y 462:

$$
21 = 462 - 3 \cdot 147 = 462 - 3\,(1.071 - 2 \cdot 462) = 7 \cdot 462 - 3 \cdot 1.071.
$$

Que esto se pueda hacer siempre es la identidad de Bézout. Para enteros la conocía ya Claude-Gaspard Bachet de Méziriac en 1624; Étienne Bézout la extendió a polinomios en el siglo XVIII y le dejó su nombre.

**Teorema 12.11** (identidad de Bézout). Sean $a, b$ enteros no ambos nulos. Existen enteros $x, y$ con $ax + by = \gcd(a, b)$. Más aún, $\gcd(a, b)$ es el menor entero positivo de la forma $ax + by$.

La idea: el conjunto de combinaciones $ax + by$ es cerrado bajo restas, así que su menor elemento positivo divide a todos los demás, en particular a $a$ y a $b$.

**Demostración · [Teorema 12.11](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#teo-bezout).** Sea $S = \{ax + by : x, y \in \mathbb{Z},\ ax + by > 0\}$. No es vacío (contiene a $a^2 + b^2 > 0$), así que tiene un mínimo $d = ax_0 + by_0$. Dividimos $a$ por $d$: $a = qd + r$ con $0 \le r < d$. Entonces $r = a - qd = a(1 - qx_0) + b(-qy_0)$ es una combinación de $a$ y $b$; si fuera positiva estaría en $S$ y sería menor que $d$. Luego $r = 0$ y $d \mid a$. Igual, $d \mid b$. Así $d$ es un divisor común y $d \le \gcd(a, b)$. Por otro lado, $\gcd(a, b)$ divide a $a$ y a $b$, así que divide a $ax_0 + by_0 = d$, y entonces $\gcd(a, b) \le d$. Luego $d = \gcd(a, b)$.

∎

La demostración no dice cómo encontrar $x$ e $y$. El **algoritmo de Euclides extendido** (*extended Euclidean algorithm*) los calcula mientras divide: lleva, junto a cada resto $r_i$, dos coeficientes $s_i, t_i$ con $r_i = a s_i + b t_i$. Empieza con $(s_0, t_0) = (1, 0)$ y $(s_1, t_1) = (0, 1)$, y repite con los coeficientes la misma cuenta que con los restos:

$$
r_{i+1} = r_{i-1} - q_i r_i, \quad s_{i+1} = s_{i-1} - q_i s_i, \quad t_{i+1} = t_{i-1} - q_i t_i.
$$

Si $r_i = a s_i + b t_i$ vale para dos filas seguidas, vale para la siguiente, porque las tres columnas se combinan igual: es una inducción de dos pasos. Cuando el resto llega a cero, la fila anterior trae $\gcd(a, b) = a s_n + b t_n$.

| $i$ | $r_i$ | $q_i$ | $s_i$ | $t_i$ | comprobación |
|---|---|---|---|---|---|
| 0 | 1.071 |  | 1 | 0 | 1.071 · 1 + 462 · 0 |
| 1 | 462 | 2 | 0 | 1 | 1.071 · 0 + 462 · 1 |
| 2 | 147 | 3 | 1 | −2 | 1.071 − 924 |
| 3 | 21 | 7 | −3 | 7 | −3.213 + 3.234 |
| 4 | 0 |  |  |  |  |

*Diagrama: **El algoritmo de Euclides extendido.** Se arranca con dos filas, $(a, 1, 0)$ y $(b, 0, 1)$. En cada vuelta se calcula el cociente de los dos restos de arriba y se resta esa cantidad de veces la fila de abajo a la de arriba, en las tres columnas a la vez. Cuando el resto nuevo es 0, la fila anterior trae el máximo común divisor y los coeficientes de Bézout. A la izquierda, el invariante que lo hace correcto: cada fila cumple $r = as + bt$.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#12-diagrama-5))

> **Laboratorio interactivo: Euclides extendido paso a paso: escribe dos números y mira la tabla de cocientes y los coeficientes de Bézout**
>
> Empieza con 1.071 y 462 y pulsa «Siguiente fila»: cada fila nueva es la de dos más arriba menos $q$ veces la de arriba. Mira cómo se cortan los cuadrados en el rectángulo, un color por división. Después prueba con dos números de Fibonacci seguidos, como 89 y 55, y compara el número de pasos con la cota de Lamé de la última sección.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#12-lab-2

Bézout tiene dos consecuencias que se usan todo el tiempo. La primera es el lema que da la otra demostración de la unicidad de la factorización.

**Corolario 12.12** (lema de Euclides). Si $p$ es primo y $p \mid ab$, entonces $p \mid a$ o $p \mid b$. Más en general, si $n \mid ab$ y $\gcd(n, a) = 1$, entonces $n \mid b$.

**Demostración · [Corolario 12.12](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#cor-lema-euclides).** Si $\gcd(n, a) = 1$, por Bézout hay $x, y$ con $nx + ay = 1$. Multiplicando por $b$: $b = nbx + aby$. $n$ divide a $nbx$ y, por hipótesis, a $ab$; luego divide a $b$. Para $p$ primo: si $p \nmid a$, entonces $\gcd(p, a) = 1$, porque los únicos divisores positivos de $p$ son 1 y $p$, y por lo anterior $p \mid b$.

∎

Con el lema de Euclides, la unicidad de la factorización sale en dos líneas: si $p_1 \cdots p_r = q_1 \cdots q_s$, el primo $p_1$ divide al producto de los $q_j$, así que divide (y por ser primos, es igual) a alguno; se cancela y se sigue por inducción.

La segunda consecuencia resuelve las **ecuaciones diofánticas lineales** (*linear Diophantine equations*), $ax + by = c$ con incógnitas enteras.

**Teorema 12.13** (ecuación diofántica lineal). Sean $a, b$ no ambos nulos y $d = \gcd(a, b)$. La ecuación $ax + by = c$ tiene soluciones enteras si y solo si $d \mid c$. En ese caso, si $(x_0, y_0)$ es una solución, todas son

$$
x = x_0 + \frac{b}{d}\,k, \qquad y = y_0 - \frac{a}{d}\,k, \qquad k \in \mathbb{Z}.
$$

**Demostración · [Teorema 12.13](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#teo-diofantica).** Si hay solución, $d$ divide a $a$ y a $b$, así que divide a $ax + by = c$. Si $d \mid c$, con $c = dm$ y Bézout $ax' + by' = d$, el par $(mx', my')$ es solución. Las fórmulas dan soluciones: $a(x_0 + \tfrac{b}{d}k) + b(y_0 - \tfrac{a}{d}k) = ax_0 + by_0 = c$. Recíprocamente, si $(x, y)$ es otra solución, $a(x - x_0) = b(y_0 - y)$; dividiendo por $d$, $\tfrac{a}{d}(x - x_0) = \tfrac{b}{d}(y_0 - y)$. Como $\gcd(\tfrac{a}{d}, \tfrac{b}{d}) = 1$, el lema de Euclides da $\tfrac{b}{d} \mid x - x_0$; escribiendo $x - x_0 = \tfrac{b}{d}k$ y despejando, $y = y_0 - \tfrac{a}{d}k$.

∎

Por ejemplo, ¿se puede recargar exactamente 100 en una tarjeta del metro con recargas de 14 y de 9? $\gcd(14, 9) = 1$, que divide a 100. Euclides extendido da $14 \cdot 2 + 9 \cdot (-3) = 1$, así que $14 \cdot 200 + 9 \cdot (-300) = 100$, y todas las soluciones son $x = 200 + 9k$, $y = -300 - 14k$. Con $k = -22$ sale $x = 2$, $y = 8$: dos recargas de 14 y ocho de 9. En cambio, con recargas de 14 y de 21 es imposible, porque $\gcd(14, 21) = 7$ no divide a 100.

> **Un caso real.** En 2012, dos equipos de investigación descargaron millones de claves públicas RSA de servidores de Internet y les calcularon el máximo común divisor dos a dos. Una clave RSA contiene un número $n = pq$, producto de dos primos secretos; si dos claves comparten un primo por error, $\gcd(n_1, n_2)$ lo revela al instante y las dos quedan rotas. El equipo de Nadia Heninger, Zakir Durumeric, Eric Wustrow y J. Alex Halderman encontró así las claves privadas del 0,50 % de los servidores TLS que examinaron. La causa era la poca aleatoriedad de equipos embebidos (*routers*, cortafuegos) que generaban sus primos justo después de encender, con el mismo estado inicial. Para no hacer billones de comparaciones usaron un **gcd por lotes** (*batch gcd*), que organiza los productos en un árbol. La lección: el algoritmo de Euclides es tan rápido que cualquier descuido al elegir primos se paga.

### Práctica (en la terminal): Euclides extendido, a mano y con la biblioteca

Vas a programar Euclides extendido, comprobar Bézout y resolver la ecuación de las recargas. Usa la carpeta `discretas` con el entorno activado.

1. Guarda este programa como `euclides.py`:

```
"""Euclides extendido: gcd(a, b) = a*s + b*t, y la ecuacion 14x + 9y = 100."""
import math

def euclides_ext(a, b):
    """Devuelve (g, s, t) con g = gcd(a, b) = a*s + b*t, e imprime la tabla."""
    r0, r1, s0, s1, t0, t1 = a, b, 1, 0, 0, 1
    print(f"{'r':>8} {'q':>4} {'s':>6} {'t':>6}")
    while r1 != 0:
        q = r0 // r1
        print(f"{r0:>8} {q:>4} {s0:>6} {t0:>6}")
        r0, r1 = r1, r0 - q * r1
        s0, s1 = s1, s0 - q * s1
        t0, t1 = t1, t0 - q * t1
    print(f"{r0:>8} {'':>4} {s0:>6} {t0:>6}")
    return r0, s0, t0

g, s, t = euclides_ext(1071, 462)
print(f"gcd = {g} = 1071*({s}) + 462*({t}) = {1071*s + 462*t};  math.gcd: {math.gcd(1071, 462)}")
print("lcm(1071, 462) =", math.lcm(1071, 462))

g, s, t = euclides_ext(14, 9)
x0, y0 = s * 100 // g, t * 100 // g
soluciones = [(x0 + 9 * k, y0 - 14 * k) for k in range(-40, 40)]
print("Recargas no negativas de 14 y 9 que suman 100:", [p for p in soluciones if p[0] >= 0 and p[1] >= 0])
```

2. Córrelo:

```
# Windows
python euclides.py

# macOS y Linux
python3 euclides.py
```

**Qué observar:** la primera tabla es la del texto (1.071, 462, 147, 21) y termina con $s = -3$, $t = 7$; la comprobación da 21, igual que `math.gcd`. El mínimo común múltiplo es 1.071 · 462 / 21 = 23.562. Para las recargas, de las infinitas soluciones enteras solo una tiene las dos cantidades no negativas, `(2, 8)`. Cambia 100 por 30 y verás que no hay ninguna: con 14 y 9 el 30 no se alcanza, aunque el 32 sí (14 + 9 + 9).

## Cuántos pasos da Euclides: el teorema de Lamé y Fibonacci

¿Cuántas divisiones hace Euclides? Con 1.071 y 462, tres. El peor caso aparece cuando todos los cocientes son 1, porque entonces los restos bajan lo más despacio posible, y eso ocurre con dos números de Fibonacci seguidos. Con 89 y 55: $89 = 1 \cdot 55 + 34$, $55 = 1 \cdot 34 + 21$, y así, bajando por toda la sucesión 34, 21, 13, 8, 5, 3, 2, 1 hasta $2 = 2 \cdot 1 + 0$: nueve divisiones. Gabriel Lamé demostró en 1844 que nunca es peor que eso; se considera la primera aplicación práctica de los números de Fibonacci y uno de los primeros análisis de un algoritmo.

Usamos la sucesión de Fibonacci del capítulo 4, $F_1 = F_2 = 1$ y $F_{k+2} = F_{k+1} + F_k$, y contamos como paso cada división del algoritmo (la última, la de resto 0, incluida).

**Teorema 12.14** (Lamé, 1844). Si $a > b \ge 1$ y el algoritmo de Euclides aplicado a $(a, b)$ hace exactamente $n$ divisiones, entonces $b \ge F_{n+1}$ y $a \ge F_{n+2}$.

**Demostración · [Teorema 12.14](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#teo-lame).** Por inducción sobre $n$. Si $n = 1$: $b \ge 1 = F_2$ y $a > b$ da $a \ge 2 = F_3$.

Sea $n \ge 2$ y supongamos el resultado para $n - 1$. La primera división es $a = qb + r$, y como el algoritmo sigue, $r \ge 1$. Lo que queda es Euclides sobre $(b, r)$, con $b > r \ge 1$, que hace $n - 1$ divisiones. Por hipótesis inductiva, $r \ge F_n$ y $b \ge F_{n+1}$. Como $q \ge 1$: $a = qb + r \ge b + r \ge F_{n+1} + F_n = F_{n+2}$.

∎

**Corolario 12.15** (cota logarítmica). El número de divisiones es menor que $1 + \log_\varphi b$, con $\varphi = \frac{1 + \sqrt 5}{2} \approx 1{,}618$, y no pasa de cinco veces el número de cifras decimales de $b$.

**Demostración · [Corolario 12.15](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#cor-lame).** Primero, $F_{k+1} \ge \varphi^{k-1}$ para $k \ge 1$, por inducción de dos pasos: $F_2 = 1 = \varphi^0$, $F_3 = 2 \ge \varphi$, y como $\varphi^2 = \varphi + 1$, $F_{k+2} = F_{k+1} + F_k \ge \varphi^{k-1} + \varphi^{k-2} = \varphi^{k-2}(\varphi + 1) = \varphi^{k}$. Con [Teorema 12.14](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#teo-lame), $b \ge F_{n+1} \ge \varphi^{n-1}$, es decir $n - 1 \le \log_\varphi b$. Si $b$ tiene $d$ cifras, $b < 10^d$ y $\log_{10} b < d$; como $\log_{10} \varphi \approx 0{,}209 > 1/5$, queda $n - 1 \le \log_{10} b / \log_{10} \varphi < 5d$, y por ser enteros, $n \le 5d$.

∎

*Diagrama: **Pasos de Euclides frente a la cota de Lamé.** Para cada $b$ de 1 a 100, la barra gris es el máximo de divisiones que hace Euclides sobre $(a, b)$ con $a > b$; la escalera morada es la cota $1 + \log_\varphi b$. Las barras suben un escalón justo en los números de Fibonacci (rombos ámbar: 2, 3, 5, 8, 13, 21, 34, 55, 89): el menor $b$ que obliga a hacer $k$ divisiones es $F_{k+1}$, y el par peor es el Fibonacci siguiente.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#12-diagrama-6))

La consecuencia es lo que hace a Euclides indispensable: para números de 300 cifras, como los de una clave RSA, bastan menos de 1.500 divisiones, cuando probar divisores uno por uno exigiría más operaciones que átomos en el universo observable. El número de pasos crece como el **logaritmo** del número, es decir, como su cantidad de cifras. Los análisis de algoritmos en general, con su notación $O$, están en [Algoritmos](https://aaramirez.github.io/algoritmos/temario.html).

> **En la práctica.** **Euclides en cada conexión segura.** Cada vez que un navegador establece una conexión con una clave RSA, o que una biblioteca criptográfica como OpenSSL genera una, se calculan máximos comunes divisores e inversos con Euclides extendido sobre números de cientos de cifras. Python lo expone en `math.gcd`, `math.lcm` y `pow(a, -1, m)`; Java, en `BigInteger.gcd` y `modInverse`; GMP, la biblioteca de enteros grandes que usan Mathematica, SageMath y muchos otros, en `mpz_gcdext`. Para números enormes se usan variantes, como el algoritmo de Lehmer, que trabaja con las cifras más altas, o el binario de Stein, que solo divide por 2, pero todas descansan en el [Lema 12.9](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html#lema-euclides-paso) y su número de pasos está acotado como en Lamé.

## Ejercicios

**Ejercicio 12.1** ★☆☆. Calcula $\gcd(252, 198)$ con el algoritmo de Euclides y escribe el resultado como combinación de 252 y 198.

**Pista.** Haz la tabla de Euclides extendido; los cocientes son 1, 3, 1 y 2.

**Solución.** $252 = 1 \cdot 198 + 54$, $198 = 3 \cdot 54 + 36$, $54 = 1 \cdot 36 + 18$, $36 = 2 \cdot 18$. El máximo común divisor es 18, y $18 = 4 \cdot 252 - 5 \cdot 198$ (comprobación: $1.008 - 990 = 18$).

**Ejercicio 12.2** ★★☆. Demuestra que si $\gcd(a, b) = 1$, $a \mid c$ y $b \mid c$, entonces $ab \mid c$.

**Pista.** Escribe $c = ak$ y usa el lema de Euclides con $b \mid ak$.

**Solución.** Como $c = ak$ y $b \mid ak$ con $\gcd(b, a) = 1$, el lema de Euclides da $b \mid k$, es decir $k = bl$. Entonces $c = abl$.

**Ejercicio 12.3** ★★☆. Demuestra que $\sqrt 2$ es irracional usando el teorema fundamental de la aritmética.

**Pista.** Si $\sqrt 2 = m/n$, entonces $2n^2 = m^2$. Cuenta cuántas veces aparece el primo 2 a cada lado.

**Solución.** De $2n^2 = m^2$, en la factorización de $m^2$ el 2 aparece un número par de veces (el doble que en $m$), y en la de $2n^2$, un número impar (uno más que el doble del de $n$). Por la unicidad de la factorización, eso es imposible.

**Ejercicio 12.4** ★★★. Demuestra que dos números de Fibonacci seguidos son coprimos y que Euclides sobre $(F_{n+2}, F_{n+1})$ hace exactamente $n$ divisiones para $n \ge 1$.

**Pista.** Para $n \ge 2$, $F_{n+2} = 1 \cdot F_{n+1} + F_n$ con $F_n < F_{n+1}$: el primer paso lleva al par anterior.

**Solución.** Por inducción. Para $n = 1$, el par es $(2, 1)$ y basta una división: $2 = 2 \cdot 1 + 0$. Para $n \ge 2$, $F_{n+1} > F_n \ge 1$, así que la primera división es $F_{n+2} = 1 \cdot F_{n+1} + F_n$ y deja el par $(F_{n+1}, F_n)$, que por hipótesis hace $n - 1$ divisiones más. En total, $n$. Como el último resto no nulo es $\gcd(2, 1) = 1$, los dos son coprimos.

## La idea clave

La división con resto es el punto de partida: todo entero se escribe como $qb + r$ con $0 \le r < b$, de una sola manera. Los primos son infinitos (Euclides) y se listan con la criba de Eratóstenes, que tacha múltiplos hasta $\sqrt n$. Todo entero se factoriza en primos de una sola manera, pero encontrar esa factorización es difícil para números grandes. El máximo común divisor no la necesita: el algoritmo de Euclides lo calcula restando y dividiendo, el extendido lo escribe como combinación $ax + by$ (Bézout), y de ahí salen el lema de Euclides y las ecuaciones diofánticas. Lamé acota sus pasos con los números de Fibonacci: a lo sumo cinco por cifra. El máximo común divisor se calcula sin factorizar, en un número de pasos logarítmico.

## Pruébate

### Pruébate

- **¿Cuánto valen el cociente y el resto de dividir $-23$ entre $4$?**
  Respuesta: $-23 = (-6) \cdot 4 + 1$: cociente $-6$ y resto 1, porque el resto debe estar entre 0 y 3.
- **¿Por qué la criba puede tachar los múltiplos de $p$ desde $p^2$?**
  Respuesta: Porque los múltiplos menores, $kp$ con $k < p$, tienen un factor primo menor que $p$ y ya fueron tachados.
- **¿Es primo $2 \cdot 3 \cdot 5 \cdot 7 \cdot 11 \cdot 13 + 1$? ¿Contradice eso la demostración de Euclides?**
  Respuesta: No es primo: 30.031 = 59 · 509. No la contradice, porque la demostración solo dice que tiene un factor primo fuera de la lista.
- **¿Cuántos divisores positivos tiene 17.576.000 = 2⁶ · 5³ · 13³?**
  Respuesta: (6 + 1)(3 + 1)(3 + 1) = 112.
- **¿Tiene solución entera $12x + 18y = 7$?**
  Respuesta: No, porque $\gcd(12, 18) = 6$ no divide a 7.
- **¿Qué pares de números hacen que Euclides dé el máximo de pasos para su tamaño?**
  Respuesta: Dos números de Fibonacci seguidos: todos los cocientes son 1 y los restos bajan lo más lento posible.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el test de primalidad de Miller-Rabin y por qué es probabilístico?
   Pista: busca «Miller-Rabin primality test witnesses».
2. ¿Qué demostró en 2002 el algoritmo AKS sobre la primalidad?
   Pista: busca «PRIMES is in P Agrawal Kayal Saxena».
3. ¿Qué son los primos de Mersenne y por qué los récords de primos grandes suelen serlo?
   Pista: busca «Lucas-Lehmer test GIMPS».
4. ¿Cómo funciona el algoritmo binario del máximo común divisor de Stein y por qué conviene en hardware?
   Pista: busca «binary GCD algorithm Stein 1967».
5. ¿Qué es un dominio euclídeo y por qué en $\mathbb{Z}[\sqrt{-5}]$ falla la factorización única?
   Pista: busca «Euclidean domain unique factorization domain Z[sqrt(-5)]».

## Para saber más

### Para saber más

- [Elementos de Euclides, libro VII](https://mathcs.clarku.edu/~djoyce/elements/bookVII/bookVII.html) · las proposiciones 1 y 2 con el algoritmo, en la edición en línea de David Joyce, en inglés
- [Elementos, libro IX, proposición 20](https://mathcs.clarku.edu/~djoyce/elements/bookIX/propIX20.html) · la demostración original de que los primos son infinitos, en inglés
- [Mining Your Ps and Qs](https://factorable.net/) · el estudio de 2012 que rompió claves RSA con máximos comunes divisores, en inglés
- [Mathematics for Computer Science](https://courses.csail.mit.edu/6.042/spring18/mcs.pdf) · el libro libre de Lehman, Leighton y Meyer (MIT), capítulo de teoría de números, en inglés
