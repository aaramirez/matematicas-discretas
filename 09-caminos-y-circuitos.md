---
titulo: "Circuitos de Euler y ciclos de Hamilton"
curso: "Matemáticas discretas"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/matematicas-discretas/09-caminos-y-circuitos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Circuitos de Euler y ciclos de Hamilton

*Recorrer cada avenida una sola vez o pasar por cada barrio una sola vez: las dos preguntas suenan parecidas y son opuestas. La primera se decide contando grados y se resuelve en tiempo lineal; la segunda no tiene un criterio simple y es uno de los problemas difíciles más famosos de la computación.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/matematicas-discretas/09-caminos-y-circuitos.html.

El material de Computación está en proceso de curado: puede tener errores.

## El teorema de Euler, demostrado: cuándo existe un circuito euleriano

Cada madrugada, la barredora de Ciudad Ejemplo sale del depósito en Centro, tiene que pasar por las 14 avenidas principales y volver al depósito. Lo ideal sería no repetir ninguna avenida: 56 km de recorrido, exactamente el largo de la red. ¿Se puede? Es la pregunta de los puentes de Königsberg del capítulo 8, ahora con un camión.

> **Imagínalo así.** Piensa en dibujar una figura sin levantar el lápiz y sin pasar dos veces por la misma línea. La casita con techo en triángulo y una cruz adentro sale, si empiezas en la esquina correcta; otras figuras no salen nunca, por más que lo intentes. Lo que decide es cuántas líneas llegan a cada punto.

**Definición 9.1** (sendero y circuito euleriano). En un grafo o multigrafo $G$, un **sendero euleriano** (*Eulerian trail*) es un sendero que usa cada arista exactamente una vez. Un **circuito euleriano** (*Eulerian circuit*) es un sendero euleriano cerrado, que termina donde empezó. Un grafo con un circuito euleriano se llama **euleriano** (*Eulerian*).

Si un grafo tiene vértices aislados, no estorban: el circuito no necesita visitarlos. Por eso los enunciados piden que el grafo sea conexo **salvo vértices aislados**, es decir, que todas sus aristas estén en una misma componente. Antes del teorema, un lema que también se usa en el capítulo de árboles.

**Lema 9.2**. Si todo vértice de un grafo simple tiene grado al menos 2, el grafo contiene un ciclo.

