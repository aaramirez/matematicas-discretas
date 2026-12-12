---
titulo: "Árboles y árboles generadores"
curso: "Matemáticas discretas"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/matematicas-discretas/10-arboles.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Árboles y árboles generadores

*Fibra Ejemplo quiere unir los ocho barrios de la ciudad con la menor cantidad de fibra posible. La respuesta es un árbol: el grafo conexo más austero que existe. Este capítulo demuestra las cinco caras de un árbol, encuentra la red de 19 km, cuenta los árboles posibles con la fórmula de Cayley y los vuelve a contar con un determinante.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/matematicas-discretas/10-arboles.html.

El material de Computación está en proceso de curado: puede tener errores.

## Cinco definiciones equivalentes de árbol, demostradas

Fibra Ejemplo, el operador que da internet en Ciudad Ejemplo, va a tender fibra óptica por debajo de las avenidas para unir sus ocho barrios. No necesita fibra en las 14 avenidas: le basta que la señal pueda llegar de cualquier barrio a cualquier otro. Tampoco quiere fibra de más: si hay dos rutas entre dos barrios, una sobra. Lo que busca es un conjunto de avenidas que conecte todo **sin formar ningún ciclo**.

> **Imagínalo así.** Piensa en un árbol genealógico de una sola línea de antepasados, o en las ramas de un árbol de verdad: desde el tronco se llega a cada hoja por un único recorrido, y no hay dos ramas que se vuelvan a juntar. Si cortas una rama, todo lo que cuelga de ella queda separado; si atas dos ramas con una cuerda, se forma un lazo cerrado.

**Definición 10.1** (árbol y bosque). Un **árbol** (*tree*) es un grafo conexo y sin ciclos, también llamado **acíclico** (*acyclic*). Un **bosque** (*forest*) es un grafo sin ciclos: cada una de sus componentes conexas es un árbol. En un árbol, una **hoja** (*leaf*) es un vértice de grado 1.

La Línea 1 del metro, como grafo con sus cinco estaciones, es un árbol: un camino. La ciudad completa no lo es, porque tiene ciclos como el triángulo C–M–V. Antes del teorema principal, dos lemas sobre hojas.

**Lema 10.2**. Todo árbol con $n\ge2$ vértices tiene al menos dos hojas, y si se le quita una hoja, lo que queda es un árbol con $n-1$ vértices.

