---
titulo: "Grafos: vértices, aristas y grados"
curso: "Matemáticas discretas"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/matematicas-discretas/08-grafos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Grafos: vértices, aristas y grados

*Para saber si se puede recorrer una ciudad, cuántas rutas hay o cuánta fibra hace falta, el mapa sobra: basta saber qué barrio se une con cuál. Ese esqueleto es un grafo. Este capítulo lo define con precisión, cuenta sus grados, lo guarda en una matriz y demuestra cuándo se puede partir en dos lados.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/matematicas-discretas/08-grafos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Los puentes de Königsberg (1736) y el nacimiento de la teoría de grafos

En el siglo XVIII, la ciudad prusiana de Königsberg (hoy Kaliningrado, en Rusia) estaba partida por el río Pregel. En el medio del río había una isla, y al este otra porción de tierra entre dos brazos del río. Siete puentes unían esas cuatro zonas. Los vecinos se preguntaban si era posible dar un paseo que cruzara **cada puente exactamente una vez**. Nadie lo lograba, pero nadie sabía demostrar que era imposible.

Leonhard Euler presentó la respuesta a la Academia de San Petersburgo en 1735, en un artículo fechado en 1736 e impreso en 1741. Su idea fue tirar casi todo el mapa a la basura: la forma de la isla, el largo de los puentes y el ancho del río no importan. Solo importa **qué zona se une con qué otra, y cuántas veces**. Cada zona se vuelve un punto y cada puente, una línea entre dos puntos.

> **Imagínalo así.** Piensa en el plano del metro que hay en las estaciones. Las distancias están deformadas, las curvas son rectas y el río es una franja de color, y aun así sirve para lo único que importa: saber de qué estación a qué estación se puede ir sin bajarse. Un grafo es ese plano llevado al extremo, sin nada más que las conexiones.

*Diagrama: **De Königsberg al grafo.** A la izquierda, el mapa esquemático: la isla A en el río, las orillas C (norte) y B (sur) y la zona D al este, con los siete puentes en ámbar. A la derecha, lo que queda después de abstraer: cuatro puntos y siete líneas. Junto a cada punto está su grado, el número de líneas que llegan a él: 5 en la isla y 3 en las otras tres zonas.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/08-grafos.html#08-diagrama-1))

El argumento de Euler cabe en una frase: cada vez que el paseo entra a una zona por un puente tiene que salir por otro, así que en toda zona que no sea el principio ni el final del paseo los puentes se usan **de a pares**. Una zona con un número impar de puentes solo puede ser el punto de partida o el de llegada. En Königsberg las cuatro zonas tienen un número impar de puentes, y un paseo tiene un solo principio y un solo final: no hay paseo posible. El capítulo 9 convierte este argumento en un teorema completo, con su recíproco.

Ese razonamiento sin medidas fue lo que Euler llamó, siguiendo a Leibniz, *geometria situs*, la geometría de la posición. Hoy se considera el primer resultado de la **teoría de grafos** (*graph theory*).

El curso tiene su propia ciudad. **Ciudad Ejemplo** tiene ocho barrios: Centro (C), Puerto (P), Mirador (M), La Vega (V), El Prado (D), San Rafael (R), Los Cedros (E) y Bellavista (B), unidos por catorce avenidas principales. La oficina de movilidad de la ciudad, el metro y Fibra Ejemplo, el operador que tiende la fibra óptica, se hacen preguntas parecidas a la de Königsberg: ¿se puede recorrer cada avenida una sola vez para barrerla?, ¿cuánta fibra hace falta, como mínimo, para unir todos los barrios?, ¿cuántas fases necesita un semáforo? Los capítulos 8 a 11 las responden.

*Diagrama: **El grafo de Ciudad Ejemplo.** Cada círculo es un barrio y cada línea, una avenida, con su largo en kilómetros en el recuadro (el dibujo no está a escala: una avenida de 7 km puede verse más corta que una de 3). Junto al nombre de cada barrio está su grado. La franja de color marca la Línea 1 del metro, que recorre cinco estaciones: Puerto, Centro, Mirador, San Rafael y Bellavista. Las 14 avenidas suman 56 km.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/08-grafos.html#08-diagrama-2))

## Grafos, multigrafos y dígrafos

**Definición 8.1** (grafo). Un **grafo** (*graph*) es un par $G=(V,E)$ formado por un conjunto finito y no vacío $V$ de **vértices** (*vertices*) y un conjunto $E$ de **aristas** (*edges*), donde cada arista es un conjunto $\{u,v\}$ de dos vértices distintos. Se escribe $uv$ en lugar de $\{u,v\}$, y se dice que $u$ y $v$ son **adyacentes** o **vecinos** (*adjacent*, *neighbors*) y que la arista **incide** en ellos. El número de vértices es $n=|V|$ y el de aristas, $m=|E|$.

