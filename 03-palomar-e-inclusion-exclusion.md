---
titulo: "El palomar y la inclusión-exclusión"
curso: "Matemáticas discretas"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El palomar y la inclusión-exclusión

*Si hay más buses que barrios, a algún barrio le tocan dos. Parece demasiado obvio para ser un teorema, y sin embargo demuestra que toda función de hash tiene colisiones y que entre seis personas siempre hay tres que se conocen o tres que no. Su compañera, la inclusión-exclusión, cuenta uniones de conjuntos que se solapan: sumar y corregir.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html.

El material de Computación está en proceso de curado: puede tener errores.

## El principio del palomar y su versión generalizada

La empresa de transporte de Ciudad Ejemplo asigna 9 buses de reserva a los 8 barrios. Sin saber nada de la asignación, se puede afirmar algo: hay un barrio con al menos dos buses. Si cada barrio tuviera a lo sumo uno, habría a lo sumo 8 buses.

> **Imagínalo así.** En un palomar con 8 nichos se guardan 9 palomas. Alguna paloma tiene que compartir nicho. No sabemos cuál ni en qué nicho, pero sabemos que pasa. Esa es la fuerza y la debilidad del principio: asegura que algo existe sin decir dónde está.

**Teorema 3.1** (principio del palomar). Si $n + 1$ objetos se reparten en $n$ cajas, alguna caja contiene al menos dos objetos. Dicho con funciones: si $A$ y $B$ son finitos y $|A| > |B|$, ninguna función $f : A \to B$ es **inyectiva** (*injective*): existen $a \ne a'$ con $f(a) = f(a')$.