**Demostración · [Lema 10.2](https://aaramirez.github.io/matematicas-discretas/10-arboles.html#c10-hojas).** Toma un camino $u_0u_1\dots u_k$ de largo máximo; como hay al menos una arista, $k\ge1$. Si $u_0$ tuviera un vecino distinto de $u_1$, ese vecino estaría en el camino (si no, el camino se alargaría) y se formaría un ciclo. Entonces $\deg(u_0)=1$, y lo mismo vale para $u_k$: son dos hojas distintas. Si se quita una hoja $v$, el resto sigue sin ciclos, y sigue conexo: un camino entre dos vértices distintos de $v$ no pasa por $v$, porque un vértice interior de un camino tiene grado al menos 2.

∎

**Teorema 10.3** (cinco caras de un árbol). Para un grafo simple $T$ con $n$ vértices, son equivalentes:

1. $T$ es conexo y no tiene ciclos.
2. $T$ es conexo y tiene $n-1$ aristas.
3. $T$ no tiene ciclos y tiene $n-1$ aristas.
4. Entre cada par de vértices de $T$ hay un único camino.
5. $T$ es conexo y cada arista es un **puente** (*bridge*): al quitarla, $T$ deja de ser conexo.

**Demostración · [Teorema 10.3](https://aaramirez.github.io/matematicas-discretas/10-arboles.html#c10-equivalencias).** **Idea:** la definición (1) se conecta con las otras por cuatro caminos cortos: contar hojas, contar componentes, y una cadena (1) ⇒ (4) ⇒ (5) ⇒ (1).

**(1) ⇒ (2) y (3).** Hay que ver que un árbol tiene $n-1$ aristas. Por inducción en $n$: con $n=1$ no hay aristas. Si $n\ge2$, quita una hoja con su arista; por el lema queda un árbol con $n-1$ vértices, que por hipótesis tiene $n-2$ aristas. Con la hoja, $n-1$.

**(2) ⇒ (1).** Mientras $T$ tenga un ciclo, quita una arista del ciclo: el grafo sigue conexo, porque cualquier camino que usaba esa arista puede dar la vuelta por el resto del ciclo. Cuando no quedan ciclos, lo que queda es un árbol con los mismos $n$ vértices y, por lo anterior, $n-1$ aristas. Como $T$ ya tenía $n-1$, no se quitó ninguna: $T$ no tenía ciclos.

**(3) ⇒ (1).** Sean $T_1,\dots,T_c$ las componentes de $T$, con $n_1,\dots,n_c$ vértices. Cada una es conexa y sin ciclos, es decir, un árbol, y tiene $n_i-1$ aristas. Sumando: $n-1=\sum_i(n_i-1)=n-c$, así que $c=1$ y $T$ es conexo.

**(1) ⇒ (4).** Hay al menos un camino porque $T$ es conexo. Supón que hay dos caminos distintos $P$ y $Q$ de $u$ a $v$. Recorriéndolos desde $u$, sea $x$ el último vértice antes de que se separen, y sea $y$ el primer vértice de $P$ después de $x$ que también está en $Q$ (existe, porque los dos terminan en $v$). Los tramos de $P$ y de $Q$ entre $x$ e $y$ no comparten vértices interiores, y juntos forman un ciclo. Contradicción.

**(4) ⇒ (5).** $T$ es conexo porque hay caminos. Si al quitar una arista $xy$ el grafo siguiera conexo, habría un camino de $x$ a $y$ que no usa $xy$; junto con el camino formado por la arista $xy$, serían dos caminos distintos de $x$ a $y$.

**(5) ⇒ (1).** Si $T$ tuviera un ciclo, quitar una arista del ciclo no lo desconectaría (el argumento de (2) ⇒ (1)), y esa arista no sería un puente.

∎

*Diagrama: **El mapa de la demostración.** La definición (a), conexo y sin ciclos, está en el centro. Las flechas de ida y vuelta con (b) y (c) se prueban contando: hojas en un sentido y componentes en el otro. La cadena morada, (a) ⇒ (d) ⇒ (e) ⇒ (a), cierra el círculo con caminos y puentes. A la derecha, un árbol con 6 vértices y 5 aristas: cumple las cinco a la vez.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/10-arboles.html#10-diagrama-1))

La forma (2) se usa para contar: si una red conecta $n$ sitios con exactamente $n-1$ enlaces, no tiene redundancia. La forma (5) se usa para diseñar: en un árbol, **cada enlace es un punto único de falla**. Por eso Fibra Ejemplo no deja su red troncal en forma de árbol: agrega enlaces de respaldo, a sabiendas de que forman ciclos. Y la forma (4) es la que usan los sistemas de archivos: hay una única ruta de la carpeta raíz a cada archivo.

## Árboles con raíz, binarios y de decisión

En computación, la mayoría de los árboles tienen un vértice distinguido desde el que todo cuelga.

**Definición 10.4** (árbol con raíz). Un **árbol con raíz** (*rooted tree*) es un árbol con un vértice elegido, la **raíz** (*root*). El **nivel** o **profundidad** (*depth*) de un vértice es su distancia a la raíz, y la **altura** (*height*) del árbol, el mayor nivel. Si $uv$ es una arista y $u$ está más cerca de la raíz, $u$ es el **padre** (*parent*) de $v$ y $v$, un **hijo** (*child*) de $u$. Un vértice sin hijos es una hoja; los demás son **internos** (*internal*). Un árbol es **binario** (*binary*) si cada vértice tiene a lo sumo dos hijos, y **binario completo** o **lleno** (*full binary tree*) si cada vértice interno tiene exactamente dos.

Por la unicidad del camino, cada vértice distinto de la raíz tiene un único padre: el siguiente vértice en el camino hacia la raíz. Los árboles con raíz están en todas partes: el árbol de carpetas de un disco, el **DOM** (*Document Object Model*, modelo de objetos del documento) con que el navegador representa una página web, el **árbol de sintaxis abstracta** (*abstract syntax tree*) que construye un compilador al leer un programa, los árboles B de los índices de una base de datos (en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html)).

**Proposición 10.5**. 1. Un árbol binario lleno con $i$ vértices internos tiene $i+1$ hojas y $2i+1$ vértices.
2. Un árbol binario de altura $h$ tiene a lo sumo $2^h$ hojas.

**Demostración · [Proposición 10.5](https://aaramirez.github.io/matematicas-discretas/10-arboles.html#c10-binario)**

1. Cada vértice interno tiene exactamente dos hijos y cada vértice salvo la raíz es hijo de exactamente uno: hay $2i$ hijos y, sumando la raíz, $2i+1$ vértices. Las hojas son los que no son internos: $2i+1-i=i+1$.
2. Por inducción en $h$. Con $h=0$, el árbol es solo la raíz: una hoja. Si $h\ge1$, la raíz tiene uno o dos hijos, y cada uno es la raíz de un subárbol binario de altura a lo sumo $h-1$, con a lo sumo $2^{h-1}$ hojas. En total, a lo sumo $2\cdot2^{h-1}=2^h$.

∎

La segunda parte tiene una consecuencia famosa. Un algoritmo que ordena una lista solo comparando elementos de a dos se puede ver como un **árbol de decisión** (*decision tree*): cada vértice interno es una pregunta «¿$a<b$?», cada rama una respuesta y cada hoja un orden final. Como el algoritmo tiene que distinguir los $n!$ órdenes posibles de la entrada, el árbol necesita al menos $n!$ hojas, y su altura, que es el número de comparaciones en el peor caso, cumple $2^h\ge n!$, es decir,

$$
h\ \ge\ \log_2 n!\ \ge\ \log_2\Big(\frac{n}{2}\Big)^{n/2}=\frac{n}{2}\log_2\frac{n}{2}.\tag{10.1}
$$

La desigualdad del medio sale de que la mitad de los factores de $n!$ son al menos $n/2$. Conclusión: **ningún algoritmo de ordenamiento por comparaciones puede hacer menos de unas $\tfrac{n}{2}\log_2\tfrac{n}{2}$ comparaciones en el peor caso**. Mergesort y heapsort alcanzan ese orden de magnitud; cómo lo hacen está en [Algoritmos](https://aaramirez.github.io/algoritmos/temario.html).

*Diagrama: **Árboles con raíz.** A la izquierda, un árbol con raíz $r$, sus niveles, un padre con sus hijos y las hojas en verde. A la derecha, el árbol de decisión que ordena tres elementos: cada recuadro morado es una comparación, con la rama «sí» y la rama «no», y cada hoja verde es uno de los $3!=6$ órdenes posibles. Como 6 hojas no caben en un árbol binario de altura 2 (a lo sumo 4), el peor caso necesita 3 comparaciones.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/10-arboles.html#10-diagrama-2))

## Árboles generadores: la red de fibra mínima que une la ciudad

**Definición 10.6** (árbol generador). Un **árbol generador** (*spanning tree*) de un grafo conexo $G$ es un subgrafo que es un árbol y contiene **todos** los vértices de $G$. Si $G$ tiene pesos, un **árbol generador mínimo** (*minimum spanning tree*, MST) es uno de peso total mínimo.

Todo grafo conexo tiene un árbol generador: mientras haya un ciclo, se quita una de sus aristas, que no desconecta nada, como en la demostración de (2) ⇒ (1). Lo que queda es conexo, sin ciclos y con todos los vértices. Por el teorema, cualquier árbol generador de la ciudad tiene exactamente 7 avenidas. La pregunta de Fibra Ejemplo es cuáles 7 suman menos kilómetros.

La herramienta para responderla es un **corte** (*cut*): una partición de los vértices en dos grupos, $S$ y $V\setminus S$. Las aristas que **cruzan el corte** tienen un extremo en cada grupo. Toda red que conecte la ciudad tiene que usar al menos una arista que cruce cada corte, porque si no, los dos grupos quedarían separados.

**Teorema 10.7** (propiedad del corte). Sea $G$ conexo con pesos, sea $(S,V\setminus S)$ un corte y sea $e$ una arista de peso mínimo entre las que cruzan el corte. Entonces existe un árbol generador mínimo que contiene a $e$. Si $e$ es la única de peso mínimo en el corte, todo árbol generador mínimo la contiene.

**Demostración · [Teorema 10.7](https://aaramirez.github.io/matematicas-discretas/10-arboles.html#c10-corte).** **Idea:** un intercambio. Si un árbol mínimo no usa $e$, se cambia por $e$ la arista que cruza el corte en su lugar, y el peso no sube.

Sea $T$ un árbol generador mínimo y supón que $e=uv$ no está en $T$, con $u\in S$ y $v\notin S$. Por la forma (4), en $T$ hay un único camino de $u$ a $v$. Ese camino empieza en $S$ y termina fuera, así que alguna arista $f$ del camino cruza el corte. Sea $T'=T-f+e$. Al quitar $f$, $T$ se parte en dos pedazos, uno con $u$ y otro con $v$ (porque $f$ estaba en su único camino), y $e$ los vuelve a unir: $T'$ es conexo, tiene $n-1$ aristas y, por la forma (2), es un árbol generador. Su peso es $w(T)-w(f)+w(e)\le w(T)$, porque $e$ es la más liviana del corte. Como $T$ era mínimo, $T'$ también lo es, y contiene a $e$. Si $e$ es la única de peso mínimo, $w(e)<w(f)$ y $T'$ pesaría menos que $T$: imposible, así que todo árbol mínimo ya contenía a $e$.

∎

Aplicada una y otra vez, la propiedad del corte construye el árbol. Las tres avenidas de 2 km (C–M, V–D y R–B) son cada una la más liviana de algún corte, y lo mismo pasa con las de 3 km (C–P, M–V y D–E). Las de 4 km C–V y P–M cerrarían un ciclo. Queda separar el grupo $\{R,B\}$ del resto: las avenidas que cruzan ese corte miden 4, 5, 6, 6 y 7, y la más liviana es V–R. El resultado:

$$
\underbrace{2+2+2}_{\text{C–M, V–D, R–B}}+\underbrace{3+3+3}_{\text{C–P, M–V, D–E}}+\underbrace{4}_{\text{V–R}}=19\ \text{km}.
$$

*Diagrama: **La red de fibra mínima de Ciudad Ejemplo.** En verde, las siete avenidas del árbol generador mínimo, que suman 19 km; las demás van punteadas. La curva rosa encierra a San Rafael y Bellavista: es un corte, y las cinco avenidas que lo cruzan están en rosa. La más liviana, V–R de 4 km, es la que entra al árbol.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/10-arboles.html#10-diagrama-3))

Fibra Ejemplo tiende entonces 19 km en lugar de los 56 de toda la red. Es un 34 % del total y, por la forma (5) del teorema, es también la red más frágil posible: un corte en la avenida V–R deja a San Rafael y Bellavista sin servicio. El mismo árbol aparece en lugares inesperados. El **protocolo de árbol generador** (*Spanning Tree Protocol*, STP), que diseñó Radia Perlman en 1985 y se estandarizó como IEEE 802.1D, hace que los conmutadores de una red Ethernet con enlaces redundantes elijan entre ellos un árbol generador y apaguen los demás enlaces, porque un ciclo en una red Ethernet hace circular las tramas sin fin. Si un enlace del árbol se cae, recalculan otro árbol con los enlaces de respaldo. Los detalles están en [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html).

## La fórmula de Cayley: nⁿ⁻² árboles y los códigos de Prüfer

¿Cuántos árboles distintos se pueden formar con $n$ vértices numerados $1,\dots,n$? Con 3 vértices hay 3 (el del medio puede ser cualquiera de los tres); con 4 hay 16, y con 5, 125. La sucesión 1, 3, 16, 125 es $n^{n-2}$.

**Teorema 10.8** (fórmula de Cayley). Hay exactamente $n^{n-2}$ árboles con vértices $\{1,\dots,n\}$, para $n\ge2$. Equivalentemente, el grafo completo $K_n$ tiene $n^{n-2}$ árboles generadores.

Carl Borchardt la demostró en 1860 y Arthur Cayley la publicó en 1889; la demostración más bonita es de Heinz Prüfer, de 1918, y es un ejemplo perfecto de la idea del capítulo 2: **contar con una biyección**. Las sucesiones de largo $n-2$ con números de 1 a $n$ son fáciles de contar: hay $n^{n-2}$, por la regla del producto. Basta una biyección entre árboles y sucesiones.

**Definición 10.9** (código de Prüfer). El **código de Prüfer** (*Prüfer sequence*) de un árbol $T$ con vértices $\{1,\dots,n\}$, $n\ge2$, se obtiene así: mientras queden más de dos vértices, quita la hoja de menor número y anota el número de su vecino. El resultado es una sucesión $(a_1,\dots,a_{n-2})$.

*Diagrama: **Codificar y decodificar.** Arriba, el árbol con aristas 1–4, 2–4, 4–5, 3–5 y 5–6, y las cuatro hojas que se quitan en orden (en rosa), con el vecino que se anota: el código es $(4,4,5,5)$. Abajo, el camino de vuelta: en cada paso se une el primer número del código con el menor vértice que no aparece en lo que falta del código y que todavía no se usó; al final se unen los dos vértices que quedan.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/10-arboles.html#10-diagrama-4))

El ejemplo muestra el hecho clave: **cada vértice $v$ aparece en el código exactamente $\deg(v)-1$ veces**. Cada vez que se anota $v$ se le quita un vecino, y $v$ se sigue anotando hasta que se vuelve hoja (y entonces se quita él, sin anotarse) o hasta que queda entre los dos últimos, con un vecino. En particular, **las hojas de $T$ son exactamente los vértices que no aparecen en el código**.

**Demostración · [Teorema 10.8](https://aaramirez.github.io/matematicas-discretas/10-arboles.html#c10-cayley).** **Idea:** el código determina la primera arista que se quita y el resto del código es el código de un árbol más chico; por inducción, el código determina el árbol y todo código viene de un árbol.

Probemos por inducción en $n\ge2$ que la función «árbol $\mapsto$ código» es una biyección entre los árboles con vértices en un conjunto $V$ de $n$ números y las sucesiones de largo $n-2$ con elementos de $V$. (El mismo algoritmo funciona con cualquier conjunto de números en lugar de $\{1,\dots,n\}$.) Con $n=2$ hay un solo árbol y una sola sucesión, la vacía.

*El código determina el árbol.* Sea $(a_1,\dots,a_{n-2})$ el código de $T$. Por el hecho clave, las hojas de $T$ son los vértices que no aparecen en el código, así que la primera hoja quitada es $\ell=\min\big(V\setminus\{a_1,\dots,a_{n-2}\}\big)$, y la primera arista es $\ell a_1$. Lo que el algoritmo hace después es exactamente calcular el código del árbol $T-\ell$, con vértices $V\setminus\{\ell\}$: ese código es $(a_2,\dots,a_{n-2})$. Por hipótesis de inducción, $(a_2,\dots,a_{n-2})$ determina $T-\ell$, y con la arista $\ell a_1$ queda determinado $T$. Así, dos árboles distintos tienen códigos distintos.

*Todo código viene de un árbol.* Dada una sucesión $(a_1,\dots,a_{n-2})$ en $V$, define $\ell$ como el menor elemento de $V$ que no aparece en ella (existe, porque la sucesión tiene $n-2$ términos y $V$ tiene $n$ elementos). La sucesión $(a_2,\dots,a_{n-2})$ está en $V\setminus\{\ell\}$, porque $\ell$ no aparece. Por hipótesis de inducción, es el código de un árbol $T'$ con vértices $V\setminus\{\ell\}$. Agrega la hoja $\ell$ colgada de $a_1$ y llama $T$ al resultado. Al calcular el código de $T$, las hojas de $T$ son los vértices que no aparecen en $(a_1,\dots,a_{n-2})$, y $\ell$ es la menor de ellas: se quita primero, se anota $a_1$, y lo que sigue es el código de $T'$. El código de $T$ es la sucesión dada.

Como la función es biyectiva, hay tantos árboles como sucesiones: $n^{n-2}$.

∎

El hecho clave da más que la fórmula: cuenta árboles con grados dados. Por ejemplo, el número de árboles con vértices $1,\dots,n$ en que el vértice 1 es una hoja es el número de sucesiones sin el 1, es decir, $(n-1)^{n-2}$. Los códigos de Prüfer también se usan en la práctica para **generar árboles al azar** con probabilidad uniforme: se sortea una sucesión, que es fácil, y se decodifica. Así se producen casos de prueba para programas que trabajan con árboles.

> **Laboratorio interactivo: Prüfer en las dos direcciones**
>
> En «Dibuja un árbol», toca dos vértices para unirlos (o para quitar la arista que los une); cuando lo que dibujaste es un árbol, aparece su código y puedes ver la codificación paso a paso. En «Escribe un código», escribe una sucesión de $n-2$ números entre 1 y $n$ y aparece el árbol. Prueba un código con un solo número repetido: ¿qué forma tiene el árbol? ¿Y uno con todos los números distintos?
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/10-arboles.html#10-lab-1

## El teorema de la matriz-árbol de Kirchhoff

La fórmula de Cayley cuenta los árboles generadores de $K_n$. ¿Y los de un grafo cualquiera, como la ciudad? Con 14 avenidas y árboles de 7, hay $\binom{14}{7}=3.432$ subconjuntos que revisar uno por uno. La respuesta, sorprendentemente, es un determinante. Gustav Kirchhoff la encontró en 1847 estudiando las corrientes en circuitos eléctricos.

**Definición 10.10** (matriz laplaciana). La **matriz laplaciana** (*Laplacian matrix*) de un grafo $G$ con vértices $v_1,\dots,v_n$ es $L=D-A$, donde $D$ es la matriz diagonal de los grados y $A$ la de adyacencia: $L_{ii}=\deg(v_i)$, $L_{ij}=-1$ si $v_iv_j\in E$ y $L_{ij}=0$ en otro caso.

**Teorema 10.11** (teorema de la matriz-árbol, Kirchhoff, 1847). Sea $L_0$ la matriz que se obtiene de $L$ al borrar la fila y la columna de un vértice cualquiera. El número de árboles generadores de $G$ es $\tau(G)=\det L_0$.

La demostración usa una herramienta de álgebra lineal, la **fórmula de Cauchy-Binet** (*Cauchy-Binet formula*): si $M$ es una matriz de $k\times m$ con $k\le m$, entonces $\det(MM^{\mathsf T})=\sum_S\det(M_S)^2$, donde la suma recorre los conjuntos $S$ de $k$ columnas y $M_S$ es la submatriz cuadrada con esas columnas. Su demostración se ve en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html).

**Demostración · [Teorema 10.11](https://aaramirez.github.io/matematicas-discretas/10-arboles.html#c10-kirchhoff).** **Idea:** escribir $L_0$ como un producto $BB^{\mathsf T}$, abrirlo con Cauchy-Binet en una suma sobre conjuntos de $n-1$ aristas y ver que cada sumando vale 1 si esas aristas forman un árbol y 0 si no.

Da a cada arista $e=v_iv_j$ una orientación cualquiera, de $v_i$ a $v_j$. La **matriz de incidencia orientada** $B$, de $n\times m$, tiene en la columna de $e$ un $+1$ en la fila $i$, un $-1$ en la fila $j$ y ceros en el resto. La entrada $(i,k)$ de $BB^{\mathsf T}$ es $\sum_e B_{ie}B_{ke}$: si $i=k$, cada arista que toca $v_i$ aporta $(\pm1)^2=1$, y la suma es $\deg(v_i)$; si $i\ne k$, solo aporta la arista $v_iv_k$, si existe, con $(+1)(-1)=-1$. Entonces $BB^{\mathsf T}=L$, y si $B_0$ es $B$ sin la fila del vértice borrado, $B_0B_0^{\mathsf T}=L_0$. Por Cauchy-Binet,

$$
\det L_0=\sum_{S\subseteq E,\ |S|=n-1}\det(B_0[S])^2 .
$$

Falta ver que $\det B_0[S]=\pm1$ si $S$ es un árbol generador y $0$ si no.

*Si $S$ no es un árbol generador:* por la forma (2), un grafo con $n$ vértices y $n-1$ aristas que no es árbol no es conexo. Alguna componente de $(V,S)$ no contiene al vértice borrado. Suma las filas de $B_0[S]$ de los vértices de esa componente: en la columna de una arista dentro de la componente aparecen un $+1$ y un $-1$, y en las demás columnas, nada. La suma es la fila cero, así que las filas son linealmente dependientes y el determinante es 0.

*Si $S$ es un árbol generador:* por inducción en $n$. Con $n=2$, $B_0[S]$ es la matriz $(\pm1)$. Si $n\ge3$, el árbol tiene al menos dos hojas, así que tiene una hoja $v$ distinta del vértice borrado. La fila de $v$ en $B_0[S]$ tiene un solo elemento no nulo, $\pm1$, en la columna de su única arista $e$. Desarrollando el determinante por esa fila, $\det B_0[S]=\pm\det B_0'$, donde $B_0'$ es la matriz del árbol $S-e$ en el grafo sin $v$, que por hipótesis de inducción vale $\pm1$.

Entonces cada árbol generador aporta $(\pm1)^2=1$ a la suma y los demás conjuntos aportan 0: $\det L_0=\tau(G)$.

∎

*Diagrama: **Kirchhoff en un grafo pequeño.** El grafo es $K_4$ sin la arista 2–4. Su laplaciana tiene los grados en la diagonal y $-1$ donde hay arista. Al borrar la fila y la columna del vértice 1 queda una matriz de $3\times3$ con determinante 8. Abajo, los 8 árboles generadores, dibujados uno por uno: el determinante los contó sin listarlos.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/10-arboles.html#10-diagrama-5))

En la ciudad, el determinante de la laplaciana sin una fila y una columna da **1.122**: hay 1.122 formas distintas de unir los ocho barrios con 7 avenidas, y solo una de ellas mide 19 km. Aplicado a $K_n$, el teorema da otra demostración de la fórmula de Cayley: los valores propios de su laplaciana son 0 y $n$ (este último $n-1$ veces), y el determinante de $L_0$ resulta $n^{n-2}$. La laplaciana es hoy una pieza central de la **teoría espectral de grafos** (*spectral graph theory*): sus valores propios miden qué tan bien conectado está un grafo y son la base del **agrupamiento espectral** (*spectral clustering*) de [Aprendizaje automático](https://aaramirez.github.io/aprendizaje-estadistico/temario.html).

> **Laboratorio interactivo: Cuenta árboles generadores**
>
> Elige un grafo o dibuja uno: toca dos vértices para agregar o quitar una arista. El laboratorio cuenta los árboles generadores de dos maneras, revisando todos los subconjuntos de $n-1$ aristas y con el determinante de Kirchhoff, y muestra la matriz $L_0$. Usa las flechas para recorrer los árboles uno por uno. Prueba a quitar una arista de la ciudad: ¿cuántos árboles se pierden?
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/10-arboles.html#10-lab-2

## Kruskal y Prim como algoritmos están en Algoritmos

La propiedad del corte sostiene los dos algoritmos clásicos para el árbol generador mínimo, y los dos son **voraces** (*greedy*): en cada paso toman la mejor opción local y nunca se arrepienten.

- **Kruskal** (Joseph Kruskal, 1956) ordena todas las aristas de menor a mayor peso y las agrega una a una, saltando las que cerrarían un ciclo. Cada arista que agrega es la más liviana del corte que separa una de las componentes formadas hasta ese momento del resto, así que la propiedad del corte garantiza que no se equivoca.
- **Prim** (Robert Prim, 1957; antes, Vojtěch Jarník, 1930) hace crecer un solo árbol desde un vértice: en cada paso agrega la arista más liviana que sale del árbol. Es la propiedad del corte aplicada al corte entre el árbol y el resto.

Un tercero, aún más antiguo, es el de Otakar Borůvka (1926), que lo inventó para diseñar la red eléctrica de Moravia, en la actual República Checa.

*Diagrama: **Kruskal y Prim sobre la ciudad.** Arriba, Kruskal recorre las 14 avenidas ordenadas por largo: entran las tres de 2 km y las tres de 3 km; C–V y P–M, de 4 km, se saltan porque cerrarían un ciclo; entra V–R y con ella ya hay 7 aristas. Abajo, Prim crece desde Centro, agregando siempre la avenida más corta que sale del árbol. Los dos llegan al mismo árbol de 19 km.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/10-arboles.html#10-diagrama-6))

Lo que corresponde a la matemática discreta es la demostración de que el resultado es óptimo, que es la propiedad del corte. Cómo se programan (Kruskal con una estructura de **unión-búsqueda**, *union-find*; Prim con un **montículo**, *heap*) y cuánto tardan, del orden de $m\log m$ pasos, es tema de [Algoritmos](https://aaramirez.github.io/algoritmos/temario.html).

### Práctica (en la terminal): La red de fibra mínima y los 1.122 árboles

Vas a calcular el árbol generador mínimo con Kruskal y con Prim, contar los árboles generadores de la ciudad a la fuerza y con Kirchhoff, ver el código de Prüfer de la red mínima y comprobar la fórmula de Cayley para $n$ de 3 a 7. Entra a `discretas`, activa el entorno y verifica que está `ciudad.py` del capítulo 8.

1. Guarda este programa como `arboles.py`:

```
"""Árboles generadores de Ciudad Ejemplo: la red de fibra mínima, cuántos árboles hay y los códigos de Prüfer.

Usa el grafo de ciudad.py (capítulo 8). Uso: python arboles.py
"""
import itertools
import networkx as nx
import numpy as np
from ciudad import G

# 1. La red de fibra mínima, con los dos algoritmos clásicos
for alg in ("kruskal", "prim"):
    T = nx.minimum_spanning_tree(G, weight="km", algorithm=alg)
    print(alg, sorted(T.edges(data="km")), "->", T.size(weight="km"), "km")

# 2. Cuántos árboles generadores tiene la ciudad: a la fuerza y con Kirchhoff
n = G.number_of_nodes()
arboles = 0
for S in itertools.combinations(G.edges(), n - 1):
    H = nx.Graph(S)
    if H.number_of_nodes() == n and nx.is_connected(H):
        arboles += 1
print("Subconjuntos de 7 avenidas revisados:", len(list(itertools.combinations(G.edges(), n - 1))))
print("Árboles generadores (fuerza bruta):", arboles)
A = nx.to_numpy_array(G, weight=None)
L = np.diag(A.sum(axis=1)) - A                     # la matriz laplaciana: grados menos adyacencia
print("Kirchhoff, determinante de L sin una fila y una columna:", round(np.linalg.det(L[1:, 1:])))

# 3. Código de Prüfer de la red mínima (networkx numera los vértices 0..n-1)
orden = list("CPMVDREB")
T = nx.minimum_spanning_tree(G, weight="km")
T0 = nx.relabel_nodes(T, {v: i for i, v in enumerate(orden)})
codigo = nx.to_prufer_sequence(T0)
print("Prüfer de la red mínima:", codigo, "=", [orden[i] for i in codigo])
vuelta = nx.from_prufer_sequence(codigo)
print("¿El código devuelve el mismo árbol?", sorted(map(sorted, vuelta.edges())) == sorted(map(sorted, T0.edges())))

# 4. Cayley: árboles con n vértices etiquetados, contados a la fuerza
for k in range(3, 8):
    K = nx.complete_graph(k)
    total = sum(1 for S in itertools.combinations(K.edges(), k - 1) if nx.is_tree(nx.Graph(S)) and len(nx.Graph(S)) == k)
    print(f"n = {k}: {total} árboles; n^(n-2) = {k ** (k - 2)}")
```

2. Córrelo:

```
# Windows
python arboles.py

# macOS y Linux
python3 arboles.py
```

**Qué observar:** Kruskal y Prim devuelven las mismas 7 avenidas, que suman 19 km. De los 3.432 subconjuntos de 7 avenidas, 1.122 son árboles generadores, y el determinante de Kirchhoff da el mismo número sin revisar ninguno. El código de Prüfer de la red mínima tiene 6 números; con los barrios numerados C = 0, P = 1, M = 2 y así, sale $(0,2,3,4,3,5)$, es decir, C, M, V, D, V, R: La Vega aparece dos veces porque tiene grado 3 en el árbol, y Puerto, Los Cedros y Bellavista no aparecen porque son hojas. La última parte cuenta los árboles de $K_n$ y coincide con $n^{n-2}$ hasta $n=7$ (16.807); para $n=7$ tarda unos segundos, porque revisa más de 54.000 subconjuntos.

> **En la práctica.** **El árbol que evita una tormenta.** En una red Ethernet, si dos conmutadores quedan unidos por dos caminos, una trama de difusión (*broadcast*) puede dar vueltas para siempre y multiplicarse hasta saturar la red: es una **tormenta de difusión** (*broadcast storm*). Las redes de oficina se construyen con enlaces redundantes a propósito, para que un cable cortado no deje a nadie sin red, y el protocolo de árbol generador resuelve la contradicción: elige un conmutador raíz, calcula un árbol generador con los costos de los enlaces y bloquea los puertos que cerrarían ciclos. Cuando un enlace del árbol falla, el protocolo desbloquea un enlace de respaldo. Su versión rápida, RSTP (IEEE 802.1w), reconfigura la red en pocos segundos o menos. Es la propiedad (5) del teorema de este capítulo, convertida en configuración de equipos.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Un bosque tiene $n$ vértices y $c$ componentes. ¿Cuántas aristas tiene?

**Solución.** Cada componente es un árbol con $n_i$ vértices y $n_i-1$ aristas. Sumando, $\sum(n_i-1)=n-c$.

**Ejercicio 10.2** ★★☆. Demuestra que un árbol con un vértice de grado $k$ tiene al menos $k$ hojas.

**Pista.** Usa el lema del apretón de manos con $m=n-1$ y separa el vértice de grado $k$, las hojas y el resto.

**Solución.** Sea $\ell$ el número de hojas. La suma de grados es $2(n-1)$. El vértice de grado $k$ aporta $k$, las hojas aportan $\ell$ y los otros $n-1-\ell$ vértices aportan al menos 2 cada uno: $2n-2\ge k+\ell+2(n-1-\ell)$, de donde $\ell\ge k$.

**Ejercicio 10.3** ★★☆. Decodifica el código de Prüfer $(3,3,3,3)$ con $n=6$ y el código $(1,2,3,4)$ con $n=6$. ¿Qué forma tienen los dos árboles?

**Solución.** $(3,3,3,3)$: el 3 aparece cuatro veces, así que tiene grado 5 y los demás son hojas: es una estrella con centro 3. $(1,2,3,4)$: cada número aparece una vez, así que 1, 2, 3 y 4 tienen grado 2, y 5 y 6 son hojas; las aristas son 5–1, 1–2, 2–3, 3–4 y 4–6: un camino 5–1–2–3–4–6.

**Ejercicio 10.4** ★★★. Demuestra una sexta caracterización: $T$ es un árbol si y solo si no tiene ciclos y agregar cualquier arista que falte crea exactamente un ciclo.

**Solución.** Si $T$ es un árbol y $uv$ no es arista, el único camino de $u$ a $v$ más la arista $uv$ forma un ciclo, y cualquier ciclo nuevo debe usar $uv$ y, quitándola, sería un camino de $u$ a $v$: como ese camino es único, el ciclo también. Recíprocamente, si $T$ no tiene ciclos y agregar cualquier arista crea un ciclo, $T$ es conexo: si $u$ y $v$ estuvieran en componentes distintas, agregar $uv$ no crearía ningún ciclo, porque $uv$ sería un puente del grafo nuevo.

**Ejercicio 10.5** ★★★. Usa el teorema de Kirchhoff para calcular el número de árboles generadores del ciclo $C_n$ y comprueba el resultado con un argumento directo.

**Solución.** Directo: un árbol generador de $C_n$ tiene $n-1$ de sus $n$ aristas, y quitar cualquiera de ellas deja un camino: hay $n$. Con Kirchhoff: $L_0$ es la matriz tridiagonal de $(n-1)\times(n-1)$ con 2 en la diagonal y $-1$ al lado; su determinante $d_k$ cumple $d_k=2d_{k-1}-d_{k-2}$ con $d_1=2$, $d_2=3$, así que $d_k=k+1$ y $d_{n-1}=n$.

### Prompt para la IA: Practicar Prüfer

```
Dame tres árboles con 7 vértices numerados, uno con forma de estrella, uno con forma de camino y uno mixto. Para cada uno pídeme el código de Prüfer, espera mi respuesta y después corrígela paso a paso, mostrando qué hoja se quita en cada paso.
```

## La idea clave

Un árbol es el grafo conexo más austero: quitar una arista lo rompe y agregar una crea un ciclo. Esa idea tiene cinco caras equivalentes (conexo y sin ciclos, conexo con $n-1$ aristas, sin ciclos con $n-1$ aristas, un único camino entre cada par y todas sus aristas puentes), y cada una sirve para algo distinto: contar, diseñar, recorrer. El árbol generador mínimo de la ciudad, la red de fibra de 19 km, se encuentra con la propiedad del corte, que justifica a la vez los algoritmos de Kruskal y Prim. Y contar árboles tiene dos respuestas exactas: $n^{n-2}$ para $K_n$, demostrada con la biyección de Prüfer, y el determinante de Kirchhoff para cualquier grafo, que da 1.122 para la ciudad.

## Pruébate

### Pruébate

- **Un grafo tiene 10 vértices, 9 aristas y es conexo. ¿Puede tener un ciclo?**
  Respuesta: No. Por la forma (2) del teorema, un grafo conexo con n − 1 aristas es un árbol, y un árbol no tiene ciclos.
- **¿Por qué todo árbol con al menos dos vértices tiene al menos dos hojas?**
  Respuesta: Porque los extremos de un camino de largo máximo son hojas: si un extremo tuviera otro vecino, o el camino se alargaría o se formaría un ciclo.
- **¿Cuántas comparaciones necesita, en el peor caso, cualquier algoritmo que ordene 4 elementos comparando de a dos?**
  Respuesta: Al menos 5: el árbol de decisión necesita 4! = 24 hojas y 2⁴ = 16 no alcanza, pero 2⁵ = 32 sí.
- **En la ciudad, ¿por qué la avenida V–R está en la red de fibra mínima y M–R no?**
  Respuesta: Porque, en el corte que separa {R, B} del resto, V–R (4 km) es la arista más liviana; M–R (7 km) cruza el mismo corte y es la más pesada.
- **¿Cuántos árboles con vértices 1 a 5 hay, y cuántos tienen al 1 como hoja?**
  Respuesta: 5³ = 125 en total. El 1 es hoja si no aparece en el código de Prüfer: 4³ = 64.
- **¿Qué cuenta el determinante de la laplaciana sin una fila y una columna, y cuánto vale en la ciudad?**
  Respuesta: El número de árboles generadores del grafo. En la ciudad vale 1.122.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la aproximación de Stirling para $n!$ y qué dice sobre $\log_2 n!$ cuando $n$ es grande?
   Pista: busca «fórmula de Stirling logaritmo factorial».
2. ¿Cómo funciona la estructura de unión-búsqueda y por qué su costo por operación es casi constante?
   Pista: busca «union-find inverse Ackermann».
3. ¿Qué es el árbol de Steiner y por qué es mucho más difícil que el árbol generador mínimo?
   Pista: busca «Steiner tree problem NP-hard».
4. ¿Cómo genera el algoritmo de Wilson un árbol generador al azar con probabilidad uniforme usando paseos aleatorios?
   Pista: busca «Wilson's algorithm uniform spanning tree loop-erased random walk».
5. ¿Por qué el protocolo de árbol generador original tardaba del orden de 30 a 50 segundos en reconfigurar una red?
   Pista: busca «STP convergence time listening learning forward delay».

## Para saber más

### Para saber más

- [Algoritmos de árboles en networkx](https://networkx.org/documentation/stable/reference/algorithms/tree.html) · árboles generadores, códigos de Prüfer y reconocimiento de árboles y bosques, en inglés
- [Graph Theory, de Reinhard Diestel](https://diestel-graph-theory.com/) · el capítulo 1 trae las caracterizaciones de los árboles, en inglés
- [Proofs from THE BOOK (Springer)](https://link.springer.com/book/10.1007/978-3-662-57265-8) · el libro de Aigner y Ziegler dedica un capítulo a cuatro demostraciones de la fórmula de Cayley, en inglés
- [Mathematics for Computer Science](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/) · el curso del MIT con su parte de árboles y árboles generadores, en inglés