Esta definición es la de un **grafo simple** (*simple graph*): entre dos vértices hay a lo sumo una arista, y ninguna arista une un vértice consigo mismo. En la ciudad, $V=\{C,P,M,V,D,R,E,B\}$, $n=8$ y $m=14$. Como $E$ es un subconjunto de los pares de vértices, un grafo simple con $n$ vértices tiene a lo sumo $\binom{n}{2}=n(n-1)/2$ aristas. El que las tiene todas es el **grafo completo** (*complete graph*) $K_n$; la ciudad, con 14 de las 28 posibles, está a medio camino.

Un contraejemplo muestra por qué hace falta ampliar la definición. Si la ciudad abre una segunda avenida entre Centro y Mirador, paralela a la primera, el par $\{C,M\}$ aparecería dos veces, y un conjunto no puede tener un elemento repetido. Los puentes de Königsberg tienen el mismo problema: hay dos puentes entre la isla y cada orilla.

**Definición 8.2** (multigrafo y dígrafo). Un **multigrafo** (*multigraph*) admite **aristas múltiples** (*multiple edges*), varias entre los mismos dos vértices, y **lazos** (*loops*), aristas de un vértice a sí mismo. Un **grafo dirigido** o **dígrafo** (*directed graph*, *digraph*) tiene, en lugar de aristas, **arcos** (*arcs*): pares ordenados $(u,v)$ que van de $u$ a $v$.

Las calles de un solo sentido piden un dígrafo: ir de Centro a Mirador no garantiza poder volver por la misma calle. Cuando además cada arista lleva un número (un largo, un costo, una capacidad), se habla de un **grafo ponderado** (*weighted graph*), con una función de **peso** $w:E\to\mathbb{R}$. La ciudad es un grafo ponderado: $w(CP)=3$ km.

*Diagrama: **Tres tipos de grafo con los mismos tres barrios.** En el grafo simple, cada par se une a lo sumo una vez. En el multigrafo hay dos avenidas paralelas entre Centro y Mirador y un lazo en La Vega (una rotonda que sale y vuelve al mismo barrio). En el dígrafo, las calles tienen sentido: a Centro llegan dos flechas y sale una.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/08-grafos.html#08-diagrama-3))

Un **subgrafo** (*subgraph*) de $G$ es un grafo $H=(V',E')$ con $V'\subseteq V$ y $E'\subseteq E$. La Línea 1 del metro, con sus cinco estaciones y las cuatro avenidas que siguen sus túneles, es un subgrafo de la ciudad.

Estas variantes no son caprichos de libro. La biblioteca OSMnx, que descarga redes de calles de OpenStreetMap, el mapa colaborativo y abierto, entrega cada ciudad como un `MultiDiGraph` de networkx: un multigrafo dirigido, porque hay calles de un solo sentido y porque dos esquinas pueden estar unidas por dos calles distintas.

## Grados y el lema del apretón de manos

**Definición 8.3** (grado). El **grado** (*degree*) de un vértice $v$, $\deg(v)$, es el número de aristas que inciden en él (en un multigrafo, un lazo cuenta dos veces). Un vértice de grado 0 es **aislado** (*isolated*). Un grafo en que todos los vértices tienen grado $k$ es **$k$-regular** (*$k$-regular*). En un dígrafo, el **grado de entrada** $\deg^-(v)$ cuenta los arcos que llegan a $v$ y el **grado de salida** $\deg^+(v)$, los que salen.

En la ciudad, Centro, Mirador, La Vega y San Rafael tienen grado 4; Puerto, El Prado, Los Cedros y Bellavista, grado 3. Si se suman: $4\cdot 4+4\cdot 3=28$, exactamente el doble de las 14 avenidas. No es casualidad.

**Teorema 8.4** (lema del apretón de manos). En todo grafo (o multigrafo) $G=(V,E)$,

$$
\sum_{v\in V}\deg(v)=2\,|E|.\tag{8.1}
$$