**Demostración · [Teorema 3.1](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#c3-palomar).** Si cada una de las $n$ cajas contuviera a lo sumo un objeto, por la regla de la suma habría a lo sumo $n$ objetos, y hay $n + 1$. $\blacksquare$

∎

Se lo llama **principio del palomar** (*pigeonhole principle*) o principio de las cajas de Dirichlet, porque Peter Gustav Lejeune Dirichlet lo usó en 1834 en teoría de números, con el nombre alemán *Schubfachprinzip*, «principio de los cajones». Su versión generalizada cuenta cuántos objetos, como mínimo, comparten caja. Escribimos $\lceil x \rceil$ para el **techo** (*ceiling*) de $x$, el menor entero mayor o igual que $x$.

**Teorema 3.2** (palomar generalizado). Si $N$ objetos se reparten en $k$ cajas, alguna caja contiene al menos $\lceil N/k \rceil$ objetos.

**Demostración · [Teorema 3.2](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#c3-palomar-gen).** Si todas las cajas tuvieran a lo sumo $\lceil N/k \rceil - 1$ objetos, como $\lceil N/k \rceil - 1 < N/k$, el total sería menor que $k \cdot N/k = N$. $\blacksquare$

∎

Con 30 buses en 8 barrios, alguno recibe al menos $\lceil 30/8 \rceil = 4$. El principio se aplica tanto más fácil cuanto mejor se eligen las cajas.

**Ejemplo 3.3** (dos que suman 9). Si se eligen 5 números distintos del 1 al 8, dos de ellos suman 9. Las cajas son los cuatro pares $\{1,8\}, \{2,7\}, \{3,6\}, \{4,5\}$: cada número cae en exactamente una, y con 5 números alguna caja recibe dos, que suman 9. Con 4 números no basta: $\{1, 2, 3, 4\}$ no tiene dos que sumen 9.

*Diagrama: **El palomar con los barrios.** Ocho cajas, una por barrio (C, P, M, V, D, R, E, B), y nueve buses repartidos de una manera cualquiera: una caja, aquí San Rafael, recibe dos. La flecha de abajo es la versión con funciones: una función de un conjunto de 9 elementos en uno de 8 no puede ser inyectiva. A la derecha, el caso generalizado: con 30 buses, alguna caja tiene al menos $\lceil 30/8 \rceil = 4$.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#03-diagrama-1))

## Aplicaciones: subsucesiones monótonas (Erdős-Szekeres) y colisiones de *hashing*

Un sensor cuenta los vehículos que pasan por una avenida en diez franjas horarias y obtiene diez números distintos: 6, 9, 2, 8, 4, 10, 1, 7, 3, 5 (en cientos). Por desordenados que parezcan, entre ellos hay siempre una tendencia: cuatro franjas, no necesariamente seguidas, en que el tránsito crece o decrece todo el tiempo. Aquí, 9, 8, 4 y 1 decrecen. No es suerte: es un teorema que Paul Erdős y George Szekeres publicaron en 1935.

Una **subsucesión** (*subsequence*) de $a_1, \dots, a_m$ es una sucesión $a_{j_1}, a_{j_2}, \dots$ con $j_1 < j_2 < \dots$: se borran términos sin reordenar los que quedan. Es **creciente** si cada término es mayor que el anterior y **decreciente** si es menor.

**Teorema 3.4** (Erdős-Szekeres). Toda sucesión de $n^2 + 1$ números reales distintos tiene una subsucesión creciente de largo $n + 1$ o una decreciente de largo $n + 1$.

La idea de la demostración es poner a cada término una etiqueta con dos números y mostrar que no hay dos etiquetas iguales; si no hubiera subsucesiones largas, habría más términos que etiquetas posibles.

**Demostración · [Teorema 3.4](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#c3-erdos-szekeres).** Sea $a_1, \dots, a_{n^2+1}$ la sucesión. Para cada $k$, sea $i_k$ el largo de la subsucesión creciente más larga que **termina** en $a_k$, y $d_k$ el de la decreciente más larga que termina en $a_k$. Afirmamos que si $j < k$, entonces $(i_j, d_j) \ne (i_k, d_k)$. En efecto, como los números son distintos, o bien $a_j < a_k$, y entonces la creciente más larga que termina en $a_j$ se alarga con $a_k$, así que $i_k \ge i_j + 1$; o bien $a_j > a_k$, y entonces $d_k \ge d_j + 1$. Supongamos ahora que no hay subsucesiones monótonas de largo $n + 1$. Entonces $1 \le i_k, d_k \le n$ para todo $k$, y hay solo $n^2$ pares posibles para $n^2 + 1$ términos. Por el principio del palomar, dos términos tendrían la misma etiqueta, lo que es imposible. $\blacksquare$

∎

*Diagrama: **Las etiquetas de Erdős-Szekeres.** Las diez lecturas del sensor como barras, en orden, con su etiqueta $(i_k, d_k)$ debajo: el largo de la creciente y de la decreciente más largas que terminan en cada una. Los diez pares son distintos. Como $10 = 3^2 + 1$, alguna etiqueta tiene que pasar de 3: la lectura 1 tiene $d = 4$, y la decreciente 9, 8, 4, 1 aparece en ámbar. El teorema es justo: la sucesión 3, 2, 1, 6, 5, 4, 9, 8, 7, de $3^2$ términos, no tiene ninguna subsucesión monótona de largo 4.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#03-diagrama-2))

La aplicación más cotidiana del palomar está en el corazón de la informática. Una **función de *hash*** (*hash function*) manda claves de un conjunto enorme (todos los nombres, todos los archivos, todas las placas) a un conjunto pequeño de valores, por ejemplo las posiciones de una tabla. Las **tablas de *hash*** (*hash tables*), como los diccionarios de Python, guardan cada clave en la posición que indica su *hash*. Cuando dos claves distintas tienen el mismo *hash* hay una **colisión** (*collision*).

**Proposición 3.5** (las colisiones son inevitables). Si una función de *hash* manda $N$ claves a $m < N$ posiciones, hay al menos una colisión, y alguna posición recibe al menos $\lceil N/m \rceil$ claves. En particular, una función de *hash* con salidas de $b$ bits, como SHA-256 con $b = 256$, aplicada a todos los archivos posibles, tiene infinitas colisiones.

La demostración es el palomar generalizado: las claves son los objetos y las posiciones, las cajas. Con 1.000 placas en una tabla de 128 posiciones, alguna recibe al menos $\lceil 1000/128 \rceil = 8$. Por eso las tablas de *hash* no evitan las colisiones: las manejan, guardando en cada posición una lista de claves (encadenamiento) o buscando la siguiente posición libre (direccionamiento abierto). Y una función de *hash* criptográfica no puede ser libre de colisiones: lo que se le pide es que encontrar una sea computacionalmente imposible en la práctica, tema del curso de [Criptografía](https://aaramirez.github.io/criptografia/temario.html). Cuántas claves hacen falta para que una colisión sea **probable**, y no solo posible, es la paradoja del cumpleaños del capítulo de probabilidad discreta.

El mismo argumento demuestra un límite de la compresión de datos: **ningún compresor sin pérdida acorta todos los archivos**. Hay $2^n$ archivos de $n$ bits y solo $2^0 + 2^1 + \dots + 2^{n-1} = 2^n - 1$ archivos más cortos. Si el compresor acortara todos los de $n$ bits, dos de ellos irían a parar al mismo archivo comprimido, y al descomprimir no se sabría cuál era el original. ZIP, gzip y PNG achican los archivos con patrones y agrandan un poco los que parecen aleatorios.

*Diagrama: **Dos colisiones obligadas por el palomar.** A la izquierda, una tabla de *hash* de 4 posiciones y 6 placas: el *hash* de cada placa elige su posición, y como hay más placas que posiciones, al menos dos comparten (aquí, `MVR-207` y `CPB-118` en la posición 2, y dos más en la 0). A la derecha, la compresión: los 8 archivos de 3 bits no caben, sin chocar, en los 7 archivos de menos de 3 bits (el vacío, 0, 1, 00, 01, 10 y 11).* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#03-diagrama-3))

### Práctica (en la terminal): Colisiones de hash y subsucesiones monótonas en Python

Vas a meter placas al azar en una tabla de 128 posiciones para ver el palomar generalizado, y a buscar la subsucesión monótona más larga de una sucesión al azar. Entra a la carpeta `discretas` y activa el entorno, como en el capítulo 1.

1. Guarda este programa como `palomar.py`:

```
"""El palomar en acción: colisiones en una tabla de hash y el teorema de Erdős-Szekeres.

Uso: python palomar.py
"""
import random
import string
import zlib
from collections import Counter

random.seed(2026)
letras, digitos = string.ascii_uppercase, string.digits

def placa():
    return "".join(random.choices(letras, k=3)) + "-" + "".join(random.choices(digitos, k=3))

# 1. Palomar generalizado: 1.000 placas en 128 posiciones
placas = {placa() for _ in range(1000)}
pos = Counter(zlib.crc32(p.encode()) % 128 for p in placas)
print(f"{len(placas)} placas en 128 posiciones; la más llena tiene {max(pos.values())}, "
      f"el palomar garantiza al menos {-(-len(placas) // 128)}")

# 2. La primera colisión: ¿cuántas placas hasta que dos comparten posición?
vistas = {}
for i in range(1, 129 + 1):
    p = placa()
    h = zlib.crc32(p.encode()) % 128
    if h in vistas:
        print(f"Primera colisión con la placa número {i}: {vistas[h]} y {p} van a la posición {h}")
        break
    vistas[h] = p

# 3. Erdős-Szekeres: etiquetas (i, d) de una sucesión de n^2 + 1 = 26 números distintos
n = 5
a = random.sample(range(100), n * n + 1)
I, D = [], []
for k in range(len(a)):
    I.append(1 + max((I[j] for j in range(k) if a[j] < a[k]), default=0))
    D.append(1 + max((D[j] for j in range(k) if a[j] > a[k]), default=0))
print("Sucesión:", a)
print("Etiquetas distintas:", len(set(zip(I, D))) == len(a))
print(f"Creciente más larga: {max(I)}, decreciente más larga: {max(D)} (el teorema garantiza {n + 1} en alguna)")
```

2. Córrelo:

```
# Windows
python palomar.py

# macOS y Linux
python3 palomar.py
```

**Qué observar:** la posición más llena de la tabla tiene bastante más que las 8 placas que garantiza el palomar (con esta semilla, 14): el palomar es una cota que vale para **cualquier** función, aun la mejor repartida, y una función real reparte con algo de azar. La primera colisión llega mucho antes de la placa 129, la que el palomar hace obligatoria: con esta semilla, en la placa 19. Que llegue tan pronto es la paradoja del cumpleaños. En la sucesión de 26 números, las 26 etiquetas son distintas y al menos uno de los dos largos llega a 6 (con esta semilla, los dos lo pasan: 8 y 7). Cambia la semilla de `random.seed` y vuelve a correrlo: los números cambian, las garantías no.

## La inclusión-exclusión para dos, tres y n conjuntos

¿Cuántas placas de Ciudad Ejemplo contienen la letra A o el dígito 7? Sea $A$ el conjunto de placas con al menos una A y $S$ el de placas con al menos un 7. La regla de la suma no sirve: una placa como `AMV-417` está en los dos, y sumar $|A| + |S|$ la cuenta dos veces. Hay que restar lo que se contó de más.

**Teorema 3.6** (inclusión-exclusión para dos conjuntos). Para conjuntos finitos $A$ y $B$, $|A \cup B| = |A| + |B| - |A \cap B|$.

**Demostración · [Teorema 3.6](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#c3-ie2).** $A \cup B$ es la unión disjunta de $A$ y $B \setminus A$, y $B$ es la unión disjunta de $B \setminus A$ y $A \cap B$. Por la regla de la suma, $|A \cup B| = |A| + |B \setminus A| = |A| + |B| - |A \cap B|$. $\blacksquare$

∎

Para las placas, conviene contar los complementos: hay $25^3 \cdot 10^3 = 15.625.000$ placas sin ninguna A, así que $|A| = 17.576.000 - 15.625.000 = 1.951.000$. Del mismo modo, $|S| = 26^3 \cdot (10^3 - 9^3) = 17.576 \cdot 271 = 4.763.096$ y $|A \cap S| = 1.951 \cdot 271 = 528.721$. Entonces

$$
|A \cup S| = 1.951.000 + 4.763.096 - 528.721 = 6.185.375.
$$

Con tres conjuntos, al sumar los tres y restar las tres intersecciones de a dos, los elementos que están en los tres se suman tres veces y se restan tres veces: hay que volver a sumarlos.

$$
|A \cup B \cup C| = |A| + |B| + |C| - |A \cap B| - |A \cap C| - |B \cap C| + |A \cap B \cap C|.
$$

**Ejemplo 3.7** (números que no son múltiplos de 2, 3 ni 5). ¿Cuántos números del 1 al 1.000 no son divisibles por 2, ni por 3, ni por 5? Sean $A_2, A_3, A_5$ los múltiplos de cada uno. Los múltiplos de $d$ entre 1 y 1.000 son $\lfloor 1000/d \rfloor$, y un número es múltiplo de 2 y de 3 si y solo si lo es de 6. Entonces $|A_2 \cup A_3 \cup A_5| = 500 + 333 + 200 - 166 - 100 - 66 + 33 = 734$, y los que no son divisibles por ninguno son $1000 - 734 = 266$.

El patrón general alterna signos según cuántos conjuntos se intersecan.

**Teorema 3.8** (principio de inclusión-exclusión). Para conjuntos finitos $A_1, \dots, A_n$,

$$
\Big|\bigcup_{i=1}^{n} A_i\Big| = \sum_{\emptyset \ne S \subseteq \{1, \dots, n\}} (-1)^{|S|+1} \Big|\bigcap_{i \in S} A_i\Big|.\tag{3.1}
$$

La idea de la demostración es contar, para cada elemento, cuántas veces lo cuenta el lado derecho, y ver que siempre es exactamente una vez si está en la unión.

**Demostración · [Teorema 3.8](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#c3-ie).** Sea $x$ un elemento de la unión y sea $t \ge 1$ el número de conjuntos $A_i$ que lo contienen. El término de $S$ cuenta a $x$ si y solo si $x$ está en todos los $A_i$ con $i \in S$, es decir, si $S$ es uno de los subconjuntos de esos $t$ índices. Hay $\binom{t}{j}$ subconjuntos con $j$ elementos, y cada uno aporta $(-1)^{j+1}$. En total, $x$ se cuenta

$$
\sum_{j=1}^{t} (-1)^{j+1}\binom{t}{j} = 1 - \sum_{j=0}^{t} (-1)^{j}\binom{t}{j} = 1 - (1 - 1)^t = 1
$$

vez, por el teorema del binomio. Un elemento que no está en la unión no aparece en ningún término. Así que el lado derecho cuenta cada elemento de la unión exactamente una vez. $\blacksquare$

∎

*Diagrama: **La inclusión-exclusión para tres conjuntos, zona por zona.** Tres círculos A, B y C. En cada una de las siete zonas, la cuenta de cuántas veces la suman y la restan los términos de la fórmula: una zona que está solo en A se suma una vez; una que está en A y B, $+1 +1 -1 = 1$; la zona central, en los tres, $+3 - 3 + 1 = 1$. Todas las zonas terminan contadas exactamente una vez, que es lo que dice la demostración con $(1 - 1)^t = 0$.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#03-diagrama-4))

> **Laboratorio interactivo: El diagrama de Venn de inclusión-exclusión: agrega conjuntos y mira qué zonas se suman y cuáles se restan**
>
> Elige cuántos conjuntos (uno, dos o tres) y de qué números son múltiplos, y cuántos números hay del 1 al $N$. Cada zona del diagrama muestra cuántos números caen en ella. Toca una zona para ver cuántas veces la suma y la resta cada término de la fórmula, y compara el total de la fórmula con el conteo directo.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#03-lab-2

## Desarreglos: nadie recibe su propio sombrero

En la fiesta de fin de año de la empresa de transporte, los 8 conductores de la Línea 1 dejan su gorra en la entrada y, al salir, cada uno toma una al azar. ¿Cuál es la probabilidad de que nadie se lleve la suya? Es el **problema de los sombreros**, que Pierre Rémond de Montmort planteó en 1708 como el *problème des rencontres*.

**Definición 3.9** (desarreglo). Un **desarreglo** (*derangement*) de $\{1, \dots, n\}$ es una permutación $\sigma$ sin **puntos fijos** (*fixed points*): $\sigma(i) \ne i$ para todo $i$. Su número se escribe $D_n$.

Con 3 conductores hay $3! = 6$ maneras de repartir las gorras y solo 2 desarreglos: 2-3-1 y 3-1-2 (el conductor 1 se lleva la gorra 2, el 2 la 3 y el 3 la 1, o al revés).

**Teorema 3.10** (fórmula de los desarreglos). Para $n \ge 0$,

$$
D_n = n! \sum_{j=0}^{n} \frac{(-1)^j}{j!} = n!\Big(1 - \frac{1}{1!} + \frac{1}{2!} - \dots + \frac{(-1)^n}{n!}\Big).
$$

**Demostración · [Teorema 3.10](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#c3-desarreglos).** Sea $A_i$ el conjunto de las permutaciones que dejan fijo a $i$. Los desarreglos son las permutaciones que no están en ninguna $A_i$, así que $D_n = n! - |A_1 \cup \dots \cup A_n|$. Una permutación que fija los $j$ elementos de un conjunto $S$ queda libre en los otros $n - j$: $|\bigcap_{i \in S} A_i| = (n - j)!$. Hay $\binom{n}{j}$ conjuntos $S$ de tamaño $j$, y por [Teorema 3.8](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#c3-ie)

$$
D_n = n! - \sum_{j=1}^{n} (-1)^{j+1}\binom{n}{j}(n-j)! = \sum_{j=0}^{n} (-1)^j \frac{n!}{j!\,(n-j)!}(n-j)! = n!\sum_{j=0}^{n} \frac{(-1)^j}{j!}. \quad\blacksquare
$$

∎

La suma es el comienzo de la serie de $e^{-1} = \sum_{j \ge 0} (-1)^j / j!$, así que la probabilidad de que nadie se lleve su gorra, $D_n / n!$, tiende a $1/e \approx 0{,}3679$. La convergencia es rapidísima: para los 8 conductores, $D_8 = 14.833$ de $40.320$ repartos, una probabilidad de $0{,}367882$, que ya coincide con $1/e$ en cinco decimales. De hecho, para $n \ge 1$, $D_n$ es el entero más cercano a $n!/e$. Los primeros valores son $D_0 = 1, D_1 = 0, D_2 = 1, D_3 = 2, D_4 = 9, D_5 = 44, D_6 = 265$.

**Proposición 3.11** (recurrencia de los desarreglos). Para $n \ge 2$, $D_n = (n-1)\,(D_{n-1} + D_{n-2})$.

**Demostración · [Proposición 3.11](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#c3-desarreglos-rec).** En un desarreglo, el conductor $n$ se lleva la gorra de otro, digamos $k$: hay $n - 1$ opciones para $k$, y por simetría cada una da el mismo número de desarreglos. Fijado $k$, hay dos casos. Si $k$ se lleva la gorra de $n$, los dos intercambiaron gorras y los otros $n - 2$ forman un desarreglo: $D_{n-2}$ maneras. Si $k$ no se lleva la gorra de $n$, quitamos al conductor $n$ y su gorra, y la gorra de $n$ pasa a hacer el papel de la gorra prohibida de $k$: lo que queda es un reparto de $n - 1$ gorras entre $n - 1$ conductores donde nadie, $k$ incluido, se lleva «la suya», un desarreglo de $n - 1$: $D_{n-1}$ maneras. $\blacksquare$

∎

*Diagrama: **Los desarreglos de tres gorras y la constante 1/e.** Arriba, las seis permutaciones de 3 gorras como flechas de cada conductor a la gorra que se lleva; las dos sin puntos fijos, 2-3-1 y 3-1-2, en verde, y en las demás un círculo marca al que se llevó la suya. Abajo, la proporción $D_n/n!$ para $n = 1$ a $8$: 0; 0,5; 0,333; 0,375; 0,367… y la línea punteada de $1/e \approx 0{,}3679$, a la que se pega desde $n = 5$.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#03-diagrama-5))

Los desarreglos están detrás de un juego conocido, el **amigo secreto** (*Secret Santa*): cada persona saca un papel con el nombre de a quién le hace un regalo, y el sorteo falla si alguien se saca a sí mismo. Un sorteo al azar sale bien con probabilidad cercana a $1/e$, así que en promedio hay que sortear unas $e \approx 2{,}7$ veces. Las aplicaciones de amigo secreto en línea sortean directamente un desarreglo, por ejemplo eligiendo al azar una permutación cíclica.

## Funciones sobreyectivas y números de Stirling de segunda especie

La alcaldía tiene 5 obras viales pendientes y 3 cuadrillas. Quiere repartir las obras de modo que cada cuadrilla tenga al menos una. Un reparto es una función de las 5 obras en las 3 cuadrillas, y la condición dice que la función es sobreyectiva.

**Teorema 3.12** (número de funciones sobreyectivas). El número de funciones sobreyectivas de un conjunto de $k$ elementos en uno de $n$ elementos es

$$
\operatorname{Sob}(k, n) = \sum_{i=0}^{n} (-1)^i \binom{n}{i} (n - i)^k.
$$

**Demostración · [Teorema 3.12](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#c3-sobre).** Hay $n^k$ funciones en total. Sea $A_j$ el conjunto de las funciones que no usan el elemento $j$ del codominio; las sobreyectivas son las que no están en ninguna $A_j$. Una función que evita los $i$ elementos de un conjunto $S$ toma valores en los $n - i$ restantes: hay $(n-i)^k$. Por la inclusión-exclusión, $\operatorname{Sob}(k, n) = n^k - \sum_{i \ge 1} (-1)^{i+1}\binom{n}{i}(n-i)^k$, que es la fórmula. $\blacksquare$

∎

Para las obras: $3^5 - 3 \cdot 2^5 + 3 \cdot 1^5 - 0 = 243 - 96 + 3 = 150$ repartos. Si las cuadrillas fueran intercambiables (lo que importa es qué obras van juntas, no a cuál cuadrilla), cada agrupación se contaría $3! = 6$ veces, una por cada manera de asignar los grupos a las cuadrillas: habría $150 / 6 = 25$ agrupaciones.

**Definición 3.13** (números de Stirling de segunda especie). El **número de Stirling de segunda especie** (*Stirling number of the second kind*) $S(k, n)$ es el número de maneras de partir un conjunto de $k$ elementos en $n$ bloques no vacíos, sin orden entre los bloques. Por la regla del cociente, $S(k, n) = \operatorname{Sob}(k, n) / n!$.

Así, $S(5, 3) = 25$ y $S(4, 2) = 7$: los 4 barrios del sur (V, D, R, E) se pueden partir en dos zonas no vacías de 7 maneras (cuatro con un barrio solo y tres barrios juntos, y tres con dos y dos). Los números de Stirling tienen su propio triángulo, como el de Pascal.

**Proposición 3.14** (recurrencia de Stirling). Para $k, n \ge 1$, $S(k, n) = S(k-1, n-1) + n\,S(k-1, n)$, con $S(0,0) = 1$ y $S(k, 0) = S(0, n) = 0$ si $k, n \ge 1$.

**Demostración · [Proposición 3.14](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#c3-stirling-rec).** Fijamos el elemento $k$ de un conjunto de $k$ elementos. En una partición en $n$ bloques, o bien $k$ está solo en su bloque, y los otros $k - 1$ forman una partición en $n - 1$ bloques, $S(k-1, n-1)$ maneras; o bien $k$ comparte bloque, y quitándolo queda una partición de $k - 1$ elementos en $n$ bloques a la que $k$ se agrega en uno de los $n$ bloques, $n\,S(k-1, n)$ maneras. $\blacksquare$

∎

Estos números aparecen en el análisis de la **distribución de carga** (*load balancing*): $k$ peticiones repartidas entre $n$ servidores dejan a todos con trabajo de $\operatorname{Sob}(k,n)$ maneras, y en las bases de datos, al contar de cuántas maneras se puede particionar una tabla. La suma $\sum_n S(k, n)$, el número total de particiones de un conjunto de $k$ elementos, se llama número de Bell.

## Teoría de Ramsey: entre seis personas, tres se conocen o tres no se conocen

En una reunión de la junta de vecinos hay 6 personas. Cada par de ellas se conoce o no se conoce. La afirmación sorprendente es que siempre hay tres que se conocen entre sí, o tres que no se conocen entre sí. Con 5 personas puede no pasar.

Para decirlo con precisión, usamos el lenguaje de los grafos que la parte 4 desarrolla. El **grafo completo** (*complete graph*) $K_N$ tiene $N$ vértices y una arista entre cada par: $\binom{N}{2}$ aristas. Una **2-coloración** de sus aristas pinta cada arista de rojo o de azul (rojo: se conocen; azul: no se conocen). Un **triángulo monocromático** son tres vértices cuyas tres aristas tienen el mismo color.

**Teorema 3.15** (R(3,3) = 6). Toda 2-coloración de las aristas de $K_6$ tiene un triángulo monocromático. Existe una 2-coloración de $K_5$ sin triángulos monocromáticos.

La idea de la demostración es aplicar el palomar a las 5 aristas de un vértice: 3 de ellas tienen el mismo color, y sus extremos no pueden evitar el triángulo.

**Demostración · [Teorema 3.15](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#c3-ramsey33).** Sea $v$ un vértice de $K_6$. De $v$ salen 5 aristas, pintadas con 2 colores; por el palomar generalizado, al menos $\lceil 5/2 \rceil = 3$ tienen el mismo color, digamos rojo, y van a los vértices $a, b, c$. Si alguna de las aristas $ab$, $ac$, $bc$ es roja, por ejemplo $ab$, entonces $v, a, b$ es un triángulo rojo. Si ninguna es roja, las tres son azules y $a, b, c$ es un triángulo azul.

Para $K_5$: se ubican los 5 vértices como los de un pentágono, se pintan de rojo los 5 lados y de azul las 5 diagonales. Los lados rojos forman un ciclo de largo 5, que no tiene triángulos; las diagonales azules forman otro ciclo de largo 5 (la estrella), que tampoco. $\blacksquare$

∎

*Diagrama: **La demostración de R(3,3) = 6 en dos pasos.** A la izquierda, el vértice $v$ de $K_6$ y sus 5 aristas: por el palomar, 3 son del mismo color, rojo, y llegan a $a$, $b$ y $c$. En el centro, el primer caso: si una arista entre $a$, $b$ y $c$ es roja, forma un triángulo rojo con $v$. A la derecha, el segundo caso: si ninguna es roja, $a$, $b$, $c$ forman un triángulo azul. Abajo, la coloración de $K_5$ que evita los dos: el pentágono rojo y la estrella azul.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#03-diagrama-6))

En Ciudad Ejemplo se puede ver con los barrios: entre 6 barrios cualesquiera, o hay tres unidos dos a dos por avenidas, o hay tres sin ninguna avenida entre ellos. Centro, Puerto y Mirador forman un triángulo de avenidas; Puerto, El Prado y San Rafael, en cambio, no tienen ninguna avenida entre sí.

> **Laboratorio interactivo: El juego de Ramsey: colorea las aristas de K₆ en dos colores e intenta evitar un triángulo de un solo color**
>
> Toca cada arista para pintarla de rojo, de azul o dejarla sin color. Intenta pintar las 15 aristas de $K_6$ sin formar un triángulo de un solo color: el laboratorio marca cada triángulo monocromático que aparezca. Cambia a $K_5$ y busca la coloración que lo logra.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#03-lab-1

**Definición 3.16** (números de Ramsey). El **número de Ramsey** (*Ramsey number*) $R(s, t)$ es el menor $N$ tal que toda 2-coloración de las aristas de $K_N$ tiene un $K_s$ rojo (con todas sus aristas rojas) o un $K_t$ azul.

El teorema dice $R(3,3) = 6$. Que $R(s,t)$ exista para todos $s$ y $t$ es el **teorema de Ramsey**, que el lógico británico Frank Ramsey demostró en 1930 en un artículo sobre lógica, en una versión más general. Su mensaje es que el desorden completo es imposible: en cualquier estructura bastante grande aparece un orden.

**Teorema 3.17** (cota de Erdős-Szekeres para Ramsey). Para $s, t \ge 2$, $R(s, t) \le R(s-1, t) + R(s, t-1)$, con $R(s, 2) = s$ y $R(2, t) = t$. En consecuencia, $R(s, t) \le \binom{s + t - 2}{s - 1}$.

**Demostración · [Teorema 3.17](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html#c3-ramsey).** $R(s, 2) = s$: en $K_s$, o todas las aristas son rojas, o hay una azul, que ya es un $K_2$ azul; y $K_{s-1}$ todo rojo no tiene ninguno de los dos. Igual para $R(2, t)$. Para la desigualdad, sea $N = R(s-1, t) + R(s, t-1)$, y tomemos una 2-coloración de $K_N$ y un vértice $v$. Sus $N - 1$ vecinos se dividen en los rojos, $X$, y los azules, $Y$, con $|X| + |Y| = N - 1$. Por el palomar, $|X| \ge R(s-1, t)$ o $|Y| \ge R(s, t-1)$ (si no, $|X| + |Y| \le N - 2$). En el primer caso, dentro de $X$ hay un $K_{s-1}$ rojo, que con $v$ forma un $K_s$ rojo, o un $K_t$ azul. El segundo caso es simétrico. La cota con el binomial sale por inducción sobre $s + t$: con la identidad de Pascal, $\binom{s+t-3}{s-2} + \binom{s+t-3}{s-1} = \binom{s+t-2}{s-1}$. $\blacksquare$

∎

La cota da $R(3,3) \le \binom{4}{2} = 6$, exacta, y $R(4,4) \le \binom{6}{3} = 20$; el valor real, $R(4,4) = 18$, lo demostraron Greenwood y Gleason en 1955. Más allá, casi nada se sabe con exactitud. Para $R(5,5)$ solo se sabe que está entre 43 y 46: la cota superior de 46 la obtuvieron Vigleik Angeltveit y Brendan McKay en 2024, combinando teoría con una búsqueda por computadora a gran escala. Una búsqueda ingenua es imposible: $K_{43}$ tiene 903 aristas, y hay $2^{903}$ coloraciones. Erdős lo decía con una imagen: si unos extraterrestres amenazaran con destruir la Tierra a menos que les dijéramos $R(5,5)$, convendría poner a todas las computadoras del mundo a calcularlo; si pidieran $R(6,6)$, convendría prepararse para pelear.

> **Un caso real.** Los problemas de tipo Ramsey se atacan hoy con **resolutores SAT** (*SAT solvers*), programas que deciden si una fórmula lógica enorme se puede satisfacer. En 2016, Marijn Heule, Oliver Kullmann y Victor Marek resolvieron con un resolutor SAT el problema de las ternas pitagóricas booleanas: si los enteros del 1 al 7.825 se pintan de dos colores, siempre hay una terna $a^2 + b^2 = c^2$ de un solo color, y hasta el 7.824 se puede evitar. La demostración ocupó unos 200 terabytes, una de las más largas que se han escrito, y se verificó con un programa independiente. Es un resultado del estilo de Ramsey, sobre colorear y no poder evitar una estructura, demostrado por el palomar llevado al extremo: probar todas las cajas.

> **En la práctica.** **El palomar como prueba de imposibilidad.** Cuando alguien anuncia un compresor que reduce cualquier archivo, un sistema de identificadores de 32 bits para más de cuatro mil millones de objetos o una función de *hash* sin colisiones, el palomar responde en una línea. En el diseño de sistemas se usa también al revés, para dimensionar: si un servicio recibe 10.000 peticiones por segundo y tiene 16 servidores, alguno recibe al menos 625, y la capacidad de cada servidor se planifica para el peor reparto, no para el promedio. Las herramientas que prueban cotas de este tipo de forma automática, como los resolutores SAT y los asistentes de demostración, se estudian en [Lógica simbólica](https://aaramirez.github.io/logica-simbolica/temario.html).

## Ejercicios

**Ejercicio 3.1** ★☆☆. ¿Cuántas placas hay que emitir, como mínimo, para estar seguros de que dos tienen las mismas tres letras?

**Pista.** Las cajas son las combinaciones de tres letras.

**Solución.** Hay $26^3 = 17.576$ combinaciones de letras; con $17.577$ placas, dos comparten letras.

**Ejercicio 3.2** ★☆☆. ¿Cuántos números del 1 al 1.000 son divisibles por 3 o por 7?

**Pista.** $\lfloor 1000/3 \rfloor$, $\lfloor 1000/7 \rfloor$ y $\lfloor 1000/21 \rfloor$.

**Solución.** $333 + 142 - 47 = 428$.

**Ejercicio 3.3** ★★☆. Demuestra que entre 11 números enteros cualesquiera hay dos cuya diferencia es múltiplo de 10.

**Pista.** Las cajas son los restos de dividir por 10.

**Solución.** Hay 10 restos posibles, del 0 al 9; con 11 números, dos tienen el mismo resto, y su diferencia es múltiplo de 10.

**Ejercicio 3.4** ★★☆. ¿De cuántas maneras se reparten las 8 gorras de modo que exactamente 2 conductores se lleven la suya?

**Pista.** Elige quiénes son los dos, y los otros 6 forman un desarreglo.

**Solución.** $\binom{8}{2} D_6 = 28 \cdot 265 = 7.420$.

**Ejercicio 3.5** ★★☆. Calcula $S(5, 2)$ de dos maneras: con la fórmula de las sobreyectivas y con un argumento directo.

**Pista.** Partir en dos bloques no vacíos es elegir un subconjunto propio no vacío, y el complemento da el mismo par.

**Solución.** $\operatorname{Sob}(5,2) = 2^5 - 2 = 30$ y $S(5,2) = 30/2 = 15$. Directo: hay $2^5 - 2 = 30$ subconjuntos propios no vacíos, y cada partición $\{X, X^c\}$ aparece dos veces.

**Ejercicio 3.6** ★★★. Demuestra que en toda 2-coloración de $K_6$ hay al menos dos triángulos monocromáticos.

**Pista.** Cuenta los triángulos **no** monocromáticos a través de sus «ángulos bicolores»: los pares de aristas de distinto color que comparten un vértice.

**Solución.** Si un vértice tiene $r$ aristas rojas y $5 - r$ azules, es vértice de $r(5-r) \le 6$ ángulos bicolores. En total hay a lo sumo $6 \cdot 6 = 36$. Cada triángulo no monocromático tiene exactamente 2 ángulos bicolores, así que hay a lo sumo 18 triángulos no monocromáticos, y como $K_6$ tiene $\binom{6}{3} = 20$ triángulos, al menos 2 son monocromáticos.

## La idea clave

El principio del palomar dice que una función de un conjunto más grande en uno más chico tiene que repetir valores. Con buenas cajas demuestra que hay subsucesiones monótonas largas, que las funciones de *hash* tienen colisiones, que ningún compresor acorta todos los archivos y que entre seis personas hay tres que se conocen o tres que no. La inclusión-exclusión cuenta uniones que se solapan sumando, restando y volviendo a sumar las intersecciones, y funciona porque cada elemento se cuenta $1 - (1-1)^t = 1$ vez. De ella salen los desarreglos, cuya proporción tiende a $1/e$, y las funciones sobreyectivas, que dan los números de Stirling. Si hay más objetos que cajas, alguna caja se repite; si los conjuntos se solapan, se suma y se corrige.

## Pruébate

### Pruébate

- **En un curso hay 40 estudiantes. ¿Puedes asegurar que cuatro cumplen años el mismo mes?**
  Respuesta: Sí: con 40 estudiantes en 12 meses, algún mes tiene al menos $\lceil 40/12 \rceil = 4$.
- **¿Por qué toda función de *hash* tiene colisiones?**
  Respuesta: Porque manda un conjunto de claves más grande que su conjunto de valores; por el palomar, dos claves comparten valor.
- **¿Cuánto vale $|A \cup B \cup C|$ si cada conjunto tiene 10 elementos, cada par comparte 3 y los tres comparten 1?**
  Respuesta: $30 - 9 + 1 = 22$.
- **¿Cuántos desarreglos tiene un conjunto de 4 elementos?**
  Respuesta: $D_4 = 24(1 - 1 + 1/2 - 1/6 + 1/24) = 9$.
- **¿Qué cuenta $S(k, n)$?**
  Respuesta: Las particiones de un conjunto de $k$ elementos en $n$ bloques no vacíos, sin orden entre los bloques; es el número de sobreyectivas dividido por $n!$.
- **¿Por qué $R(3,3)$ no es 5?**
  Respuesta: Porque el pentágono con lados rojos y diagonales azules es una 2-coloración de $K_5$ sin triángulos monocromáticos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la función de Möbius de un orden parcial y cómo generaliza la inclusión-exclusión?
   Pista: busca «inversión de Möbius conjuntos parcialmente ordenados».
2. ¿Cómo funciona el direccionamiento abierto en los diccionarios de Python y qué hace cuando la tabla se llena?
   Pista: busca «CPython dict open addressing resize».
3. ¿Qué es el teorema de aproximación de Dirichlet y cómo usa el palomar para aproximar irracionales con fracciones?
   Pista: busca «teorema de aproximación de Dirichlet palomar».
4. ¿Qué demostró Erdős en 1947 sobre las cotas inferiores de $R(k,k)$ y por qué su demostración no construye la coloración?
   Pista: busca «Erdős 1947 Ramsey lower bound probabilistic».
5. ¿Qué son los números de Bell y qué relación tienen con las maneras de particionar una tabla de base de datos?
   Pista: busca «números de Bell particiones de un conjunto».

## Para saber más

### Para saber más

- [Discrete Mathematics: An Open Introduction](https://discrete.openmathbooks.org/dmoi3/sec_advPIE.html) · la sección de inclusión-exclusión del libro abierto de Oscar Levin, con los desarreglos, en inglés
- [Small Ramsey Numbers](https://www.combinatorics.org/ojs/index.php/eljc/article/view/DS1) · la reseña de Stanisław Radziszowski con todas las cotas conocidas, que se actualiza desde 1994, en inglés
- [R(5,5) ≤ 46](https://arxiv.org/abs/2409.15709) · el artículo de Angeltveit y McKay de 2024, en inglés
- [Sucesión A000166 en la OEIS](https://oeis.org/A000166) · los números de desarreglos, en inglés
- [Sucesión A008277 en la OEIS](https://oeis.org/A008277) · el triángulo de los números de Stirling de segunda especie, en inglés
