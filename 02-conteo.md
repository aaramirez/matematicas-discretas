---
titulo: "Conteo: permutaciones y combinaciones"
curso: "Matemáticas discretas"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/matematicas-discretas/02-conteo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Conteo: permutaciones y combinaciones

*¿Cuántas placas puede emitir Ciudad Ejemplo? ¿De cuántas maneras se eligen tres barrios para un plan piloto? Contar sin enumerar uno por uno es el oficio de la combinatoria, y se apoya en pocas reglas: la del producto, la de la suma, la del cociente y una idea más poderosa que todas, encontrar una biyección.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/matematicas-discretas/02-conteo.html.

El material de Computación está en proceso de curado: puede tener errores.

## Las placas de la ciudad: la regla del producto

Las placas de los vehículos de Ciudad Ejemplo tienen tres letras y tres dígitos, como `MVR-207`. La oficina de tránsito quiere saber si le alcanzan para los próximos veinte años. Escribirlas todas en una hoja de cálculo sería absurdo: hay millones. Pero contarlas es fácil si se piensa la placa como una sucesión de seis decisiones: la primera letra (26 opciones), la segunda (26), la tercera (26), el primer dígito (10), el segundo (10) y el tercero (10).

> **Imagínalo así.** Piensa en un menú del día con 3 entradas, 4 platos de fondo y 2 postres. Cada almuerzo es una elección de cada columna, y por cada entrada hay 4 fondos posibles, y por cada par entrada-fondo, 2 postres: $3 \cdot 4 \cdot 2 = 24$ almuerzos distintos. No hace falta escribirlos: las elecciones independientes se multiplican.

La **combinatoria** (*combinatorics*) es la rama de la matemática que cuenta, ordena y construye configuraciones finitas. Su primera herramienta formaliza el menú. Escribimos $|A|$ para el **cardinal** (*cardinality*) de un conjunto finito $A$, su número de elementos, y $A \times B$ para el **producto cartesiano** (*Cartesian product*), el conjunto de los pares $(a, b)$ con $a \in A$ y $b \in B$.

**Teorema 2.1** (regla del producto). Si $A_1, \dots, A_k$ son conjuntos finitos, entonces

$$
|A_1 \times A_2 \times \dots \times A_k| = |A_1| \cdot |A_2| \cdots |A_k|.
$$