**Demostración · [Teorema 8.4](https://aaramirez.github.io/matematicas-discretas/08-grafos.html#c08-apreton).** **Idea:** contar lo mismo de dos maneras, como en el capítulo 2.

Cuenta los pares $(v,e)$ en que el vértice $v$ es un extremo de la arista $e$. Si se agrupan por vértice, cada $v$ aparece en $\deg(v)$ pares, y el total es $\sum_v \deg(v)$. Si se agrupan por arista, cada arista $e=uv$ tiene exactamente dos extremos y aparece en dos pares (un lazo aparece dos veces con el mismo vértice, que es la razón de contarlo doble en el grado). El total es $2|E|$. Como se contó el mismo conjunto, las dos cantidades son iguales.

∎

El nombre viene de una fiesta: si cada invitado anota cuántas manos estrechó, la suma de las anotaciones es el doble del número de apretones, porque cada apretón involucra dos manos.

**Corolario 8.5**. En todo grafo, el número de vértices de grado impar es par.

**Demostración · [Corolario 8.5](https://aaramirez.github.io/matematicas-discretas/08-grafos.html#c08-impares).** Separa la suma [(8.1)](https://aaramirez.github.io/matematicas-discretas/08-grafos.html#eq:c08-apreton) en vértices de grado par y de grado impar: $\sum_{\text{par}}\deg(v)+\sum_{\text{impar}}\deg(v)=2|E|$. La primera suma es par y el total es par, así que la segunda suma también lo es. Una suma de números impares es par solo si tiene un número par de sumandos.

∎

El corolario ya descarta cosas. No existe una ciudad en la que exactamente tres barrios tengan un número impar de avenidas. Tampoco existe un grafo 3-regular con 7 vértices: la suma de grados sería 21, que es impar. En un dígrafo, el mismo conteo por arcos da $\sum_v\deg^-(v)=\sum_v\deg^+(v)=|E|$: cada arco tiene una sola punta y una sola cola.

**Ejemplo 8.6**. ¿Hay un grafo simple con grados $3,3,3,1$? La suma es 10, par, así que el corolario no lo descarta. Pero los tres vértices de grado 3 tienen, cada uno, tres vecinos entre los otros tres vértices: los tres son vecinos del vértice de grado 1, que tendría grado 3. Contradicción: la condición de paridad es necesaria, no suficiente.

## Representaciones: listas y matrices de adyacencia

Un programa no ve dibujos. Para guardar un grafo hay dos formas clásicas, y la elección cambia cuánto ocupa y qué tan rápido se responde cada pregunta.

**Definición 8.7** (matriz y lista de adyacencia). Con los vértices numerados $v_1,\dots,v_n$, la **matriz de adyacencia** (*adjacency matrix*) es la matriz $A$ de $n\times n$ con $A_{ij}=1$ si $v_iv_j\in E$ y $A_{ij}=0$ si no. La **lista de adyacencia** (*adjacency list*) guarda, para cada vértice, la lista de sus vecinos.

En un grafo simple, $A$ es simétrica, tiene ceros en la diagonal y la suma de la fila $i$ es $\deg(v_i)$. La matriz ocupa $n^2$ casillas aunque el grafo tenga pocas aristas; la lista ocupa una casilla por vértice y dos por arista, $n+2m$ en total. Una red de calles real tiene cientos de miles de esquinas y cada una con tres o cuatro vecinas: la lista es la opción obvia. La matriz gana cuando hay que preguntar muchas veces «¿son vecinos $u$ y $v$?», que responde en un solo acceso. Cómo se recorren estas estructuras y cuánto cuesta cada operación es tema de [Algoritmos](https://aaramirez.github.io/algoritmos/temario.html).

*Diagrama: **El grafo de la ciudad guardado de dos maneras.** A la izquierda, la lista de adyacencia: cada barrio con sus vecinos en fila. A la derecha, la matriz de 8 × 8, con los barrios en el orden C, P, M, V, D, R, E, B. Es simétrica respecto de la diagonal, y la suma de cada fila es el grado. La fila de Centro está resaltada.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/08-grafos.html#08-diagrama-4))

La matriz tiene una propiedad que la vuelve más que un archivo: sus potencias cuentan recorridos. Un **paseo** (*walk*) de largo $k$ es una sucesión de vértices $u_0,u_1,\dots,u_k$ en la que cada par consecutivo es una arista.

**Proposición 8.8**. Para todo $k\ge1$, la entrada $(A^k)_{ij}$ es el número de paseos de largo $k$ de $v_i$ a $v_j$.

**Demostración · [Proposición 8.8](https://aaramirez.github.io/matematicas-discretas/08-grafos.html#c08-potencias).** **Idea:** un paseo de largo $k+1$ es un paseo de largo $k$ más un último paso.

Por inducción en $k$. Para $k=1$, un paseo de largo 1 de $v_i$ a $v_j$ es una arista, y hay $A_{ij}$. Supón que vale para $k$. Todo paseo de largo $k+1$ de $v_i$ a $v_j$ pasa en el paso $k$ por algún vértice $v_l$ vecino de $v_j$, y se parte en un paseo de largo $k$ de $v_i$ a $v_l$ y la arista $v_lv_j$. Por hipótesis hay $(A^k)_{il}$ paseos del primer tipo, y $A_{lj}$ vale 1 si la arista existe y 0 si no. Sumando sobre $l$:

$$
\#\{\text{paseos de largo }k+1\}=\sum_{l=1}^{n}(A^k)_{il}\,A_{lj}=(A^{k+1})_{ij},
$$

que es la definición del producto de matrices.

∎

En la ciudad, $(A^2)_{CR}=2$: hay dos paseos de dos avenidas de Centro a San Rafael, por Mirador y por La Vega, sus vecinos comunes. La diagonal de $A^2$ repite los grados, porque un paseo de largo 2 de $v$ a $v$ es ir a un vecino y volver. Y la traza de $A^3$ cuenta cada triángulo seis veces (tres vértices de partida por dos sentidos): en la ciudad vale 30, así que hay 5 triángulos.

> **Laboratorio interactivo: El editor de grafos: la ciudad en vivo**
>
> Empieza con el grafo de la ciudad. Elige un modo y toca el lienzo: agrega barrios, une o separa dos barrios tocándolos uno tras otro, o arrastra para reacomodar. A la derecha se actualizan los grados, la matriz de adyacencia, la suma de grados frente a $2m$ y las componentes conexas, cada una de un color. Prueba a borrar las avenidas que separan a Los Cedros del resto.
>
> Modo mover: arrastra un barrio.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/08-grafos.html#08-lab-1

### Práctica (en la terminal): La ciudad en Python con networkx

Vas a guardar el grafo de la ciudad en un archivo que usan también los capítulos 9, 10 y 11, y a comprobar los números de este capítulo con networkx, la biblioteca de grafos más usada en Python. Necesitas Python 3.10 o más reciente. Si ya creaste la carpeta `discretas` en un capítulo anterior, entra en ella, activa su entorno y corre solo la línea de `pip`; si no, créala así:

```
# Windows
mkdir $HOME\discretas
cd $HOME\discretas
python -m venv .venv
.venv\Scripts\activate
pip install networkx numpy

# macOS y Linux
mkdir -p ~/discretas
cd ~/discretas
python3 -m venv .venv
source .venv/bin/activate
pip install networkx numpy
```

1. Guarda este programa como `ciudad.py` dentro de `discretas`:

```
"""El grafo de Ciudad Ejemplo: 8 barrios y 14 avenidas con su largo en km.

Los capítulos 9 a 11 lo importan con: from ciudad import G
Uso: python ciudad.py
"""
import networkx as nx
import numpy as np

AVENIDAS = [("C", "P", 3), ("C", "M", 2), ("C", "V", 4), ("C", "D", 5), ("P", "M", 4),
            ("P", "B", 6), ("M", "V", 3), ("V", "D", 2), ("V", "R", 4), ("D", "E", 3),
            ("R", "E", 5), ("R", "B", 2), ("E", "B", 6), ("M", "R", 7)]
G = nx.Graph()
G.add_weighted_edges_from(AVENIDAS, weight="km")

if __name__ == "__main__":
    print("Barrios:", G.number_of_nodes(), " Avenidas:", G.number_of_edges())
    grados = dict(G.degree())
    print("Grados:", grados)
    print("Suma de grados:", sum(grados.values()), "= 2 x", G.number_of_edges())

    orden = list("CPMVDREB")
    A = nx.to_numpy_array(G, nodelist=orden, weight=None).astype(int)
    print("Matriz de adyacencia (orden C P M V D R E B):")
    print(A)
    A2 = A @ A
    print("Paseos de largo 2 de C a R:", A2[0, 5])
    print("Triángulos:", sum(nx.triangles(G).values()) // 3, " traza de A^3:", np.trace(A2 @ A))

    print("Componentes conexas:", nx.number_connected_components(G))
    print("Diámetro (en avenidas):", nx.diameter(G))
    print("¿Bipartito?", nx.is_bipartite(G))

    K33 = nx.complete_bipartite_graph(3, 3)
    prisma = nx.circular_ladder_graph(3)
    print("¿K33 isomorfo al prisma?", nx.is_isomorphic(K33, prisma))
    otro = nx.relabel_nodes(K33, {0: "1", 1: "2", 2: "3", 3: "a", 4: "b", 5: "c"})
    print("¿K33 isomorfo a su copia reetiquetada?", nx.is_isomorphic(K33, otro))
```

2. Córrelo:

```
# Windows
python ciudad.py

# macOS y Linux
python3 ciudad.py
```

3. Cambia la lista `AVENIDAS` para quitar las avenidas D–E, R–E y E–B y vuelve a correrlo.

**Qué observar:** la suma de grados da 28 = 2 × 14, la matriz es simétrica, hay 2 paseos de largo 2 de C a R, 5 triángulos y la traza de $A^3$ vale 30. El diámetro es 2: desde cualquier barrio se llega a cualquier otro recorriendo a lo sumo dos avenidas. El prisma no es isomorfo a $K_{3,3}$ y la copia reetiquetada sí. Al quitar las tres avenidas de Los Cedros, el programa se detiene en el diámetro con un error: el grafo dejó de ser conexo (hay 2 componentes) y la distancia a Los Cedros no está definida. Vuelve a poner las tres avenidas antes de seguir: los capítulos siguientes usan este archivo.

## Isomorfismo: cuándo dos dibujos son el mismo grafo

Un grafo no es su dibujo. Los mismos vértices y aristas se pueden dibujar con los barrios en otro lugar, con las líneas cruzadas o sin cruzar, y sigue siendo el mismo grafo. Más aún: dos grafos con nombres distintos en los vértices pueden tener exactamente la misma estructura.

**Definición 8.9** (isomorfismo). Dos grafos $G=(V,E)$ y $H=(W,F)$ son **isomorfos** (*isomorphic*), $G\cong H$, si existe una biyección $f:V\to W$ tal que, para todo par de vértices $u,v$,

$$
uv\in E \iff f(u)f(v)\in F.
$$

La biyección $f$ es un **isomorfismo** (*isomorphism*).

Para demostrar que dos grafos son isomorfos basta exhibir la biyección y revisar las aristas. Para demostrar que **no** lo son habría que descartar las $n!$ biyecciones posibles, lo que con 8 vértices ya son 40.320. El atajo son los **invariantes** (*invariants*): propiedades que un isomorfismo conserva, de modo que si dos grafos difieren en una, no son isomorfos.

**Proposición 8.10**. Si $f$ es un isomorfismo de $G$ en $H$, entonces $\deg_H(f(v))=\deg_G(v)$ para todo $v$. En consecuencia, $G$ y $H$ tienen el mismo número de vértices, el mismo número de aristas, la misma lista de grados y el mismo número de triángulos.

**Demostración · [Proposición 8.10](https://aaramirez.github.io/matematicas-discretas/08-grafos.html#c08-invariantes).** Los vecinos de $f(v)$ en $H$ son exactamente las imágenes de los vecinos de $v$ en $G$, por la definición con «si y solo si»; como $f$ es biyectiva, son tantos como ellos. Igual número de vértices es porque $f$ es biyectiva, e igual número de aristas sale del lema del apretón de manos aplicado a las dos listas de grados, que son iguales. Un triángulo $\{u,v,w\}$ de $G$ va a dar a un triángulo $\{f(u),f(v),f(w)\}$ de $H$ y la inversa $f^{-1}$, que también es un isomorfismo, devuelve los triángulos de $H$ a $G$: hay una biyección entre los triángulos de ambos.

∎

*Diagrama: **Mismo grafo, otro dibujo; mismos grados, otro grafo.** El primer panel es $K_{3,3}$: cada uno de los vértices 1, 2 y 3 se une con cada uno de a, b y c. El segundo es el mismo grafo dibujado como un hexágono con sus diagonales largas: la biyección que conserva las etiquetas es un isomorfismo. El tercero, el prisma triangular, también tiene seis vértices de grado 3 y nueve aristas, pero tiene dos triángulos (en rosa). La tabla de abajo muestra el invariante que los separa.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/08-grafos.html#08-diagrama-5))

El ejemplo del prisma deja la lección importante: que coincidan todos los invariantes que se te ocurran **no prueba** que dos grafos sean isomorfos. Decidir el isomorfismo es un problema computacional famoso por su estatus raro: no se conoce un algoritmo de tiempo polinomial, y tampoco se ha probado que sea NP-completo. En 2015, László Babai anunció un algoritmo de tiempo cuasipolinomial. En la práctica, programas como nauty, de Brendan McKay, deciden el isomorfismo de grafos de miles de vértices en fracciones de segundo, y las bases de datos de química lo usan para saber si dos dibujos de una molécula representan el mismo compuesto.

> **Laboratorio interactivo: ¿Son isomorfos? Arrastra hasta que coincidan**
>
> Arriba está el grafo objetivo y abajo otro grafo con los vértices desordenados. Arrastra cada vértice de abajo hasta uno de los círculos punteados: al soltarlo cerca, encaja. El contador dice cuántas aristas ya coinciden con las del objetivo. Si todas coinciden, encontraste un isomorfismo. En el par «prisma y $K_{3,3}$», mira los invariantes y explica por qué nunca vas a lograrlo.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/08-grafos.html#08-lab-2

## Caminos, ciclos y componentes conexas

La palabra «camino» se usa en la vida diaria para cualquier recorrido, pero en grafos conviene distinguir qué se repite.

**Definición 8.11** (paseo, sendero, camino y ciclo). Un **paseo** (*walk*) es una sucesión $u_0,u_1,\dots,u_k$ de vértices con $u_{i-1}u_i\in E$; su **largo** es $k$, el número de aristas. Un **sendero** (*trail*) es un paseo sin aristas repetidas. Un **camino** (*path*) es un paseo sin vértices repetidos. Un **ciclo** (*cycle*) es un paseo cerrado ($u_0=u_k$) de largo al menos 3 cuyos vértices $u_0,\dots,u_{k-1}$ son distintos.

La Línea 1 del metro es un camino: Puerto, Centro, Mirador, San Rafael, Bellavista, de largo 4 y de $3+2+7+2=14$ km. El recorrido C, M, V, C es un ciclo de largo 3, un triángulo. Los libros no se ponen de acuerdo en los nombres: algunos llaman «camino» a lo que aquí es paseo y «camino simple» a lo que aquí es camino. Lo que importa es la definición que esté en uso.

**Lema 8.12**. Si hay un paseo de $u$ a $v$, hay un camino de $u$ a $v$.

**Demostración · [Lema 8.12](https://aaramirez.github.io/matematicas-discretas/08-grafos.html#c08-paseo-camino).** Entre todos los paseos de $u$ a $v$, que hay al menos uno, toma uno de largo mínimo: $u=u_0,\dots,u_k=v$. Si repitiera un vértice, $u_i=u_j$ con $i<j$, se podría borrar el tramo $u_{i+1},\dots,u_j$ y quedaría un paseo de $u$ a $v$ más corto. Contradicción: el paseo mínimo no repite vértices, es un camino.

∎

**Definición 8.13** (conexidad). Un grafo es **conexo** (*connected*) si entre cada par de vértices hay un camino. La relación «$u$ y $v$ están unidos por un camino» es de equivalencia (capítulo 6), y sus clases son las **componentes conexas** (*connected components*). La **distancia** $d(u,v)$ es el largo del camino más corto, y el **diámetro**, la mayor distancia entre dos vértices.

La relación es reflexiva (el camino de largo 0), simétrica (el camino al revés) y transitiva (pegar dos caminos da un paseo, y el lema lo convierte en camino). La ciudad es conexa y su diámetro es 2. Cuando la distancia se mide en kilómetros en lugar de avenidas, el camino más corto lo encuentra el algoritmo de Dijkstra, que se implementa y analiza en [Algoritmos](https://aaramirez.github.io/algoritmos/temario.html).

¿Cuántas aristas necesita, como mínimo, un grafo para ser conexo? La respuesta prepara el capítulo de árboles.

**Proposición 8.14**. Un grafo con $n$ vértices y $m$ aristas tiene al menos $n-m$ componentes conexas. En particular, un grafo conexo con $n$ vértices tiene al menos $n-1$ aristas.

**Demostración · [Proposición 8.14](https://aaramirez.github.io/matematicas-discretas/08-grafos.html#c08-componentes).** **Idea:** agregar una arista une a lo sumo dos componentes.

Por inducción en $m$. Con $m=0$ cada vértice es su propia componente: hay $n$. Supón que vale para $m$ aristas y agrega una arista $uv$ a un grafo $G$ con $m$ aristas y $c\ge n-m$ componentes. Si $u$ y $v$ estaban en la misma componente, nada cambia; si estaban en distintas, esas dos se funden en una y las demás siguen igual. En los dos casos el grafo nuevo tiene al menos $c-1\ge n-(m+1)$ componentes. Para la segunda parte: si $G$ es conexo, $1\ge n-m$, es decir, $m\ge n-1$.

∎

## Grafos bipartitos y la caracterización por ciclos impares

**Definición 8.15** (grafo bipartito). Un grafo $G=(V,E)$ es **bipartito** (*bipartite*) si $V$ se puede partir en dos conjuntos $X$ e $Y$ tales que toda arista tiene un extremo en $X$ y el otro en $Y$. Equivalentemente, si sus vértices se pueden pintar con dos colores sin que una arista una dos vértices del mismo color. El **grafo bipartito completo** $K_{p,q}$ tiene $|X|=p$, $|Y|=q$ y todas las $pq$ aristas entre $X$ e $Y$.

Los grafos bipartitos modelan relaciones entre dos clases de cosas: conductores y rutas, estudiantes y cursos, clientes y productos. El cubo $Q_3$, cuyos vértices son las cadenas de tres bits y cuyas aristas unen cadenas que difieren en un bit, es bipartito: las cadenas con un número par de unos a un lado, las de número impar al otro. Un ciclo de largo par también lo es. Un triángulo no: si $C$ va de un color y $M$ del otro, $V$, vecino de los dos, no tiene color posible. El teorema dice que los ciclos impares son **el único** obstáculo. Lo publicó Dénes König en 1936, en el primer libro de teoría de grafos.

**Lema 8.16**. Todo paseo cerrado de largo impar contiene un ciclo de largo impar.

**Demostración · [Lema 8.16](https://aaramirez.github.io/matematicas-discretas/08-grafos.html#c08-paseo-impar).** Por inducción fuerte en el largo $k$. Un paseo cerrado $u_0,u_1,\dots,u_k=u_0$ de largo impar tiene $k\ge3$, porque un paseo cerrado de largo 1 sería un lazo. Si no repite vértices salvo $u_0=u_k$, es un ciclo impar. Si repite, hay $u_i=u_j$ con $0\le i<j<k$ y $(i,j)\ne(0,k)$. El paseo se parte en dos paseos cerrados: $u_i,\dots,u_j$ y $u_j,\dots,u_k=u_0,\dots,u_i$, de largos $j-i$ y $k-(j-i)$, ambos menores que $k$. Como suman $k$, que es impar, uno de los dos es impar, y por hipótesis de inducción contiene un ciclo impar.

∎

**Teorema 8.17** (König, 1936). Un grafo es bipartito si y solo si no contiene ciclos de largo impar.

**Demostración · [Teorema 8.17](https://aaramirez.github.io/matematicas-discretas/08-grafos.html#c08-konig-bip).** **Idea:** un ciclo alterna lados, así que es par; al revés, se colorea por la paridad de la distancia y una arista mal pintada cerraría un ciclo impar.

($\Rightarrow$) Si $G$ es bipartito con lados $X$ e $Y$, cada arista de un ciclo cambia de lado. Para volver al vértice de partida, el número de cambios tiene que ser par.

($\Leftarrow$) Supón que $G$ no tiene ciclos impares. Basta colorear cada componente por separado, así que supón $G$ conexo. Fija un vértice $r$ y pon

$$
X=\{v: d(r,v)\text{ es par}\},\qquad Y=\{v: d(r,v)\text{ es impar}\}.
$$

Supón que una arista $uv$ une dos vértices del mismo lado: $d(r,u)$ y $d(r,v)$ tienen la misma paridad. Toma un camino más corto de $r$ a $u$, la arista $uv$ y un camino más corto de $v$ a $r$. Es un paseo cerrado de largo $d(r,u)+1+d(r,v)$, que es impar porque la suma de dos números de igual paridad es par. Por el lema anterior, contiene un ciclo impar: contradicción. Entonces toda arista va de $X$ a $Y$ y $G$ es bipartito.

∎

La demostración es un algoritmo: una búsqueda en anchura (*breadth-first search*, BFS) desde cualquier vértice calcula las distancias, pinta por paridad y, si encuentra una arista entre dos vértices de igual paridad, entrega el ciclo impar como certificado. Es lineal en el tamaño del grafo; su implementación está en [Algoritmos](https://aaramirez.github.io/algoritmos/temario.html).

*Diagrama: **La demostración de König, en dibujo.** Se ordenan los vértices por su distancia a un vértice de partida. En el cubo $Q_3$, a la izquierda, cada arista une dos niveles vecinos: pintar los niveles pares de un color y los impares de otro funciona. En la ciudad, a la derecha, partiendo de Centro, hay aristas dentro de un mismo nivel (en rosa), como Mirador–La Vega. Cada una cierra un ciclo impar con los caminos hasta Centro, por ejemplo el triángulo C–M–V: la ciudad no es bipartita.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/08-grafos.html#08-diagrama-6))

> **En la práctica.** **El mapa de una ciudad real, en cinco líneas.** Con OSMnx, una biblioteca de Python creada por Geoff Boeing, `ox.graph_from_place("…", network_type="drive")` descarga de OpenStreetMap la red de calles para autos de una ciudad real y la entrega como multigrafo dirigido de networkx: miles de esquinas como vértices y tramos de calle como arcos, con su largo en metros. Con ese grafo los urbanistas comparan ciudades por su grado medio (cuántas calles salen de cada esquina), su proporción de calles sin salida (vértices de grado 1) y su conexidad. Es el mismo grafo de Ciudad Ejemplo, con mil veces más vértices.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Demuestra que $K_n$ tiene $n(n-1)/2$ aristas usando el lema del apretón de manos.

**Solución.** $K_n$ es $(n-1)$-regular, así que la suma de grados es $n(n-1)=2m$ y $m=n(n-1)/2$.

**Ejercicio 8.2** ★★☆. Demuestra que en todo grafo simple con $n\ge2$ vértices hay dos vértices del mismo grado.

**Pista.** Los grados posibles van de $0$ a $n-1$. ¿Pueden estar el 0 y el $n-1$ a la vez? Usa el principio del palomar del capítulo 3.

**Solución.** Un vértice de grado $n-1$ es vecino de todos, así que no puede haber a la vez uno de grado 0. Los $n$ vértices toman entonces a lo sumo $n-1$ valores de grado, y por el palomar dos coinciden.

**Ejercicio 8.3** ★★☆. El cubo $Q_k$ tiene por vértices las $2^k$ cadenas de $k$ bits, y dos son vecinas si difieren en un bit. Calcula su número de aristas y demuestra que es bipartito.

**Solución.** Es $k$-regular, así que $m=k\,2^k/2=k\,2^{k-1}$. Cada arista cambia un bit, así que cambia la paridad del número de unos: las cadenas con un número par de unos y las de número impar forman los dos lados.

**Ejercicio 8.4** ★★★. Sea $A$ la matriz de adyacencia de un grafo simple. Demuestra que la traza de $A^3$ es seis veces el número de triángulos.

**Solución.** Por la proposición de las potencias, $(A^3)_{ii}$ cuenta los paseos cerrados de largo 3 desde $v_i$. En un grafo simple, un paseo cerrado de largo 3 no puede repetir vértices (no hay lazos), así que recorre un triángulo. Cada triángulo da 6 paseos de ese tipo: 3 vértices de partida por 2 sentidos.

### Prompt para la IA: Revisa mi demostración

```
Te voy a pasar mi demostración de que un grafo sin ciclos impares es bipartito. Revísala paso a paso, dime si uso algún hecho sin justificarlo (por ejemplo, la existencia de los caminos más cortos) y, si falla, dame un grafo concreto donde mi argumento no funciona.
```

## La idea clave

Un grafo guarda solo quién se conecta con quién, y eso basta para responder preguntas de recorridos, redes y conflictos. El grado es la primera herramienta: el lema del apretón de manos, demostrado contando lo mismo de dos maneras, dice que la suma de grados es el doble de las aristas, y de ahí que los vértices impares vengan siempre en número par. Un grafo se guarda en una lista o en una matriz, y las potencias de la matriz cuentan paseos. Dos dibujos pueden ser el mismo grafo, y los invariantes sirven para probar que no lo son, nunca para probar que sí. Por último, un grafo se parte en dos lados exactamente cuando no tiene ciclos impares, y la demostración de König es, a la vez, el algoritmo que lo decide.

## Pruébate

### Pruébate

- **¿Por qué Euler pudo ignorar la forma de la isla y el largo de los puentes?**
  Respuesta: Porque la pregunta (cruzar cada puente una vez) solo depende de qué zona se une con cuál y cuántas veces. Todo lo demás se puede deformar sin cambiar la respuesta.
- **¿Puede una ciudad tener exactamente tres barrios con un número impar de avenidas?**
  Respuesta: No. Por el lema del apretón de manos, la suma de grados es par, así que el número de vértices de grado impar es par.
- **Un grafo tiene 10 vértices y es 3-regular. ¿Cuántas aristas tiene?**
  Respuesta: La suma de grados es 30 = 2m, así que m = 15.
- **¿Qué cuenta la entrada (C, R) de $A^2$ en la ciudad y cuánto vale?**
  Respuesta: El número de paseos de largo 2 de Centro a San Rafael, es decir, sus vecinos comunes: Mirador y La Vega. Vale 2.
- **Dos grafos tienen la misma lista de grados. ¿Son isomorfos?**
  Respuesta: No necesariamente: $K_{3,3}$ y el prisma triangular tienen seis vértices de grado 3, pero el prisma tiene triángulos y $K_{3,3}$ no.
- **¿Por qué la ciudad no es bipartita?**
  Respuesta: Porque tiene ciclos impares, por ejemplo el triángulo Centro–Mirador–La Vega, y un ciclo impar no se puede pintar con dos colores alternados.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el algoritmo de Havel y Hakimi y cómo decide si una lista de números es la lista de grados de algún grafo simple?
   Pista: busca «Havel-Hakimi graphical sequence».
2. ¿Qué significa que un algoritmo sea de tiempo cuasipolinomial, como el de Babai para el isomorfismo?
   Pista: busca «quasi-polynomial time graph isomorphism Babai 2015».
3. ¿Qué es un hipergrafo y para qué sirve cuando una relación une a más de dos objetos a la vez?
4. ¿Qué es la «adyacencia sin índice» (*index-free adjacency*) de las bases de datos de grafos?
   Pista: busca «index-free adjacency graph database».
5. ¿Qué midió Stanley Milgram en 1967 con cartas enviadas entre desconocidos, y qué tiene que ver con el diámetro de un grafo?
   Pista: busca «small world experiment Milgram».

## Para saber más

### Para saber más

- [Solutio problematis ad geometriam situs pertinentis](https://scholarlycommons.pacific.edu/euler-works/53/) · el artículo de Euler sobre los puentes, con traducciones, en el Euler Archive, en inglés y latín
- [Graph Theory, de Reinhard Diestel](https://diestel-graph-theory.com/) · el libro de referencia, con una edición electrónica gratuita, en inglés
- [Mathematics for Computer Science](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/) · el curso del MIT de Lehman, Leighton y Meyer, con su parte de grafos, en inglés
- [Tutorial de networkx](https://networkx.org/documentation/stable/tutorial.html) · cómo crear y consultar grafos en Python, en inglés
- [OSMnx](https://osmnx.readthedocs.io/) · la biblioteca que convierte calles de OpenStreetMap en grafos, en inglés