**Demostración · [Lema 9.2](https://aaramirez.github.io/matematicas-discretas/09-caminos-y-circuitos.html#c09-ciclo).** Toma un camino $P=u_0u_1\dots u_k$ de largo máximo, que existe porque el grafo es finito. El vértice $u_0$ tiene al menos dos vecinos, así que tiene un vecino $w\ne u_1$. Si $w$ no estuviera en $P$, el camino $w\,u_0u_1\dots u_k$ sería más largo que $P$. Entonces $w=u_j$ para algún $j\ge2$, y $u_0u_1\dots u_ju_0$ es un ciclo.

∎

En un multigrafo el lema vale igual: un lazo o un par de aristas paralelas ya forman un ciclo (de largo 1 o 2), y si no hay ninguno, el grafo es simple.

**Teorema 9.3** (Euler, 1736; Hierholzer, 1873). Sea $G$ un multigrafo conexo salvo vértices aislados, con al menos una arista. Entonces $G$ tiene un circuito euleriano si y solo si todos sus vértices tienen grado par.

**Demostración · [Teorema 9.3](https://aaramirez.github.io/matematicas-discretas/09-caminos-y-circuitos.html#c09-euler).** **Idea:** cada pasada por un vértice gasta dos aristas; al revés, se quita un ciclo, se aplica inducción a lo que queda y se empalman los circuitos.

($\Rightarrow$) Recorre el circuito y anota, en cada vértice, las aristas por las que entras y sales. Cada vez que el circuito pasa por un vértice $v$ usa dos aristas distintas que inciden en $v$: una para llegar y otra para irse. El vértice de partida también: la primera salida se empareja con la última llegada. Como cada arista se usa una sola vez, las aristas de $v$ quedan repartidas en parejas, y $\deg(v)$ es par.

($\Leftarrow$) Por inducción fuerte en el número de aristas $m$. Si todos los grados son pares y $m\ge1$, todo vértice no aislado tiene grado al menos 2. Aplicando el lema al subgrafo de los vértices no aislados, hay un ciclo $Z$. Quita las aristas de $Z$: cada vértice de $Z$ pierde exactamente 2 de grado, así que en $G-E(Z)$ todos los grados siguen siendo pares. Cada componente de $G-E(Z)$ que tenga aristas tiene menos aristas que $G$ y, por hipótesis de inducción, un circuito euleriano. Además, cada una de esas componentes toca a $Z$: como $G$ era conexo, alguna arista de $G$ une esa componente con el resto, y esa arista solo pudo estar en $Z$. Ahora recorre $Z$ y, la primera vez que llegues a un vértice de una componente cuyo circuito aún no usaste, recorre ese circuito completo, que vuelve al mismo vértice, y sigue por $Z$. El resultado es un circuito cerrado que usa cada arista de $Z$ y de cada componente exactamente una vez.

∎

*Diagrama: **Las dos mitades de la demostración.** A la izquierda, la mitad «solo si»: cada vez que el recorrido pasa por $v$ entra por una arista y sale por otra, así que las aristas de $v$ se gastan de a dos. A la derecha, la mitad «si», en tres pasos: en un grafo con todos los grados pares se encuentra un ciclo $Z$ (en ámbar); al quitarlo, lo que queda vuelve a tener grados pares y, por inducción, cada pedazo tiene su circuito (los dos triángulos); por último, se empalman esos circuitos en los vértices $b$ y $d$, donde tocan a $Z$.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/09-caminos-y-circuitos.html#09-diagrama-1))

**Corolario 9.4**. Un multigrafo conexo salvo vértices aislados tiene un sendero euleriano que no es cerrado si y solo si tiene exactamente dos vértices de grado impar. En ese caso, el sendero empieza en uno de ellos y termina en el otro.

**Demostración · [Corolario 9.4](https://aaramirez.github.io/matematicas-discretas/09-caminos-y-circuitos.html#c09-sendero).** Si hay un sendero de $u$ a $v$ con $u\ne v$, agrega una arista nueva $uv$: el sendero más esa arista es un circuito euleriano del multigrafo nuevo, que tiene todos los grados pares por el teorema. Al quitar la arista agregada, $u$ y $v$ pierden 1 y quedan impares, y los demás siguen pares. Al revés, si $u$ y $v$ son los únicos impares, agrega la arista $uv$; ahora todos son pares y hay un circuito euleriano, que se puede empezar justo después de la arista nueva. Al quitarla queda un sendero de $u$ a $v$ que usa todas las aristas originales.

∎

Ya se puede responder la pregunta de la barredora. En la ciudad, Puerto, El Prado, Los Cedros y Bellavista tienen grado 3: cuatro vértices impares. No hay circuito euleriano, y tampoco sendero, porque harían falta cero o dos. **La barredora no puede recorrer las 14 avenidas sin repetir ninguna**, empiece donde empiece. Königsberg tenía el mismo problema con sus cuatro zonas de grado impar.

> **Laboratorio interactivo: Recorre cada calle una vez**
>
> Toca un barrio para empezar y luego toca barrios vecinos para avanzar: cada avenida que usas se marca y no se puede volver a usar. Los barrios de grado impar están marcados con un anillo. Prueba en Königsberg, en la ciudad y en la ciudad con dos avenidas duplicadas (las del cartero chino, más abajo): el laboratorio te dice, antes de empezar, si el recorrido es posible y desde dónde.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/09-caminos-y-circuitos.html#09-lab-1

## El algoritmo de Hierholzer

La demostración del teorema no solo dice que el circuito existe: dice cómo construirlo. Euler había enunciado el recíproco sin demostrarlo; la prueba y la construcción son de Carl Hierholzer, que murió en 1871 sin publicarlas. Un colega redactó el artículo a partir de lo que Hierholzer le había contado, y salió en 1873. El algoritmo que lleva su nombre es la demostración puesta en pasos.

*Diagrama: **El algoritmo de Hierholzer.** A la izquierda, el diagrama de flujo: se camina sin repetir aristas hasta atascarse, lo que en un grafo con grados pares solo ocurre en el vértice de partida; mientras queden aristas sin usar, se arranca un ciclo nuevo desde un vértice del circuito que aún tenga aristas libres y se empalma en su lugar. A la derecha, el ejemplo de dos triángulos que comparten el vértice $x$: el primer recorrido desde $a$ vuelve a $a$ sin tocar el segundo triángulo; el segundo ciclo, desde $x$, se inserta donde aparece $x$.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/09-caminos-y-circuitos.html#09-diagrama-2))

¿Por qué el recorrido del paso 1 solo puede atascarse en el vértice de partida? Porque cada vez que el camión entra a un vértice $w\ne v$ por una arista nueva, ha usado un número impar de aristas de $w$ (las parejas completas de las pasadas anteriores más la de llegada). Como $\deg(w)$ es par, queda al menos una libre para salir. Solo en $v$, donde la primera salida dejó un número impar de aristas usadas, el conteo puede cerrarse.

Bien programado, con una pila y un puntero a la próxima arista libre de cada vértice, el algoritmo mira cada arista una sola vez: su tiempo es proporcional al número de aristas, $O(m)$. La versión con pila y su análisis están en [Algoritmos](https://aaramirez.github.io/algoritmos/temario.html). Existe otro método clásico, el de Fleury (1883), que avanza evitando los **puentes** (*bridges*), las aristas cuya eliminación desconecta el grafo; es más intuitivo para hacerlo a mano, pero más lento en una computadora.

> **Laboratorio interactivo: Hierholzer animado**
>
> Elige el grafo y el vértice de partida y pulsa «Un paso». Cada ciclo nuevo aparece de otro color y la lista de abajo muestra el circuito, con el ciclo recién empalmado resaltado. Con «Todo» ves el resultado final. Prueba a empezar desde distintos vértices: el circuito cambia, pero siempre usa cada arista una vez.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/09-caminos-y-circuitos.html#09-lab-2

## El camión de la basura y el problema del cartero chino

Si el circuito euleriano no existe, hay que repetir avenidas. La pregunta cambia: **¿cuál es el recorrido cerrado más corto que pasa por todas las avenidas al menos una vez?** Se la conoce como el **problema del cartero chino** (*Chinese postman problem*) porque la planteó en 1962 el matemático chino Kwan Mei-Ko (Guan Meigu), pensando en un cartero que reparte en todas las calles de su zona y vuelve a la oficina.

La idea es la del corolario: repetir una avenida equivale a agregar al grafo una copia de esa arista, y lo que se busca es la colección de copias más barata que deje todos los grados pares.

**Proposición 9.5**. Sea $G$ un grafo conexo con pesos positivos y sea $I$ el conjunto de sus vértices de grado impar. El recorrido cerrado más corto que usa cada arista al menos una vez mide

$$
w(G)+\min_{\mathcal{M}}\ \sum_{\{u,v\}\in\mathcal{M}} d(u,v),
$$

donde $\mathcal{M}$ recorre los **emparejamientos perfectos** de $I$ (las formas de partir $I$ en parejas) y $d(u,v)$ es la distancia más corta, con pesos, entre $u$ y $v$.

**Demostración · [Proposición 9.5](https://aaramirez.github.io/matematicas-discretas/09-caminos-y-circuitos.html#c09-cartero).** **Idea:** las aristas repetidas forman caminos que unen los vértices impares de a pares.

Todo recorrido cerrado que usa cada arista al menos una vez es un circuito euleriano del multigrafo $G+H$, donde $H$ son las copias extra de las aristas repetidas. Por el teorema de Euler, $G+H$ tiene todos los grados pares, así que en $H$ los vértices de grado impar son exactamente los de $I$. Un grafo en que los impares son $I$ se puede descomponer en $|I|/2$ senderos que unen los vértices de $I$ de a pares, más algunos ciclos: empieza en un vértice impar de $H$, camina sin repetir aristas hasta atascarte, lo que solo puede pasar en otro vértice impar (el argumento de la sección anterior), quita ese sendero y repite. Cada uno de esos senderos mide al menos la distancia entre sus extremos, así que $w(H)$ es al menos el costo de algún emparejamiento de $I$. Al revés, duplicar los caminos más cortos de un emparejamiento de costo mínimo deja todos los grados pares y da un recorrido de esa longitud.

∎

En la ciudad, $I=\{P,D,E,B\}$ y hay tres maneras de emparejar cuatro vértices. Puerto–El Prado y Los Cedros–Bellavista cuestan $8+6=14$ km; Puerto–Bellavista y El Prado–Los Cedros, $6+3=9$ km; Puerto–Los Cedros y El Prado–Bellavista, $11+8=19$ km. La mejor es la segunda: la barredora recorre dos veces la avenida P–B y la avenida D–E, y su ruta mínima mide $56+9=65$ km.

*Diagrama: **El cartero chino en la ciudad.** A la izquierda, el grafo con los cuatro barrios de grado impar resaltados y, en verde, las dos avenidas que se recorren dos veces. Con ellas duplicadas, todos los barrios quedan con grado 4 y hay circuito euleriano. A la derecha, las tres formas de emparejar los barrios impares, con el largo de los caminos más cortos que hay que repetir: la segunda gana con 9 km.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/09-caminos-y-circuitos.html#09-diagrama-3))

Con muchos vértices impares, el número de emparejamientos crece muy rápido: con $2k$ vértices hay $(2k-1)(2k-3)\cdots3\cdot1$, es decir, $945$ con 10 impares y más de 650 millones con 20. Jack Edmonds y Ellis Johnson mostraron en 1973 que el emparejamiento de costo mínimo se encuentra en tiempo polinomial, con el algoritmo de emparejamientos de Edmonds, así que el cartero chino es un problema fácil. Las versiones reales, con calles de un solo sentido, ventanas de horario y varios camiones, se estudian como **ruteo de arcos** (*arc routing*) en [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/temario.html).

### Práctica (en la terminal): La ruta de la barredora

Vas a comprobar que la ciudad no es euleriana, calcular los tres emparejamientos de barrios impares y obtener un recorrido de 65 km con networkx. Entra a la carpeta `discretas`, activa el entorno y verifica que está el archivo `ciudad.py` del capítulo 8.

1. Guarda este programa como `cartero.py`:

```
"""El cartero chino en Ciudad Ejemplo: recorrer cada avenida al menos una vez y volver, con el menor largo.

Usa el grafo de ciudad.py (capítulo 8). Uso: python cartero.py
"""
import networkx as nx
from ciudad import G

print("¿Tiene circuito de Euler?", nx.is_eulerian(G))
impares = [v for v, d in G.degree() if d % 2 == 1]
print("Barrios de grado impar:", impares)

# Las tres maneras de emparejar cuatro barrios impares, con su distancia más corta en km
a, b, c, d = impares
dist = dict(nx.all_pairs_dijkstra_path_length(G, weight="km"))
parejas = [((a, b), (c, d)), ((a, c), (b, d)), ((a, d), (b, c))]
for p in parejas:
    print("Emparejar", p, "cuesta", sum(dist[u][v] for u, v in p), "km extra")
mejor = min(parejas, key=lambda p: sum(dist[u][v] for u, v in p))

# Duplicar los caminos más cortos de la mejor pareja: queda un multigrafo con todos los grados pares
H = nx.MultiGraph(G)
for u, v in mejor:
    camino = nx.dijkstra_path(G, u, v, weight="km")
    for x, y in zip(camino, camino[1:]):
        H.add_edge(x, y, km=G[x][y]["km"])
print("Después de duplicar:", dict(H.degree()))

circuito = list(nx.eulerian_circuit(H, source="C"))
print("Recorrido:", " ".join([circuito[0][0]] + [v for _, v in circuito]))
print("Avenidas recorridas:", len(circuito), " largo:", H.size(weight="km"), "km (las avenidas suman",
      G.size(weight="km"), "km)")
```

2. Córrelo:

```
# Windows
python cartero.py

# macOS y Linux
python3 cartero.py
```

**Qué observar:** `is_eulerian` responde `False` y los barrios impares son P, D, B y E. Los tres emparejamientos cuestan 14, 9 y 19 km. Después de duplicar P–B y D–E todos los grados valen 4, y networkx entrega un circuito de 16 avenidas que sale de C y vuelve a C, con 65 km en total. El orden exacto del recorrido puede cambiar con la versión de networkx: hay muchos circuitos eulerianos y el algoritmo devuelve uno de ellos.

## Ciclos hamiltonianos: los teoremas de Dirac y de Ore

Ahora la pregunta es otra. La empresa del metro quiere una línea circular que pase por **los ocho barrios**, cada uno una sola vez, y vuelva al de partida. No importa cuántas avenidas queden sin usar; importa no repetir barrios.

**Definición 9.6** (ciclo hamiltoniano). Un **ciclo hamiltoniano** (*Hamiltonian cycle*) de un grafo $G$ con $n\ge3$ vértices es un ciclo que pasa por todos los vértices. Un **camino hamiltoniano** (*Hamiltonian path*) es un camino que pasa por todos los vértices. Un grafo con un ciclo hamiltoniano es **hamiltoniano** (*Hamiltonian*).

El nombre viene de William Rowan Hamilton, que en 1857 inventó el «juego icosiano»: recorrer las 20 esquinas de un dodecaedro pasando por cada una una vez y volviendo al inicio. La ciudad es hamiltoniana: C, P, B, R, E, D, V, M y de vuelta a C es un ciclo de 26 km. En total tiene 9 ciclos hamiltonianos distintos (contando una sola vez cada ciclo y su recorrido al revés), y el de 26 km es el más corto.

Para Euler bastaba mirar cada vértice por separado. Para Hamilton no hay un criterio así, pero sí condiciones **suficientes**: si los vértices tienen grados altos, hay tantas aristas que el ciclo no puede faltar.

**Teorema 9.7** (Ore, 1960). Sea $G$ un grafo simple con $n\ge3$ vértices tal que $\deg(u)+\deg(v)\ge n$ para todo par de vértices **no adyacentes** $u,v$. Entonces $G$ es hamiltoniano.

**Demostración · [Teorema 9.7](https://aaramirez.github.io/matematicas-discretas/09-caminos-y-circuitos.html#c09-ore).** **Idea:** si falta el ciclo, hay un camino hamiltoniano entre dos vértices no adyacentes; por el palomar, sus vecinos se cruzan y permiten cerrar el ciclo.

Supón que el teorema es falso y toma un contraejemplo $G$ con $n$ vértices y el mayor número posible de aristas. Agregar aristas no rompe la hipótesis (los grados solo suben), así que agregar cualquier arista que falte a $G$ produce un grafo que cumple la hipótesis, tiene más aristas y, por la elección de $G$, es hamiltoniano. $G$ no es completo, porque $K_n$ con $n\ge3$ es hamiltoniano. Toma dos vértices no adyacentes $u$ y $v$. El grafo $G+uv$ tiene un ciclo hamiltoniano, y ese ciclo usa la arista $uv$, porque $G$ no tiene ninguno. Al quitarla queda un camino hamiltoniano de $G$:

$$
u=v_1,\ v_2,\ \dots,\ v_n=v.
$$

Define $S=\{i\in\{1,\dots,n-1\}: v_1v_{i+1}\in E\}$ y $T=\{i\in\{1,\dots,n-1\}: v_iv_n\in E\}$. Todos los vecinos de $v_1$ están en el camino, así que $|S|=\deg(u)$, y del mismo modo $|T|=\deg(v)$. Entonces $|S|+|T|\ge n$, pero los dos son subconjuntos de un conjunto de $n-1$ elementos: por el palomar, hay un índice $i$ en $S\cap T$. Ese $i$ no es $1$ ni $n-1$, porque $v_1$ y $v_n$ no son adyacentes. El ciclo

$$
v_1,\ v_2,\ \dots,\ v_i,\ v_n,\ v_{n-1},\ \dots,\ v_{i+1},\ v_1
$$

pasa por todos los vértices y usa las aristas $v_iv_n$ y $v_{i+1}v_1$, que existen por la elección de $i$. Es un ciclo hamiltoniano de $G$: contradicción.

∎

*Diagrama: **El cruce de la demostración de Ore.** Arriba, un camino hamiltoniano de $v_1$ a $v_8$, que no son vecinos. Los arcos azules van de $v_1$ a sus vecinos; los morados, de $v_8$ a los suyos. Para $i=3$, $v_1$ es vecino de $v_4$ y $v_3$ es vecino de $v_8$. Abajo, el ciclo que resulta: se corta el camino entre $v_3$ y $v_4$, se usan los dos arcos y el tramo de $v_4$ a $v_8$ se recorre al revés.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/09-caminos-y-circuitos.html#09-diagrama-4))

**Corolario 9.8** (Dirac, 1952). Todo grafo simple con $n\ge3$ vértices y grado mínimo $\delta(G)\ge n/2$ es hamiltoniano.

**Demostración · [Corolario 9.8](https://aaramirez.github.io/matematicas-discretas/09-caminos-y-circuitos.html#c09-dirac).** Para cualquier par de vértices, $\deg(u)+\deg(v)\ge n/2+n/2=n$. Se cumple la hipótesis de Ore.

∎

Gabriel Dirac publicó su teorema en 1952 y Øystein Ore lo generalizó en 1960. Las dos son condiciones suficientes, no necesarias, y la ciudad lo muestra: tiene $n=8$ y grado mínimo 3, menor que 4, así que Dirac no se aplica; Puerto y El Prado no son vecinos y suman $3+3=6<8$, así que Ore tampoco. Y sin embargo la ciudad es hamiltoniana. Un ciclo de 20 vértices, con todos los grados iguales a 2, también lo es. En el otro extremo, el grafo de Petersen tiene 10 vértices, todos de grado 3, es muy simétrico y no tiene ningún ciclo hamiltoniano.

## Por qué Hamilton es difícil: un adelanto de la NP-completitud (en Teoría de la computación)

Encontrar un circuito euleriano cuesta $O(m)$. Para el ciclo hamiltoniano, el método obvio es probar todos los órdenes de los vértices: con $n$ vértices, fijando el de partida y descontando el sentido, hay $(n-1)!/2$ ciclos candidatos. Con los 8 barrios son 2.520; con 20, unos $6\cdot10^{16}$; con 25, más de $3\cdot10^{23}$. Ninguna computadora termina eso.

Hay algoritmos mejores, como el de programación dinámica de Bellman, Held y Karp (1962), que tarda del orden de $n^2 2^n$ pasos, pero siguen siendo exponenciales. Nadie conoce un algoritmo de tiempo polinomial, y hay una razón profunda para sospechar que no existe. Richard Karp demostró en 1972 que decidir si un grafo tiene ciclo hamiltoniano es **NP-completo** (*NP-complete*): pertenece a la clase de problemas cuya solución, una vez que alguien la muestra, se verifica rápido (basta revisar que el ciclo propuesto pase por todos los vértices y use aristas que existen), y además cualquier otro problema de esa clase se traduce a él. Si alguien encontrara un algoritmo polinomial para Hamilton, lo tendría para miles de problemas, y habría resuelto la pregunta abierta de si $\mathrm{P}=\mathrm{NP}$. Las clases P y NP, las reducciones y la demostración del teorema de Cook-Levin se estudian en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html).

*Diagrama: **Dos preguntas parecidas, dos mundos distintos.** A la izquierda, el ciclo hamiltoniano más corto de la ciudad, de 26 km (en ámbar); las avenidas que no usa van punteadas. A la derecha, el grafo de Petersen, que no tiene ninguno aunque todos sus vértices tienen grado 3. La tabla compara los dos problemas: qué recorre cada uno, si hay un criterio simple, qué algoritmo lo resuelve y en qué clase de complejidad está.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/09-caminos-y-circuitos.html#09-diagrama-5))

La versión con pesos, encontrar el ciclo hamiltoniano más corto, es el **problema del viajante** (*traveling salesman problem*, TSP). En la práctica se ataca con dos estrategias. Los resolvedores exactos, como Concorde, combinan programación lineal y ramificación y han resuelto de forma óptima instancias de decenas de miles de ciudades, aunque sin garantía de terminar rápido en cualquier caso. Las heurísticas, como las que usan las empresas de reparto para planificar rutas cada mañana, dan soluciones muy buenas en segundos, sin prometer la óptima. Las dos se tratan en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html) e [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/temario.html).

### Práctica (en la terminal): Fuerza bruta para Hamilton

Vas a buscar todos los ciclos hamiltonianos de la ciudad probando los 5.040 órdenes de siete barrios y a ver cuánto crecería la búsqueda con más barrios. Entra a `discretas` y activa el entorno.

1. Guarda este programa como `hamilton.py`:

```
"""Ciclos de Hamilton en Ciudad Ejemplo por fuerza bruta: probar todos los órdenes de los barrios.

Usa el grafo de ciudad.py (capítulo 8). Uso: python hamilton.py
"""
import itertools
import math
from ciudad import G

barrios = sorted(G.nodes())
inicio, resto = barrios[0], barrios[1:]
ciclos = []
for orden in itertools.permutations(resto):
    if orden[0] > orden[-1]:          # cada ciclo aparece dos veces (un sentido y el otro): nos quedamos con uno
        continue
    ciclo = (inicio,) + orden + (inicio,)
    if all(G.has_edge(u, v) for u, v in zip(ciclo, ciclo[1:])):
        km = sum(G[u][v]["km"] for u, v in zip(ciclo, ciclo[1:]))
        ciclos.append((km, ciclo))

print("Órdenes probados:", math.factorial(len(resto)))
print("Ciclos de Hamilton distintos:", len(ciclos))
for km, ciclo in sorted(ciclos)[:3]:
    print(km, "km:", "-".join(ciclo))
for n in (10, 15, 20, 25):
    print(f"Con {n} barrios habría que probar {math.factorial(n - 1) // 2:,} ciclos".replace(",", "."))
```

2. Córrelo:

```
# Windows
python hamilton.py

# macOS y Linux
python3 hamilton.py
```

**Qué observar:** de 5.040 órdenes, solo 9 son ciclos hamiltonianos, y el más corto mide 26 km (el programa lo escribe empezando por Bellavista, B-P-C-M-V-D-E-R-B, que es el mismo ciclo de la figura). La última parte muestra el crecimiento factorial: con 25 barrios habría que revisar unos $3{,}1\cdot10^{23}$ ciclos. Verificar un ciclo propuesto, en cambio, es una línea del programa: la del `all(...)`.

## Los algoritmos de caminos mínimos están en Algoritmos

Entre el «recorrer todo» de Euler y el «visitar todo» de Hamilton está la pregunta más común de todas: ¿cuál es el camino más corto de un barrio a otro? En la ciudad, de Puerto a Los Cedros, el más corto es P–C–D–E, con $3+5+3=11$ km; los otros candidatos, como P–B–E o P–C–V–D–E, miden 12.

Dos hechos matemáticos sostienen todos los algoritmos para esta pregunta, y los dos se demuestran en una línea. El primero es la **desigualdad triangular** (*triangle inequality*): $d(u,w)\le d(u,v)+d(v,w)$, porque pegar un camino de $u$ a $v$ con uno de $v$ a $w$ da un paseo de $u$ a $w$. El segundo es la **subestructura óptima** (*optimal substructure*): todo tramo de un camino más corto es, a su vez, un camino más corto entre sus extremos, porque si hubiera un atajo para el tramo, también lo habría para el camino entero. En la ciudad, como P–C–D–E es el más corto de P a E, el tramo C–D–E es el más corto de C a E.

*Diagrama: **Caminos mínimos: la pregunta y sus algoritmos.** A la izquierda, el camino más corto de Puerto a Los Cedros, P–C–D–E, de 11 km. A la derecha, cuatro algoritmos clásicos, con el año de su publicación y para qué pregunta sirve cada uno. Cómo funcionan, por qué son correctos y cuánto tardan se estudia en el curso de Algoritmos.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/09-caminos-y-circuitos.html#09-diagrama-6))

Sobre esas dos propiedades se construyen el algoritmo de Edsger Dijkstra (1959), el de Bellman y Ford, el de Floyd y Warshall (1962) y A* (1968), que agrega una estimación de la distancia que falta. Su implementación, sus demostraciones de correctitud y su complejidad son tema de [Algoritmos](https://aaramirez.github.io/algoritmos/temario.html). Los navegadores de rutas usan variantes con preprocesamiento: OSRM, un motor de rutas de código abierto que trabaja sobre los datos de OpenStreetMap, precalcula atajos entre esquinas importantes (las **jerarquías de contracción**, *contraction hierarchies*) para responder en milisegundos sobre redes de millones de vértices.

> **En la práctica.** **De la barredora a la secuenciación del ADN.** Los circuitos eulerianos aparecen donde menos se esperan. Para leer un genoma, las máquinas de secuenciación producen millones de fragmentos cortos de ADN que hay que volver a ensamblar. En 2001, Pavel Pevzner, Haixu Tang y Michael Waterman propusieron ver el ensamblaje como un problema de Euler en un **grafo de De Bruijn** (*de Bruijn graph*): los trozos de largo $k$ son las aristas, y el genoma es un sendero euleriano que las usa todas. Planteado como Hamilton (cada fragmento un vértice) el problema es intratable; planteado como Euler se resuelve en tiempo lineal. Muchos ensambladores modernos de genomas siguen esa idea.

## Ejercicios

**Ejercicio 9.1** ★☆☆. ¿Para qué valores de $n$ tiene $K_n$ un circuito euleriano? ¿Y $K_{p,q}$?

**Solución.** $K_n$ es $(n-1)$-regular y conexo: es euleriano si y solo si $n$ es impar. En $K_{p,q}$ los grados son $q$ (en el lado de tamaño $p$) y $p$: es euleriano si y solo si $p$ y $q$ son pares.

**Ejercicio 9.2** ★★☆. Las 28 fichas de un dominó de doble seis, ¿se pueden poner todas en un círculo, con los números que se tocan iguales?

**Pista.** Haz un multigrafo con vértices 0 a 6: cada ficha $[a|b]$ es una arista entre $a$ y $b$, y las dobles son lazos.

**Solución.** Sí. Cada vértice tiene 6 aristas hacia los otros números más un lazo, que cuenta 2: grado 8, par. El multigrafo es conexo y, por el teorema de Euler, tiene un circuito euleriano, que es justamente el círculo de fichas.

**Ejercicio 9.3** ★★☆. Demuestra que $K_{p,q}$ con $p\ne q$ no tiene ciclo hamiltoniano.

**Solución.** Un ciclo en un grafo bipartito alterna lados, así que usa tantos vértices de un lado como del otro. Un ciclo hamiltoniano usaría los $p$ de un lado y los $q$ del otro, lo que obliga a $p=q$.

**Ejercicio 9.4** ★★★. Muestra que la cota de Dirac no se puede bajar: para cada $n$ impar $n=2k+1\ge3$, da un grafo con grado mínimo $k=(n-1)/2$ que no sea hamiltoniano.

**Solución.** Dos copias de $K_{k+1}$ que comparten un solo vértice. Tiene $2(k+1)-1=n$ vértices y grado mínimo $k$. El vértice compartido es un **vértice de corte**: un ciclo que pase por los dos lados tendría que atravesarlo dos veces, así que no hay ciclo hamiltoniano.

### Prompt para la IA: Otro ejemplo de Ore

```
Dame un grafo de 6 vértices que cumpla la condición de Ore pero no la de Dirac, y recorre conmigo la demostración de Ore paso a paso sobre ese grafo: el camino hamiltoniano, los conjuntos S y T y el índice que cierra el ciclo.
```

## La idea clave

Euler se decide contando grados; Hamilton no tiene un criterio tan simple. Un grafo conexo tiene un circuito que usa cada arista una vez exactamente cuando todos sus grados son pares, y la demostración, quitar un ciclo, aplicar inducción y empalmar, es el algoritmo de Hierholzer, de tiempo lineal. Cuando hay vértices impares, el cartero chino repite el conjunto más barato de caminos que los une de a pares: en Ciudad Ejemplo, 9 km extra para un recorrido de 65. Visitar cada vértice una vez es otra historia: Dirac y Ore dan condiciones suficientes con una demostración elegante de palomar, pero decidir el caso general es NP-completo, y la diferencia entre los dos problemas es la frontera entre lo fácil y lo difícil que estudia la teoría de la computación.

## Pruébate

### Pruébate

- **¿Por qué la barredora de la ciudad no puede recorrer las 14 avenidas sin repetir ninguna, ni siquiera terminando en otro barrio?**
  Respuesta: Porque hay cuatro barrios de grado impar (P, D, E y B). Un circuito euleriano exige cero impares y un sendero euleriano, exactamente dos.
- **En el algoritmo de Hierholzer, ¿por qué el primer recorrido solo puede atascarse en el vértice de partida?**
  Respuesta: Porque al llegar a cualquier otro vértice se ha usado un número impar de sus aristas y su grado es par: siempre queda una libre para salir.
- **Si en la ciudad se cerrara la avenida E–B, ¿qué barrios quedarían impares y existiría un sendero euleriano?**
  Respuesta: Los Cedros y Bellavista bajan a grado 2, así que solo quedan impares Puerto y El Prado. Con exactamente dos impares hay un sendero euleriano de Puerto a El Prado (o al revés).
- **¿Por qué el cartero chino de la ciudad repite P–B y D–E y no otro par de avenidas?**
  Respuesta: Porque emparejar P con B y D con E cuesta 6 + 3 = 9 km, menos que los otros dos emparejamientos (14 y 19 km).
- **La ciudad no cumple las hipótesis de Dirac ni de Ore. ¿Significa que no es hamiltoniana?**
  Respuesta: No: los dos teoremas dan condiciones suficientes, no necesarias. La ciudad tiene 9 ciclos hamiltonianos.
- **¿Qué es lo fácil y qué es lo difícil en el problema del ciclo hamiltoniano?**
  Respuesta: Verificar un ciclo propuesto es fácil (revisar que pase por todos los vértices con aristas que existen); encontrarlo no tiene algoritmo polinomial conocido, porque el problema es NP-completo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo resolvió Leonard Adleman en 1994 un problema de camino hamiltoniano de siete vértices usando moléculas de ADN en un tubo de ensayo?
   Pista: busca «Adleman 1994 DNA computing Hamiltonian path».
2. ¿Qué dice la notación $O(m)$ y por qué se usa para comparar algoritmos sin medir segundos?
   Pista: busca «notación O grande análisis de algoritmos».
3. ¿Qué es la programación lineal y cómo la usa el resolvedor Concorde para el problema del viajante?
   Pista: busca «Concorde TSP cutting planes linear programming».
4. ¿Qué condición sobre grados de entrada y de salida hace falta para que un dígrafo tenga un circuito euleriano?
   Pista: busca «Eulerian circuit directed graph in-degree out-degree».
5. ¿Qué es el «problema del cartero rural» y por qué, a diferencia del chino, es NP-difícil?
   Pista: busca «rural postman problem NP-hard».

## Para saber más

### Para saber más

- [Algoritmos de Euler en networkx](https://networkx.org/documentation/stable/reference/algorithms/euler.html) · is_eulerian, eulerian_circuit y eulerize, con sus referencias, en inglés
- [The Traveling Salesman Problem (Concorde)](https://www.math.uwaterloo.ca/tsp/) · el sitio de William Cook sobre el problema del viajante, con la historia y los récords, en inglés
- [Graph Theory, de Reinhard Diestel](https://diestel-graph-theory.com/) · los capítulos sobre circuitos eulerianos y ciclos hamiltonianos, en inglés
- [Mathematics for Computer Science](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/) · el curso del MIT con sus clases de grafos, recorridos y emparejamientos, en inglés