**Demostración · [Teorema 2.1](https://aaramirez.github.io/matematicas-discretas/02-conteo.html#c2-producto).** Primero, $|A \times B| = |A| \cdot |B|$ por inducción sobre $|A|$. Si $|A| = 0$, $A \times B$ es vacío. Si $A = A' \cup \{a\}$ con $a \notin A'$, entonces $A \times B$ es la unión disjunta de $A' \times B$ y $\{a\} \times B$; el segundo tiene $|B|$ elementos (uno por cada $b$), y por hipótesis el primero tiene $|A'| \cdot |B|$. En total, $(|A'| + 1)|B| = |A| \cdot |B|$. Para $k$ conjuntos, por inducción sobre $k$, usando que $A_1 \times \dots \times A_k$ se identifica con $(A_1 \times \dots \times A_{k-1}) \times A_k$. $\blacksquare$

∎

Con la regla, el número de placas es

$$
26 \cdot 26 \cdot 26 \cdot 10 \cdot 10 \cdot 10 = 26^3 \cdot 10^3 = 17.576.000.
$$

En la práctica se usa una versión más flexible: si una tarea se hace en $k$ pasos y el paso $i$ tiene $n_i$ opciones **sea cual sea** lo elegido antes, la tarea se hace de $n_1 n_2 \cdots n_k$ maneras. Las opciones pueden cambiar, pero no su número. Si la ciudad prohibiera repetir letras y dígitos dentro de una placa, habría $26 \cdot 25 \cdot 24 \cdot 10 \cdot 9 \cdot 8 = 11.232.000$ placas: la segunda letra tiene 25 opciones, cualesquiera que sean, porque la primera ya no está.

*Diagrama: **La regla del producto en las placas.** Arriba, las seis casillas de una placa, con cuántas opciones tiene cada una: 26 para cada letra y 10 para cada dígito; el producto da 17.576.000. Abajo, la misma regla en pequeño, como un **árbol de decisiones** (*decision tree*): una placa de juguete con una letra entre A, B y C y un dígito entre 0 y 1. Cada camino de la raíz a una hoja es una placa, y hay $3 \cdot 2 = 6$ hojas. A la derecha, la variante sin repetición: la segunda letra tiene 25 opciones porque la primera ya se usó.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/02-conteo.html#02-diagrama-1))

La regla del producto mide el tamaño de todos los espacios de identificadores de la tecnología. Una dirección IPv4 son 32 bits: $2^{32} = 4.294.967.296$ direcciones, y por eso se agotaron. Una dirección IPv6 tiene 128 bits. Un identificador UUID de la versión 4 tiene 122 bits al azar. Una contraseña de 8 caracteres elegidos entre 62 (letras mayúsculas, minúsculas y dígitos) admite $62^8 \approx 2{,}18 \cdot 10^{14}$ valores; con 12 caracteres, $62^{12} \approx 3{,}2 \cdot 10^{21}$. Cada carácter extra multiplica por 62 el trabajo de quien intenta adivinarla.

## La regla de la suma y la del cociente

Supongamos que la oficina de tránsito decide emitir también placas para motos con dos letras y tres dígitos. Una placa es de auto **o** de moto, nunca las dos cosas, y los dos formatos se distinguen por su largo. El total es la suma.

**Teorema 2.2** (regla de la suma). Si $A_1, \dots, A_k$ son conjuntos finitos disjuntos dos a dos, entonces $|A_1 \cup \dots \cup A_k| = |A_1| + \dots + |A_k|$.

Es casi la definición de contar: se cuentan los elementos de cada parte y no hay ninguno contado dos veces. (Formalmente, se demuestra por inducción sobre $k$ a partir del caso de dos conjuntos.) Con los dos formatos habría $26^3 \cdot 10^3 + 26^2 \cdot 10^3 = 17.576.000 + 676.000 = 18.252.000$ placas. Si los conjuntos se solapan, la suma cuenta dos veces lo común y hay que corregir: es la inclusión-exclusión del capítulo siguiente.

La tercera regla sirve cuando se cuenta de más, pero de una manera controlada. Una **función** $f : A \to B$ es **sobreyectiva** (*surjective*) si todo elemento de $B$ es imagen de alguno de $A$.

**Teorema 2.3** (regla del cociente). Si $f : A \to B$ es sobreyectiva y cada $b \in B$ es imagen de exactamente $d$ elementos de $A$, entonces $|B| = |A| / d$.

**Demostración · [Teorema 2.3](https://aaramirez.github.io/matematicas-discretas/02-conteo.html#c2-cociente).** Los conjuntos $f^{-1}(b) = \{a \in A : f(a) = b\}$, para $b \in B$, son disjuntos dos a dos y su unión es $A$. Por la regla de la suma, $|A| = \sum_{b \in B} |f^{-1}(b)| = \sum_{b \in B} d = d \cdot |B|$. $\blacksquare$

∎

**Ejemplo 2.4** (la mesa redonda de los barrios). Los representantes de los ocho barrios se sientan en una mesa redonda. Dos distribuciones son la misma si una es una rotación de la otra (lo que importa es quién tiene a quién a cada lado). Hay $8!$ maneras de sentarlos en sillas numeradas, y cada distribución circular corresponde a exactamente 8 de ellas, una por rotación. Hay $8!/8 = 7! = 5.040$ distribuciones circulares.

*Diagrama: **Las tres reglas básicas.** A la izquierda, la suma: dos conjuntos disjuntos (placas de auto y de moto) y el total, sin nada contado dos veces. En el centro, el producto: una cuadrícula en la que cada fila es una opción del primer paso y cada columna una del segundo, y cada celda es un par. A la derecha, el cociente: las 8 rotaciones de una misma mesa redonda se cuentan como una sola distribución, así que se divide por 8.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/02-conteo.html#02-diagrama-2))

## Permutaciones: con y sin repetición

¿En cuántos órdenes puede un inspector visitar los ocho barrios, uno por día? El primero se elige entre 8, el segundo entre los 7 restantes, y así hasta el último: $8 \cdot 7 \cdots 1 = 8! = 40.320$ órdenes.

**Definición 2.5** (permutaciones). Una **permutación** (*permutation*) de un conjunto de $n$ elementos es una lista ordenada de todos ellos, sin repetir. Una **$k$-permutación** o variación es una lista ordenada de $k$ elementos distintos del conjunto.

**Proposición 2.6** (número de permutaciones). Un conjunto de $n$ elementos tiene $n!$ permutaciones y

$$
P(n, k) = n(n-1)\cdots(n-k+1) = \frac{n!}{(n-k)!}
$$

$k$-permutaciones, para $0 \le k \le n$.

**Demostración · [Proposición 2.6](https://aaramirez.github.io/matematicas-discretas/02-conteo.html#c2-perm).** Por la regla del producto en su forma flexible: el primer lugar tiene $n$ opciones; elegido el primero, el segundo tiene $n - 1$, sea cual sea el primero; …; el lugar $k$ tiene $n - k + 1$. El producto es $n(n-1)\cdots(n-k+1)$, y multiplicando y dividiendo por $(n-k)!$ queda $n!/(n-k)!$. Con $k = n$ se obtiene $n!$, porque $0! = 1$. $\blacksquare$

∎

Si los elementos **se pueden repetir**, cada uno de los $k$ lugares tiene $n$ opciones y hay $n^k$ listas: es el caso de las placas, donde la letra A puede aparecer tres veces. Las listas con repetición también se llaman **$k$-tuplas** (*k-tuples*).

El tercer caso aparece cuando los objetos que se ordenan tienen repetidos **dentro**. ¿Cuántas palabras distintas, con o sin sentido, se forman reordenando las letras de BELLAVISTA? Son 10 letras, pero la L y la A aparecen dos veces cada una.

**Proposición 2.7** (permutaciones con objetos repetidos). El número de órdenes distintos de $n$ objetos, de los cuales $n_1$ son de un tipo, $n_2$ de otro, …, $n_r$ del último ($n_1 + \dots + n_r = n$), y los de un mismo tipo son indistinguibles, es

$$
\binom{n}{n_1, n_2, \dots, n_r} = \frac{n!}{n_1!\, n_2! \cdots n_r!}.
$$

**Demostración · [Proposición 2.7](https://aaramirez.github.io/matematicas-discretas/02-conteo.html#c2-multiconjunto).** Etiquetamos los objetos repetidos para hacerlos distintos ($L_1, L_2, A_1, A_2$, …): hay $n!$ órdenes de los objetos etiquetados. La función que borra las etiquetas manda cada orden etiquetado a uno sin etiquetas, y cada orden sin etiquetas viene de exactamente $n_1! \cdots n_r!$ etiquetados (las maneras de reordenar las etiquetas dentro de cada tipo). Por la regla del cociente, hay $n!/(n_1! \cdots n_r!)$. $\blacksquare$

∎

Para BELLAVISTA: $10!/(2!\,2!) = 3.628.800 / 4 = 907.200$ palabras. El número de la proposición se llama **coeficiente multinomial** (*multinomial coefficient*).

## Combinaciones y el coeficiente binomial

La alcaldía elige 3 de los 8 barrios para un plan piloto de semáforos inteligentes. Aquí el orden no importa: el grupo {Centro, Mirador, La Vega} es el mismo grupo que {La Vega, Centro, Mirador}.

**Definición 2.8** (combinación y coeficiente binomial). Una **combinación** (*combination*) de $k$ elementos de un conjunto de $n$ es un subconjunto de $k$ elementos. Su número se escribe $\binom{n}{k}$ y se lee «$n$ sobre $k$» o «$n$ en $k$»; se llama **coeficiente binomial** (*binomial coefficient*). Se toma $\binom{n}{k} = 0$ si $k < 0$ o $k > n$.

**Teorema 2.9** (fórmula del coeficiente binomial). Para $0 \le k \le n$,

$$
\binom{n}{k} = \frac{n!}{k!\,(n-k)!}.\tag{2.1}
$$

**Demostración · [Teorema 2.9](https://aaramirez.github.io/matematicas-discretas/02-conteo.html#c2-comb).** Sea $A$ el conjunto de las $k$-permutaciones de un conjunto de $n$ elementos y $B$ el de sus subconjuntos de $k$ elementos. La función que manda cada lista ordenada al conjunto de sus elementos es sobreyectiva, y cada subconjunto es la imagen de exactamente $k!$ listas, sus órdenes posibles. Por la regla del cociente, $\binom{n}{k} = P(n,k)/k! = n!/(k!(n-k)!)$. $\blacksquare$

∎

Para el plan piloto hay $\binom{8}{3} = 56$ grupos posibles. Y de la fórmula se sigue la **simetría** $\binom{n}{k} = \binom{n}{n-k}$: elegir los 3 barrios del piloto equivale a elegir los 5 que quedan fuera. Con 8 barrios hay $\binom{8}{2} = 28$ pares posibles; la ciudad tiene 14 avenidas principales, así que exactamente la mitad de los pares de barrios están unidos por una avenida.

*Diagrama: **Las cuatro maneras de elegir $k$ de $n$.** Una tabla de dos por dos: en las filas, si importa el orden; en las columnas, si se puede repetir. En cada celda, la fórmula y el número para elegir $k = 3$ de los $n = 8$ barrios: listas con repetición, $8^3 = 512$; listas sin repetición, $8 \cdot 7 \cdot 6 = 336$; grupos sin repetición, $\binom{8}{3} = 56$; grupos con repetición, $\binom{10}{3} = 120$. Las flechas muestran de dónde sale cada una: se pasa de 336 a 56 dividiendo por los $3! = 6$ órdenes.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/02-conteo.html#02-diagrama-3))

> **Laboratorio interactivo: La calculadora de conteo: elige si importa el orden y si se repite, y mira la fórmula y la lista de casos**
>
> Elige cuántos barrios hay para elegir ($n$) y cuántos se eligen ($k$), y marca si importa el orden y si se puede repetir. La calculadora muestra la fórmula, el número y la lista de los casos, con las iniciales de los barrios. Compara las cuatro celdas con los mismos $n$ y $k$.
>
> Iniciales: C Centro, P Puerto, M Mirador, V La Vega, D El Prado, R San Rafael, E Los Cedros, B Bellavista.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/02-conteo.html#02-lab-1

El coeficiente binomial también cuenta caminos. Supongamos que el centro histórico de Ciudad Ejemplo es un damero de calles: para ir de una esquina a otra que está 4 cuadras al este y 3 al norte por un camino más corto, hay que dar 7 pasos, 4 hacia el este (E) y 3 hacia el norte (N), en algún orden. Cada camino es una palabra como `EENENNE`, y elegir el camino es elegir en qué 3 de los 7 pasos se va al norte: hay $\binom{7}{3} = 35$ caminos. En general, en una cuadrícula de $m$ por $n$ cuadras hay $\binom{m+n}{n}$ caminos más cortos.

> **Laboratorio interactivo: Rutas en la cuadrícula de calles: cuenta los caminos más cortos entre dos esquinas y compara con C(m+n, n)**
>
> Cambia el tamaño del damero. Cada esquina muestra cuántos caminos más cortos llegan a ella: la suma de los que llegan desde el oeste y desde el sur. Toca una cuadra para cerrarla por obras y mira cómo cambia el conteo; «Otra ruta» dibuja una ruta al azar y escribe su palabra de E y N.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/02-conteo.html#02-lab-2

## Estrellas y barras: repartir objetos iguales

La empresa de transporte recibe 10 buses nuevos, todos iguales, y los reparte entre los 8 barrios; un barrio puede no recibir ninguno. ¿De cuántas maneras? Lo que importa es cuántos recibe cada barrio, no cuáles, porque los buses son indistinguibles. Un reparto es una solución de

$$
x_1 + x_2 + \dots + x_8 = 10, \qquad x_i \in \mathbb{N}.
$$

El truco es una biyección con algo que ya sabemos contar. Pongamos los 10 buses en fila, como estrellas, y separemos los barrios con 7 barras: lo que queda antes de la primera barra es del Centro, lo que queda entre la primera y la segunda es de Puerto, y así. La fila `★★|★||★★★|…` dice «2 al primero, 1 al segundo, 0 al tercero, 3 al cuarto…».

**Teorema 2.10** (estrellas y barras). El número de soluciones de $x_1 + \dots + x_k = n$ con $x_i \in \mathbb{N}$ es

$$
\binom{n + k - 1}{k - 1}.
$$

**Demostración · [Teorema 2.10](https://aaramirez.github.io/matematicas-discretas/02-conteo.html#c2-estrellas).** A cada solución le asignamos la palabra de $n + k - 1$ símbolos formada por $x_1$ estrellas, una barra, $x_2$ estrellas, una barra, …, una barra y $x_k$ estrellas: tiene $n$ estrellas y $k - 1$ barras. Recíprocamente, cada palabra con $n$ estrellas y $k - 1$ barras define una solución: $x_i$ es el número de estrellas entre la barra $i-1$ y la barra $i$ (con barras imaginarias al principio y al final). Las dos asignaciones son inversas, así que es una **biyección** (*bijection*). Una palabra así queda determinada por las $k - 1$ posiciones de las barras entre las $n + k - 1$, y hay $\binom{n+k-1}{k-1}$ maneras de elegirlas. $\blacksquare$

∎

Para los buses: $\binom{17}{7} = 19.448$ repartos. Si cada barrio debe recibir al menos uno, se le da uno a cada barrio de entrada y se reparten los 2 restantes: $\binom{2 + 7}{7} = 36$ repartos.

*Diagrama: **Estrellas y barras.** Arriba, un reparto de 7 buses entre 4 barrios (Centro, Puerto, Mirador y La Vega): 2, 1, 0 y 4. En el medio, la misma información como una fila de 7 estrellas y 3 barras; las dos barras seguidas dicen que Mirador no recibe ninguno. Abajo, la cuenta: una fila de 10 símbolos queda definida por dónde van las 3 barras, así que hay $\binom{10}{3} = 120$ repartos. Cambiar de reparto es mover las barras.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/02-conteo.html#02-diagrama-4))

El mismo número cuenta las **combinaciones con repetición** (*combinations with repetition*), o multiconjuntos: elegir $k$ objetos de $n$ tipos, sin orden y pudiendo repetir el tipo, equivale a decir cuántos se toman de cada tipo, $x_1 + \dots + x_n = k$, y hay $\binom{n + k - 1}{k}$ maneras. Por ejemplo, al lanzar tres dados iguales hay $\binom{6 + 3 - 1}{3} = 56$ resultados distinguibles, no $6^3 = 216$.

## El triángulo de Pascal y el teorema del binomio

Si se escriben los coeficientes binomiales en filas, $\binom{0}{0}$ arriba, luego $\binom{1}{0}, \binom{1}{1}$, luego $\binom{2}{0}, \binom{2}{1}, \binom{2}{2}$, y así, cada número es la suma de los dos que tiene encima. Esa tabla se llama **triángulo de Pascal** (*Pascal's triangle*) por el *Tratado del triángulo aritmético* de Blaise Pascal (1654), aunque se conocía siglos antes en la India, en Persia y en China, donde Yang Hui lo publicó en 1261.

**Teorema 2.11** (identidad de Pascal). Para $n \ge 1$ y todo entero $k$, $\displaystyle \binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}$.

**Demostración · [Teorema 2.11](https://aaramirez.github.io/matematicas-discretas/02-conteo.html#c2-pascal).** Contamos de dos maneras los subconjuntos de $k$ elementos de $\{1, \dots, n\}$. Por definición, son $\binom{n}{k}$. Por otro lado, se separan en dos clases disjuntas: los que contienen a $n$, que se forman eligiendo los otros $k - 1$ elementos entre $\{1, \dots, n-1\}$, y son $\binom{n-1}{k-1}$; y los que no contienen a $n$, que son subconjuntos de $k$ elementos de $\{1, \dots, n-1\}$, y son $\binom{n-1}{k}$. Por la regla de la suma, las dos cuentas coinciden. $\blacksquare$

∎

*Diagrama: **El triángulo de Pascal, filas 0 a 7.** Cada número es la suma de los dos de arriba; en morado, $\binom{5}{2} = 10 = 4 + 6$. A la derecha de cada fila, su suma: 1, 2, 4, 8…, las potencias de 2. Abajo, la fila 4 leída como los coeficientes de $(x + y)^4 = x^4 + 4x^3y + 6x^2y^2 + 4xy^3 + y^4$.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/02-conteo.html#02-diagrama-5))

**Teorema 2.12** (teorema del binomio). Para todo $n \in \mathbb{N}$ y todos $x, y$ (números, o elementos de cualquier anillo conmutativo),

$$
(x + y)^n = \sum_{k=0}^{n} \binom{n}{k} x^{n-k} y^k.\tag{2.2}
$$

**Demostración · [Teorema 2.12](https://aaramirez.github.io/matematicas-discretas/02-conteo.html#c2-binomio).** Al desarrollar el producto $(x+y)(x+y)\cdots(x+y)$ de $n$ factores se elige, en cada factor, $x$ o $y$, y se multiplican las elecciones: hay $2^n$ productos. Un producto vale $x^{n-k}y^k$ exactamente cuando se eligió $y$ en $k$ factores, y hay $\binom{n}{k}$ maneras de elegir esos $k$ factores entre los $n$. Agrupando los términos iguales queda [(2.2)](https://aaramirez.github.io/matematicas-discretas/02-conteo.html#eq:c2-binomio). $\blacksquare$

∎

Dos consecuencias inmediatas: con $x = y = 1$, $\sum_k \binom{n}{k} = 2^n$ (la suma de cada fila); con $x = 1$, $y = -1$ y $n \ge 1$, $\sum_k (-1)^k \binom{n}{k} = 0$: en cada fila, los de lugar par suman lo mismo que los de lugar impar. Esta segunda identidad es la que hace funcionar la inclusión-exclusión del capítulo 3.

El triángulo esconde dibujos. Si se pintan los números impares, aparece el **triángulo de Sierpinski**, el fractal que el matemático polaco Wacław Sierpiński describió en 1915. La razón es un resultado de Édouard Lucas (1878), que en su caso más simple se demuestra con el teorema del binomio.

**Proposición 2.13** (Lucas, módulo 2). $\binom{n}{k}$ es impar si y solo si cada bit que vale 1 en la escritura binaria de $k$ también vale 1 en la de $n$. En consecuencia, la fila $n$ tiene $2^{s(n)}$ números impares, donde $s(n)$ es la cantidad de unos de $n$ en binario.

**Demostración · [Proposición 2.13](https://aaramirez.github.io/matematicas-discretas/02-conteo.html#c2-lucas).** Trabajamos con polinomios con coeficientes módulo 2. Por el teorema del binomio, $(1+x)^2 = 1 + 2x + x^2 \equiv 1 + x^2$, y aplicándolo repetidamente, $(1+x)^{2^j} \equiv 1 + x^{2^j}$. Si $n = 2^{j_1} + \dots + 2^{j_s}$ con exponentes distintos, entonces

$$
(1+x)^n = \prod_{i=1}^{s} (1+x)^{2^{j_i}} \equiv \prod_{i=1}^{s} \big(1 + x^{2^{j_i}}\big).
$$

Al desarrollar el último producto, cada término es $x^k$ con $k$ igual a la suma de una parte de las potencias $2^{j_i}$, y cada $k$ así aparece una sola vez (la escritura binaria es única). Comparando con $(1+x)^n = \sum_k \binom{n}{k} x^k$, el coeficiente $\binom{n}{k}$ es impar exactamente cuando los unos de $k$ están entre los de $n$, y hay $2^s$ subconjuntos de las $s$ potencias. $\blacksquare$

∎

> **Laboratorio interactivo: El triángulo de Pascal que se colorea: marca los impares y aparece el triángulo de Sierpinski**
>
> Mueve el número de filas y elige el módulo: con 2 se pintan los impares; con 3, 5 o 7, se colorea según el resto de dividir por ese número. Toca una fila para ver cuántos números no son múltiplos del módulo y compara, con módulo 2, con la fórmula $2^{s(n)}$.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/02-conteo.html#02-lab-3

## Demostraciones combinatorias: contar lo mismo de dos maneras

La demostración de la identidad de Pascal no hizo ninguna cuenta: contó un mismo conjunto de dos maneras y concluyó que los dos resultados son iguales. Es una **demostración por doble conteo** (*double counting*). Su prima es la **demostración biyectiva** (*bijective proof*): para ver que dos conjuntos tienen el mismo tamaño, se construye una biyección entre ellos, como la de estrellas y barras o la de los caminos y las palabras de E y N. Las dos son más que trucos: explican **por qué** vale una identidad, cosa que una manipulación algebraica rara vez hace.

**Proposición 2.14** (comité con presidente). Para $1 \le k \le n$, $\displaystyle k\binom{n}{k} = n\binom{n-1}{k-1}$.

**Demostración · [Proposición 2.14](https://aaramirez.github.io/matematicas-discretas/02-conteo.html#c2-presidente).** Contamos las maneras de formar, entre $n$ vecinos, un comité de $k$ personas con una de ellas como presidente. Primera manera: se elige el comité, $\binom{n}{k}$, y dentro de él al presidente, $k$. Segunda manera: se elige primero al presidente, $n$, y después a los otros $k - 1$ miembros entre los $n - 1$ restantes, $\binom{n-1}{k-1}$. $\blacksquare$

∎

**Teorema 2.15** (identidad de Vandermonde). Para $m, n, k \in \mathbb{N}$,

$$
\binom{m+n}{k} = \sum_{j=0}^{k} \binom{m}{j}\binom{n}{k-j}.
$$

**Demostración · [Teorema 2.15](https://aaramirez.github.io/matematicas-discretas/02-conteo.html#c2-vandermonde).** Una comisión de $k$ personas se elige entre $m$ vecinos del Centro y $n$ de Puerto. Contada de una vez, son $\binom{m+n}{k}$. Clasificada según cuántos miembros son del Centro, digamos $j$, la comisión se arma eligiendo $j$ del Centro y $k - j$ de Puerto, de $\binom{m}{j}\binom{n}{k-j}$ maneras. Las clases para $j = 0, \dots, k$ son disjuntas y cubren todas las comisiones; por la regla de la suma, la cuenta total es la suma. $\blacksquare$

∎

Con $m = n = k$ y la simetría, Vandermonde da $\sum_{j} \binom{n}{j}^2 = \binom{2n}{n}$: la suma de los cuadrados de una fila del triángulo es el número central de la fila del doble. Para la fila 4: $1 + 16 + 36 + 16 + 1 = 70 = \binom{8}{4}$.

### Práctica (en la terminal): Contar con itertools y comprobar con las fórmulas

Vas a generar con el módulo `itertools` de Python las cuatro maneras de elegir 3 de los 8 barrios, a contarlas y a compararlas con las fórmulas, y a verificar las identidades del capítulo. Entra a la carpeta `discretas` y activa el entorno, como en el capítulo 1.

1. Guarda este programa como `conteo.py`:

```
"""Las cuatro maneras de elegir k de n, generadas con itertools y contadas con fórmulas.

Uso: python conteo.py
"""
from itertools import product, permutations, combinations, combinations_with_replacement
from math import comb, perm, factorial

barrios = "CPMVDREB"          # Centro, Puerto, Mirador, La Vega, El Prado, San Rafael, Los Cedros, Bellavista
n, k = len(barrios), 3

casos = {
    "orden, con repetición  n^k": (list(product(barrios, repeat=k)), n**k),
    "orden, sin repetición  P(n,k)": (list(permutations(barrios, k)), perm(n, k)),
    "grupo, sin repetición  C(n,k)": (list(combinations(barrios, k)), comb(n, k)),
    "grupo, con repetición  C(n+k-1,k)": (list(combinations_with_replacement(barrios, k)), comb(n + k - 1, k)),
}
for nombre, (lista, formula) in casos.items():
    muestra = " ".join("".join(t) for t in lista[:6])
    print(f"{nombre:36} {len(lista):>4} = {formula:<4} ej.: {muestra} ...")

print("Placas:", 26**3 * 10**3, " sin repetir:", perm(26, 3) * perm(10, 3))
print("BELLAVISTA:", factorial(10) // (factorial(2) * factorial(2)), "=",
      len(set(permutations("BELLAVISTA"))), "(contadas una por una)")
print("Buses:", comb(17, 7), " con al menos uno por barrio:", comb(9, 7))
fila4 = [comb(4, j) for j in range(5)]
print("Fila 4:", fila4, " suma de cuadrados:", sum(c * c for c in fila4), "= C(8,4) =", comb(8, 4))
```

2. Córrelo:

```
# Windows
python conteo.py

# macOS y Linux
python3 conteo.py
```

**Qué observar:** las cuatro listas tienen 512, 336, 56 y 120 elementos, lo mismo que dan las fórmulas de la tabla. En las muestras se ve la diferencia: `CCC` aparece solo con repetición, y `CPM` y `CMP` son dos casos distintos en las listas con orden, pero uno solo en los grupos. Para BELLAVISTA, Python genera las $10! = 3.628.800$ permutaciones de las letras y, al quitar las repetidas con `set`, quedan 907.200, como dice la fórmula (esa línea tarda un poco más que las otras: es contar enumerando, justo lo que la fórmula evita).

### Práctica (en la terminal): Sierpinski en la terminal y el binomio con SymPy

Vas a dibujar con caracteres las primeras 32 filas del triángulo de Pascal módulo 2 y a desarrollar un binomio con SymPy. En la carpeta `discretas`, con el entorno activo:

1. Guarda este programa como `pascal.py`:

```
"""El triángulo de Pascal módulo 2 (Sierpinski) y el teorema del binomio.

Uso: python pascal.py
"""
from math import comb
from sympy import symbols, expand

FILAS = 32
for n in range(FILAS):
    linea = " ".join("#" if comb(n, k) % 2 else "." for k in range(n + 1))
    print(" " * (FILAS - n) + linea)

# Lucas: la fila n tiene 2^(unos de n) impares
for n in (5, 6, 7, 8, 31):
    impares = sum(comb(n, k) % 2 for k in range(n + 1))
    unos = bin(n).count("1")
    print(f"fila {n:>2} = {bin(n)[2:]:>5} en binario: {impares:>2} impares, 2^{unos} = {2**unos}")

x, y = symbols("x y")
print("(x + y)^5 =", expand((x + y) ** 5))
```

2. Córrelo con `python pascal.py` (en Windows) o `python3 pascal.py` (en macOS y Linux). Si las líneas se cortan, agranda la ventana de la terminal.

**Qué observar:** los `#` forman triángulos dentro de triángulos: las filas 0 a 31 son tres copias de las filas 0 a 15, que a su vez son tres copias de las 0 a 7. Las filas de la forma $2^j - 1$, como la 7 y la 31, son todas de `#`, porque todos sus bits son 1; la fila 8 (`1000`) tiene solo 2 impares, los extremos. SymPy escribe $(x+y)^5$ con los coeficientes 1, 5, 10, 10, 5, 1 de la fila 5.

> **Un caso real.** Las loterías de números son el ejemplo público más claro del coeficiente binomial. En una lotería del tipo «6 de 49», como la Lotto 6/49 de Canadá, el jugador elige 6 números entre 1 y 49 sin orden, y hay $\binom{49}{6} = 13.983.816$ combinaciones: con un boleto, la probabilidad de acertar los seis es de una en casi catorce millones. En 1992 un grupo de inversionistas australianos intentó comprar todas las combinaciones de la lotería de Virginia, en Estados Unidos, que era un «6 de 44» con $\binom{44}{6} = 7.059.052$ combinaciones a un dólar cada una, cuando el premio acumulado superaba los 27 millones de dólares. Alcanzaron a comprar unos cinco millones de boletos antes del sorteo, y ganaron. Después de ese caso, muchas loterías cambiaron sus reglas para impedir compras masivas.

> **En la práctica.** **Contar antes de probar.** Antes de escribir un programa que prueba todos los casos (todos los subconjuntos de barrios, todas las rutas, todas las contraseñas), un ingeniero cuenta cuántos son. Los 256 subconjuntos de 8 barrios se recorren en un instante; los $2^{40} \approx 1{,}1$ billones de subconjuntos de 40 elementos, no. Las bibliotecas estándar traen las herramientas: `itertools` y `math.comb` en Python, `std::next_permutation` en C++, y los sistemas de álgebra como SymPy o Mathematica cuentan con fórmulas cerradas. La complejidad de los algoritmos que recorren estos espacios se estudia en [Algoritmos](https://aaramirez.github.io/algoritmos/temario.html).

## Ejercicios

**Ejercicio 2.1** ★☆☆. ¿Cuántas placas de Ciudad Ejemplo tienen al menos una letra repetida o al menos un dígito repetido?

**Pista.** Cuenta el complemento: las placas sin ninguna repetición.

**Solución.** $17.576.000 - 11.232.000 = 6.344.000$.

**Ejercicio 2.2** ★☆☆. ¿De cuántas maneras se eligen un barrio para la nueva estación de bomberos y otros dos, distintos de él, para dos bases de ambulancias iguales?

**Pista.** Primero la estación de bomberos, después el par de bases, sin orden.

**Solución.** $8 \cdot \binom{7}{2} = 8 \cdot 21 = 168$.

**Ejercicio 2.3** ★★☆. ¿Cuántas soluciones tiene $x_1 + x_2 + x_3 + x_4 = 12$ con $x_i \ge 2$ enteros?

**Pista.** Cambia $y_i = x_i - 2$.

**Solución.** $y_1 + \dots + y_4 = 4$ con $y_i \ge 0$: $\binom{4 + 3}{3} = 35$.

**Ejercicio 2.4** ★★☆. Demuestra con un doble conteo que $\sum_{k=0}^{n} k\binom{n}{k} = n\,2^{n-1}$.

**Pista.** Cuenta los pares (comité, presidente) entre $n$ personas, con comités de cualquier tamaño.

**Solución.** Eligiendo primero el comité de tamaño $k$ y luego su presidente: $\sum_k k\binom{n}{k}$. Eligiendo primero al presidente ($n$) y luego cualquier subconjunto de los otros $n-1$ como resto del comité: $n\,2^{n-1}$.

**Ejercicio 2.5** ★★★. Demuestra la identidad del palo de hockey: $\sum_{i=k}^{n} \binom{i}{k} = \binom{n+1}{k+1}$.

**Pista.** Clasifica los subconjuntos de $k+1$ elementos de $\{1, \dots, n+1\}$ según su elemento más grande.

**Solución.** Si el mayor elemento es $i + 1$, los otros $k$ se eligen entre $\{1, \dots, i\}$: $\binom{i}{k}$ maneras, con $i$ entre $k$ y $n$. Sumando sobre todas las clases se obtienen todos los subconjuntos de $k+1$ elementos de $\{1, \dots, n+1\}$.

## La idea clave

Para contar sin enumerar hay tres reglas: las elecciones sucesivas se multiplican, los casos disjuntos se suman y lo que se cuenta repetido un número fijo de veces se divide. De ellas salen las cuatro maneras de elegir $k$ de $n$: $n^k$, $n!/(n-k)!$, $\binom{n}{k}$ y $\binom{n+k-1}{k}$, según importe el orden y se pueda repetir. Los coeficientes binomiales forman el triángulo de Pascal, son los coeficientes de $(x+y)^n$ y cuentan caminos en una cuadrícula y repartos con estrellas y barras. Las mejores demostraciones de este capítulo no hacen cuentas: cuentan lo mismo de dos maneras o ponen en correspondencia dos conjuntos. Contar es encontrar una biyección con algo que ya se sabe contar.

## Pruébate

### Pruébate

- **¿Cuántas placas hay y por qué se multiplica?**
  Respuesta: $26^3 \cdot 10^3 = 17.576.000$: la placa es una sucesión de seis elecciones independientes, y por la regla del producto el número de sucesiones es el producto del número de opciones.
- **¿Qué diferencia hay entre $P(8,3)$ y $\binom{8}{3}$?**
  Respuesta: $P(8,3) = 336$ cuenta listas ordenadas de 3 barrios distintos; $\binom{8}{3} = 56$ cuenta grupos sin orden. Cada grupo corresponde a $3! = 6$ listas.
- **¿Cuántos caminos más cortos hay en un damero de 4 por 3 cuadras?**
  Respuesta: $\binom{7}{3} = 35$: cada camino es una palabra de 4 letras E y 3 letras N.
- **¿Cuántas maneras hay de repartir 5 buses iguales entre 3 barrios?**
  Respuesta: $\binom{5 + 2}{2} = 21$, por estrellas y barras.
- **¿Por qué cada fila del triángulo de Pascal suma una potencia de 2?**
  Respuesta: Porque la fila $n$ cuenta los subconjuntos de un conjunto de $n$ elementos según su tamaño, y en total hay $2^n$ subconjuntos; también sale del binomio con $x = y = 1$.
- **¿Qué es una demostración por doble conteo?**
  Respuesta: Contar un mismo conjunto de dos maneras distintas; como el conjunto es el mismo, las dos expresiones son iguales.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice la fórmula de Stirling y qué tan buena es para aproximar $n!$?
   Pista: busca «fórmula de Stirling error relativo».
2. ¿Cuántas direcciones tiene IPv6 y por qué se usa la notación hexadecimal para escribirlas?
   Pista: busca «IPv6 128 bits notación».
3. ¿Qué cuentan los números de Catalan en una cuadrícula y qué relación tienen con los caminos que no cruzan la diagonal?
   Pista: busca «caminos de Dyck números de Catalan».
4. ¿Qué es el teorema de Lucas para un primo $p$ cualquiera y qué dibujo aparece en el triángulo de Pascal módulo 3?
   Pista: busca «teorema de Lucas coeficientes binomiales módulo p».
5. ¿Qué es la entropía de una contraseña y cómo se mide en bits?
   Pista: busca «entropía de contraseñas bits NIST».

## Para saber más

### Para saber más

- [Discrete Mathematics: An Open Introduction](https://discrete.openmathbooks.org/dmoi3/ch_counting.html) · el capítulo de conteo del libro abierto de Oscar Levin, con estrellas y barras y demostraciones combinatorias, en inglés
- [Mathematics for Computer Science](https://courses.csail.mit.edu/6.042/spring18/mcs.pdf) · el libro del MIT, con un capítulo sobre las reglas de conteo y el doble conteo, en inglés
- [itertools](https://docs.python.org/es/3/library/itertools.html) · la documentación del módulo de Python de las prácticas, en español
- [Sucesión A001316 en la OEIS](https://oeis.org/A001316) · el número de impares en cada fila del triángulo de Pascal, 2^{s(n)}, en inglés
- [Combinatorial proof](https://en.wikipedia.org/wiki/Combinatorial_proof) · el artículo de Wikipedia sobre las demostraciones por doble conteo y por biyección, con ejemplos y la referencia al libro de Benjamin y Quinn, en inglés
