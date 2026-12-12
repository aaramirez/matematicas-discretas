---
titulo: "Coloración, planaridad y emparejamientos"
curso: "Matemáticas discretas"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Coloración, planaridad y emparejamientos

*¿Cuántas fases necesita el semáforo de Centro? ¿Se puede dibujar la ciudad sin que dos avenidas se crucen? ¿Se puede dar a cada conductor una ruta que sepa manejar? Tres preguntas sobre conflictos, dibujos y parejas que se responden con teoremas: Brooks, Euler, Kuratowski, los cuatro colores, Hall y König.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html.

El material de Computación está en proceso de curado: puede tener errores.

## Las fases del semáforo: coloración de vértices y número cromático

En el cruce de Centro se encuentran cuatro avenidas: las que llegan desde Puerto, El Prado, Mirador y La Vega. La oficina de movilidad tiene que programar el semáforo. Un auto que viene de Puerto y sigue recto no puede tener luz verde al mismo tiempo que uno que viene de Mirador y también sigue recto: sus trayectorias se cruzan. Cada combinación de movimientos que pueden ir juntos es una **fase** del semáforo, y cada fase extra alarga la espera de todos. ¿Cuántas fases hacen falta como mínimo?

> **Imagínalo así.** Piensa en armar el horario de exámenes de una facultad. Dos materias que comparten estudiantes no pueden rendirse el mismo día. Si pintas cada materia con el color de su día, la regla es simple: dos materias en conflicto, colores distintos. La pregunta es cuántos días, es decir, cuántos colores, bastan.

El modelo es un **grafo de conflictos** (*conflict graph*): un vértice por movimiento y una arista entre dos movimientos que se cruzan. En el cruce hay ocho movimientos, si se dejan aparte los giros a la derecha, que casi no chocan con nada: desde cada lado, seguir recto (r) o girar a la izquierda (i). Los que van de norte a sur chocan con todos los que van de este a oeste, y cada giro a la izquierda corta al que viene de frente y sigue recto. Son 20 conflictos.

*Diagrama: **El cruce y su grafo de conflictos.** A la izquierda, el esquema del cruce de Centro con los ocho movimientos (Nr: desde Puerto, recto; Ni: desde Puerto, gira a la izquierda, y así con S, E y O). A la derecha, el grafo de conflictos: cada vértice tiene el color de su fase. En rosa, cuatro movimientos que chocan todos entre sí: no puede haber menos de cuatro fases.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#11-diagrama-1))

**Definición 11.1** (coloración y número cromático). Una **coloración** (*coloring*) propia de un grafo $G$ con $k$ colores es una función $c:V\to\{1,\dots,k\}$ tal que $c(u)\ne c(v)$ para toda arista $uv$. Si existe, $G$ es **$k$-coloreable** (*$k$-colorable*). El **número cromático** (*chromatic number*) $\chi(G)$ es el menor $k$ con el que $G$ es $k$-coloreable.

Cada color es un conjunto de vértices sin aristas entre ellos, un **conjunto independiente** (*independent set*): en el semáforo, una fase. Algunos números cromáticos salen enseguida: $\chi(K_n)=n$, porque todos chocan con todos; un grafo con al menos una arista es bipartito exactamente cuando $\chi=2$ (capítulo 8); un ciclo impar necesita 3. La ciudad tiene triángulos, así que $\chi\ge3$, y 3 colores alcanzan: {Centro, San Rafael}, {Puerto, La Vega, Los Cedros} y {Mirador, El Prado, Bellavista}.

**Proposición 11.2**. Sea $\omega(G)$ el tamaño de la mayor **camarilla** (*clique*), un conjunto de vértices todos vecinos entre sí, y $\alpha(G)$ el del mayor conjunto independiente. Entonces $\chi(G)\ge\omega(G)$ y $\chi(G)\ge n/\alpha(G)$.

**Demostración · [Proposición 11.2](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#c11-cotas-inf).** Los vértices de una camarilla necesitan colores distintos entre sí. Y en una coloración con $k$ colores, cada color es un conjunto independiente con a lo sumo $\alpha(G)$ vértices, así que $n\le k\,\alpha(G)$.

∎

En el semáforo, los movimientos Ni, Sr, Ei y Or forman una camarilla de 4: $\chi\ge4$. Y cuatro fases alcanzan, de dos maneras distintas: **giros protegidos**, {Nr, Sr}, {Ni, Si}, {Er, Or}, {Ei, Oi}, o **fases por acceso**, en que cada lado tiene su turno con recto y giro juntos. El semáforo de Centro necesita exactamente 4 fases. Si se prohibieran los giros a la izquierda, quedarían cuatro movimientos y un grafo bipartito: bastarían 2.

> **Laboratorio interactivo: Las fases del semáforo**
>
> Toca un movimiento para cambiarle el color (la fase). Las aristas en conflicto con colores iguales se marcan en naranja. Busca el mínimo de fases y compáralo con la camarilla resaltada. Después prueba el algoritmo voraz con distintos órdenes y quita los giros a la izquierda para ver cuántas fases bastan.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#11-lab-1

La coloración de grafos está en muchos lugares de la tecnología. Un compilador que decide qué variables del programa guarda en los pocos registros del procesador arma el grafo de las variables que están «vivas» al mismo tiempo y lo colorea con tantos colores como registros: es la **asignación de registros por coloración** (*graph-coloring register allocation*), que propuso Gregory Chaitin en 1981 y se estudia en [Compiladores](https://aaramirez.github.io/compiladores/temario.html). Las redes Wi-Fi vecinas que se interfieren deben usar canales distintos, y un sudoku es una coloración con 9 colores de un grafo de 81 vértices.

## Cotas y el algoritmo voraz; el teorema de Brooks

Decidir si un grafo es 3-coloreable es NP-completo, como el ciclo hamiltoniano del capítulo 9. En la práctica se usan cotas y heurísticas. La más simple es el **algoritmo voraz** (*greedy coloring*): se ordenan los vértices $v_1,\dots,v_n$ y a cada uno, en orden, se le da el menor color que no use ninguno de sus vecinos ya pintados.

**Proposición 11.3**. Si $\Delta(G)$ es el grado máximo, el algoritmo voraz usa a lo sumo $\Delta(G)+1$ colores, con cualquier orden. En consecuencia, $\chi(G)\le\Delta(G)+1$.

**Demostración · [Proposición 11.3](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#c11-voraz).** Cuando le toca a $v_i$, sus vecinos ya pintados son a lo sumo $\deg(v_i)\le\Delta$, así que ocupan a lo sumo $\Delta$ colores, y entre $1,\dots,\Delta+1$ siempre queda uno libre.

∎

La cota es justa para $K_n$ ($\Delta=n-1$, $\chi=n$) y para los ciclos impares ($\Delta=2$, $\chi=3$). Pero el voraz puede equivocarse mucho según el orden.

*Diagrama: **El orden importa.** El mismo grafo bipartito, ocho vértices con cada $a_i$ unido a cada $b_j$ salvo $j=i$, pintado con dos órdenes. Con $a_1,b_1,a_2,b_2,\dots$, cada pareja $a_i,b_i$, que no son vecinos, recibe un color nuevo: 4 colores. Si primero van todos los $a$, bastan 2. Con $2k$ vértices el mal orden usa $k$ colores aunque $\chi=2$.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#11-diagrama-2))

Una heurística conocida es la de Welsh y Powell (1967): pintar de mayor a menor grado. No garantiza el óptimo, pero suele andar bien. Lo que sí está garantizado es que solo dos familias alcanzan la cota $\Delta+1$.

**Teorema 11.4** (Brooks, 1941). Si $G$ es conexo y no es un grafo completo ni un ciclo impar, entonces $\chi(G)\le\Delta(G)$.

**Demostración · [Teorema 11.4](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#c11-brooks).** **Idea:** si el voraz pinta al final un vértice que tiene un vecino de sobra, ese vértice encuentra un color libre entre $\Delta$; el truco es ordenar para que cada vértice tenga un vecino que viene después.

Si $\Delta\le2$, $G$ es un camino o un ciclo par, y bastan $\Delta$ colores. Supón $\Delta\ge3$.

*Caso no regular.* Hay un vértice $r$ con $\deg(r)<\Delta$. Ordena los vértices de mayor a menor distancia a $r$, con $r$ al final. Todo vértice $u\ne r$ tiene un vecino más cerca de $r$ (el siguiente en un camino más corto), que en el orden viene después. Cuando el voraz pinta $u$, a lo sumo $\Delta-1$ vecinos están pintados: queda un color libre entre $\Delta$. Para $r$, al final, sus vecinos son menos de $\Delta$. Bastan $\Delta$ colores.

*Caso regular.* La idea es la misma, pero ahora el último vértice $r$ tiene $\Delta$ vecinos, y hace falta que dos de ellos tengan el mismo color. László Lovász mostró en 1975 que, si $G$ es $\Delta$-regular, no completo y cada vértice deja el grafo conexo al quitarlo, siempre hay un vértice $r$ con dos vecinos $a,b$ no adyacentes tales que $G-\{a,b\}$ sigue conexo. Se pintan $a$ y $b$ primero, los dos con el color 1, y el resto en orden de mayor a menor distancia a $r$ dentro de $G-\{a,b\}$, con $r$ al final: cada vértice anterior tiene un vecino posterior, y $r$ ve a lo sumo $\Delta-1$ colores entre sus vecinos. Si algún vértice desconecta el grafo al quitarlo, se pinta cada pedazo por separado (cada pedazo, con ese vértice, ya no es regular) y se permutan los colores para que coincidan en él. La demostración del lema de Lovász, un análisis de casos sobre la conexidad del grafo, está en el libro de Diestel, en «Para saber más».

∎

## Grafos planos y la fórmula de Euler V − E + F = 2

Las avenidas de una ciudad se cruzan en las esquinas, que son los vértices. Si dos avenidas se cruzaran sin esquina, haría falta un puente o un túnel. El mapa de Ciudad Ejemplo se dibuja sin cruces (figura 2 del capítulo 8): es un grafo plano.

**Definición 11.5** (grafo plano y caras). Un grafo es **plano** o **planar** (*planar*) si se puede dibujar en el plano sin que sus aristas se crucen fuera de los vértices; ese dibujo es una **inmersión plana** (*plane embedding*). Las regiones en que el dibujo parte el plano son las **caras** (*faces*); una de ellas, la **cara exterior** (*outer face*), no está acotada.

**Teorema 11.6** (fórmula de Euler). Si un grafo plano conexo, dibujado sin cruces, tiene $V$ vértices, $E$ aristas y $F$ caras, entonces

$$
V-E+F=2.\tag{11.1}
$$

**Demostración · [Teorema 11.6](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#c11-euler-f).** **Idea:** quitar aristas de ciclos hasta llegar a un árbol, viendo que $V-E+F$ no cambia.

Por inducción en $E$. Si el grafo no tiene ciclos es un árbol: $E=V-1$ y hay una sola cara, porque un árbol no encierra ninguna región, así que $V-(V-1)+1=2$. Si tiene un ciclo, toma una arista $e$ de ese ciclo. En el dibujo, el ciclo es una curva cerrada que separa el plano en un adentro y un afuera (es el teorema de la curva de Jordan), así que las dos caras a los lados de $e$ son distintas: una adentro y otra afuera. Al quitar $e$, esas dos caras se funden en una, y el grafo sigue conexo porque $e$ estaba en un ciclo. Quedan $V$ vértices, $E-1$ aristas y $F-1$ caras, y por hipótesis de inducción $V-(E-1)+(F-1)=2$, que es la misma cuenta.

∎

En la ciudad: 8 barrios, 14 avenidas y 8 caras, contando la exterior: $8-14+8=2$.

*Diagrama: **Las caras de la ciudad.** Cada región entre avenidas tiene un color, un nombre y el número de aristas que la rodean: cinco triángulos, dos cuadriláteros y la cara exterior, de cinco aristas. Como cada avenida separa exactamente dos caras, la suma de esos números es $2E=28$.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#11-diagrama-3))

Esa suma da la herramienta que sigue. Si $G$ es simple, con $V\ge3$, cada cara está rodeada por al menos 3 aristas, y cada arista toca a lo sumo dos caras.

**Corolario 11.7**. Si $G$ es un grafo plano simple con $V\ge3$, entonces $E\le3V-6$. Si además no tiene triángulos, $E\le2V-4$. En particular, todo grafo plano simple tiene un vértice de grado a lo sumo 5.

**Demostración · [Corolario 11.7](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#c11-cota-plana).** Basta probarlo para $G$ conexo: si no lo es, se agregan aristas entre componentes sin crear cruces y la cota para el grafo grande implica la del chico. Contando pares (cara, arista del borde), $3F\le2E$; reemplazando $F=2-V+E$ queda $3(2-V+E)\le2E$, es decir, $E\le3V-6$. Sin triángulos, cada cara tiene al menos 4 aristas: $4F\le2E$ da $E\le2V-4$. Si todos los grados fueran al menos 6, la suma de grados sería $2E\ge6V$, contra $E\le3V-6$.

∎

Decidir si un grafo es plano no exige probar dibujos: John Hopcroft y Robert Tarjan publicaron en 1974 un algoritmo de tiempo lineal, y networkx usa una variante, la prueba izquierda-derecha. Los diseñadores de **circuitos impresos** (*printed circuit boards*, PCB) y de chips enfrentan la misma pregunta: las pistas de cobre de una capa no pueden cruzarse, y cada grafo no plano obliga a usar más capas.

## K₅ y K₃,₃: el teorema de Kuratowski

Hay un acertijo viejo: tres casas y tres servicios (agua, luz y gas), y hay que unir cada casa con cada servicio sin que dos tuberías se crucen. Es el grafo bipartito completo $K_{3,3}$, y no se puede.

**Proposición 11.8**. $K_5$ y $K_{3,3}$ no son planos.

**Demostración · [Proposición 11.8](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#c11-k5k33).** $K_5$ tiene $V=5$ y $E=10>3\cdot5-6=9$. $K_{3,3}$ es bipartito, así que no tiene triángulos (capítulo 8), y tiene $V=6$, $E=9>2\cdot6-4=8$. Los dos violan el corolario.

∎

*Diagrama: **Los dos obstáculos.** $K_5$ y $K_{3,3}$ tienen más aristas de las que la fórmula de Euler permite, y siempre queda al menos un cruce (en rosa). A la derecha, una **subdivisión** de $K_{3,3}$: el mismo grafo con algunas aristas partidas por vértices nuevos de grado 2 (en ámbar). Partir una arista no cambia si el dibujo puede hacerse sin cruces.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#11-diagrama-4))

Una **subdivisión** (*subdivision*) de un grafo se obtiene reemplazando aristas por caminos. Si $H$ no es plano, ninguna subdivisión de $H$ lo es (el camino se dibujaría donde iba la arista), y ningún grafo que contenga una subdivisión de $H$ lo es. El teorema sorprendente es que no hay más obstáculos.

**Teorema 11.9** (Kuratowski, 1930). Un grafo es plano si y solo si no contiene una subdivisión de $K_5$ ni de $K_{3,3}$ como subgrafo.

La dirección «solo si» acaba de demostrarse. La otra, que todo grafo no plano esconde uno de los dos, es larga y se encuentra completa en el libro de Diestel. Kazimierz Kuratowski la publicó en 1930; en 1937 Klaus Wagner dio una versión con **menores** (*minors*): un grafo es plano si y solo si no tiene a $K_5$ ni a $K_{3,3}$ como menor. El grafo de Petersen del capítulo 9 no es plano: contiene una subdivisión de $K_{3,3}$. El teorema da además un **certificado** verificable: cuando networkx dice que un grafo no es plano, puede entregar la subdivisión que lo prueba.

> **Laboratorio interactivo: Desenreda el grafo**
>
> Arrastra los vértices para quitar los cruces; el contador muestra cuántos quedan. Cuando llegues a cero, el laboratorio cuenta las caras y verifica $V-E+F=2$. En $K_5$, $K_{3,3}$ y Petersen nunca llegarás: pulsa «Mostrar el obstáculo» para ver la subdivisión de $K_5$ o de $K_{3,3}$ que lo impide.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#11-lab-2

## El teorema de los cuatro colores y la primera demostración por computadora

En 1852, Francis Guthrie, coloreando un mapa de los condados de Inglaterra, notó que le bastaban cuatro colores para que dos condados vecinos nunca tuvieran el mismo. ¿Bastan siempre? Un mapa se convierte en un grafo plano poniendo un vértice por región y una arista entre regiones con frontera común: la pregunta es si todo grafo plano tiene $\chi\le4$.

**Teorema 11.10** (de los cuatro colores, Appel y Haken, 1976). Todo grafo plano es 4-coloreable.

Su historia es la de un teorema que se resistió más de un siglo. Alfred Kempe publicó una demostración en 1879, que se aceptó durante once años, hasta que Percy Heawood encontró en 1890 un error. Con la idea de Kempe, Heawood sí demostró que bastan cinco colores. Kenneth Appel y Wolfgang Haken, en 1976, redujeron el problema a revisar casi 2.000 configuraciones y lo hicieron con una computadora, en más de mil horas de cálculo: fue la primera demostración importante que nadie podía verificar a mano, y desató una discusión sobre qué es una demostración. En 1997, Neil Robertson, Daniel Sanders, Paul Seymour y Robin Thomas dieron una prueba más ordenada, con 633 configuraciones, y en 2005 Georges Gonthier la verificó por completo con el **asistente de demostraciones** (*proof assistant*) Coq: hoy no hace falta confiar en un programa de 1976, sino en un verificador pequeño y revisado. Los asistentes como Coq (ahora Rocq) y Lean se tratan en [Lógica simbólica](https://aaramirez.github.io/logica-simbolica/temario.html).

La versión de cinco colores sí cabe aquí, completa.

**Teorema 11.11** (de los cinco colores, Heawood, 1890). Todo grafo plano simple es 5-coloreable.

**Demostración · [Teorema 11.11](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#c11-cinco).** **Idea:** quitar un vértice de grado a lo sumo 5, colorear el resto y, si sus cinco vecinos usan los cinco colores, liberar uno intercambiando colores en una cadena.

Por inducción en $V$; con $V\le5$ es obvio. Por el corolario hay un vértice $v$ con $\deg(v)\le5$. Por hipótesis de inducción, $G-v$ tiene una coloración con 5 colores. Si los vecinos de $v$ usan a lo sumo 4 colores, a $v$ le queda uno. Si no, $v$ tiene cinco vecinos $v_1,\dots,v_5$, en ese orden alrededor de $v$ en el dibujo, con colores $1,\dots,5$.

Llama **cadena de Kempe** (*Kempe chain*) $H_{13}$ a la componente conexa que contiene a $v_1$ del subgrafo formado por los vértices de colores 1 y 3. Si $v_3\notin H_{13}$, intercambia los colores 1 y 3 en $H_{13}$: la coloración sigue siendo propia (dentro de la cadena se cambian los dos a la vez, y fuera ningún vecino tiene color 1 o 3 sin estar en ella), $v_1$ pasa a tener color 3, $v_3$ conserva el 3, y el color 1 queda libre para $v$.

Si $v_3\in H_{13}$, hay un camino de $v_1$ a $v_3$ con colores 1 y 3. Junto con $v$ forma una curva cerrada, y como los vecinos están en orden alrededor de $v$, esa curva deja a $v_2$ de un lado y a $v_4$ del otro (de nuevo el teorema de la curva de Jordan). Toda cadena de colores 2 y 4 que salga de $v_2$ tendría que cruzar la curva para llegar a $v_4$, y no puede: en un grafo plano solo se cruza por un vértice, y los de la curva tienen colores 1 o 3 (o son $v$, que no está pintado). Entonces $v_4$ no está en la cadena $H_{24}$ de $v_2$; intercambia 2 y 4 en ella y el color 2 queda libre para $v$.

∎

*Diagrama: **Cuatro colores: la historia y el paso clave.** Arriba, los hitos de 1852 a 2005. Abajo, el argumento de las cadenas de Kempe: el vértice $v$ y sus cinco vecinos, que usan los cinco colores. La cadena de colores 1 y 3 que sale de $v_1$ llega a $v_3$ y, con $v$, encierra a $v_2$ y deja afuera a $v_4$: la cadena de colores 2 y 4 no puede unirlos, y se intercambian esos dos colores.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#11-diagrama-5))

## Emparejamientos: el teorema de Hall y el de König

La empresa de buses de Ciudad Ejemplo tiene cinco conductores, c1 a c5, y cada mañana cinco rutas que cubrir, R1 a R5. No todos pueden manejar todas: cada ruta pide un tipo de bus y una habilitación. ¿Se puede dar a cada conductor una ruta distinta que sepa manejar?

**Definición 11.12** (emparejamiento). Un **emparejamiento** (*matching*) en un grafo es un conjunto de aristas sin vértices en común. Un vértice que toca una arista del emparejamiento está **cubierto** (*saturated*). En un grafo bipartito con lados $X$ e $Y$, un emparejamiento **cubre $X$** si cubre todos sus vértices, y es **perfecto** (*perfect*) si cubre todos los vértices del grafo. Para $S\subseteq X$, $N(S)$ es el conjunto de vecinos de los vértices de $S$.

Una condición necesaria es evidente: si un grupo de $k$ conductores sabe manejar, entre todos, menos de $k$ rutas, alguno se queda sin ruta. En la ciudad, c1, c2 y c3 solo saben manejar R1 y R2: tres conductores para dos rutas. Philip Hall demostró en 1935 que esa es la **única** obstrucción.

**Teorema 11.13** (Hall, 1935). Un grafo bipartito con lados $X$ e $Y$ tiene un emparejamiento que cubre $X$ si y solo si $|N(S)|\ge|S|$ para todo $S\subseteq X$.

**Demostración · [Teorema 11.13](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#c11-hall).** **Idea:** si todos los grupos tienen holgura, se empareja cualquier vértice y se aplica inducción; si algún grupo está justo, se resuelve ese grupo por separado y después el resto.

La necesidad es la observación anterior: los vértices de $S$ van a parar a vértices distintos de $N(S)$. Para la suficiencia, por inducción en $|X|$; con $|X|=1$ es claro. Hay dos casos.

*Caso 1: $|N(S)|\ge|S|+1$ para todo $S$ con $\varnothing\ne S\subsetneq X$.* Toma cualquier $x\in X$ y un vecino $y$ (existe, porque $|N(\{x\})|\ge1$). Quita $x$ e $y$. En el grafo que queda, cada $S\subseteq X\setminus\{x\}$ no vacío perdió a lo sumo un vecino, $y$, así que sigue teniendo $|N(S)|\ge|S|$. Por inducción hay un emparejamiento que cubre $X\setminus\{x\}$, y con la arista $xy$ se cubre $X$.

*Caso 2: hay un $S_0$ con $\varnothing\ne S_0\subsetneq X$ y $|N(S_0)|=|S_0|$.* El grafo entre $S_0$ y $N(S_0)$ cumple la condición de Hall (los vecinos de un $S\subseteq S_0$ están todos en $N(S_0)$), así que por inducción tiene un emparejamiento que cubre $S_0$, y usa todo $N(S_0)$. En el grafo entre $X\setminus S_0$ e $Y\setminus N(S_0)$, sea $S\subseteq X\setminus S_0$. Los vecinos de $S\cup S_0$ en el grafo original son $N(S_0)$ más los vecinos de $S$ fuera de $N(S_0)$, así que

$$
|N(S)\setminus N(S_0)|=|N(S\cup S_0)|-|N(S_0)|\ \ge\ |S|+|S_0|-|S_0|=|S|.
$$

Ese grafo también cumple Hall y, por inducción, tiene un emparejamiento que cubre $X\setminus S_0$. Los dos emparejamientos no comparten vértices y juntos cubren $X$.

∎

Cuando no hay emparejamiento perfecto, la pregunta es cuántas parejas se pueden formar. La respuesta tiene una pareja dual: un **cubrimiento por vértices** (*vertex cover*) es un conjunto de vértices que toca todas las aristas. Cada arista de un emparejamiento necesita su propio vértice del cubrimiento, así que el máximo emparejamiento es a lo sumo el mínimo cubrimiento. En los grafos bipartitos son iguales.

**Teorema 11.14** (König, 1931). En un grafo bipartito, el tamaño de un emparejamiento máximo es igual al de un cubrimiento por vértices mínimo.

**Demostración · [Teorema 11.14](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#c11-konig).** Sea $C$ un cubrimiento mínimo, con $A=C\cap X$ y $B=C\cap Y$. Veamos que el grafo entre $A$ e $Y\setminus B$ cumple Hall. Si un $S\subseteq A$ tuviera menos de $|S|$ vecinos en $Y\setminus B$, el conjunto $(C\setminus S)\cup\big(N(S)\setminus B\big)$ también cubriría todas las aristas (las que salían de $S$ ahora las cubre $B$ o $N(S)\setminus B$) y sería más chico que $C$. Entonces hay un emparejamiento que cubre $A$ con vértices de $Y\setminus B$. Por el mismo argumento, hay otro que cubre $B$ con vértices de $X\setminus A$. Los dos no comparten vértices, y juntos tienen $|A|+|B|=|C|$ aristas. Como ningún emparejamiento supera a un cubrimiento, es máximo.

∎

*Diagrama: **Hall y König con los conductores.** A la izquierda, el grupo $S=\{c1,c2,c3\}$ y sus rutas posibles, $N(S)=\{R1,R2\}$: la condición de Hall falla y no hay forma de dar ruta a los cinco. A la derecha, la mejor respuesta posible: 4 parejas (en verde) y un cubrimiento de 4 vértices (en ámbar) que toca todas las líneas. Por König, como los dos miden 4, ninguno se puede mejorar.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#11-diagrama-6))

Las dos demostraciones son, en el fondo, el mismo algoritmo: buscar **caminos aumentantes** (*augmenting paths*), que alternan aristas fuera y dentro del emparejamiento y permiten agregar una pareja. El algoritmo de John Hopcroft y Richard Karp (1973) lo hace en tiempo $O(E\sqrt V)$; con pesos, el **método húngaro** (*Hungarian method*) de Harold Kuhn (1955), que honra a König y a Jenő Egerváry, encuentra la asignación de menor costo. Su análisis está en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html), y los problemas de asignación con muchas restricciones, en [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/temario.html).

> **Laboratorio interactivo: La condición de Hall**
>
> Toca un conductor y luego una ruta para agregar o quitar la línea «sabe manejarla». El laboratorio calcula un emparejamiento máximo (en verde) y, si no cubre a todos los conductores, resalta un grupo $S$ con menos rutas que conductores. Prueba a habilitar a c1 para R4: ¿desaparece el obstáculo?
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html#11-lab-3

### Práctica (en la terminal): Semáforos, planos y conductores en Python

Vas a calcular el número cromático del semáforo y de la ciudad, comprobar la planaridad con los testigos de Kuratowski y resolver el emparejamiento de conductores con Hopcroft-Karp y König. Entra a `discretas`, activa el entorno y verifica que está `ciudad.py` del capítulo 8.

1. Guarda este programa como `colores.py`:

```
"""Coloración, planaridad y emparejamientos con networkx: el semáforo, el plano de la ciudad y los conductores.

Usa el grafo de ciudad.py (capítulo 8). Uso: python colores.py
"""
import itertools
import networkx as nx
from ciudad import G

def cromatico(H):
    """Número cromático por fuerza bruta: prueba k = 1, 2, 3... colores (sirve para grafos chicos)."""
    nodos = list(H)
    for k in range(1, len(nodos) + 1):
        for colores in itertools.product(range(k), repeat=len(nodos)):
            c = dict(zip(nodos, colores))
            if all(c[u] != c[v] for u, v in H.edges()):
                return k, c

# 1. El semáforo de Centro: 8 movimientos (r = sigue recto, i = gira a la izquierda) y sus conflictos
ns = ["Nr", "Ni", "Sr", "Si"]                     # los que llegan desde Puerto (N) y desde El Prado (S)
eo = ["Er", "Ei", "Or", "Oi"]                     # los que llegan desde Mirador (E) y desde La Vega (O)
S = nx.Graph()
S.add_edges_from(itertools.product(ns, eo))       # todo lo que cruza de norte a sur choca con lo que cruza de este a oeste
S.add_edges_from([("Ni", "Sr"), ("Si", "Nr"), ("Ei", "Or"), ("Oi", "Er")])  # un giro a la izquierda corta al que viene de frente
k, c = cromatico(S)
print("Semáforo:", S.number_of_edges(), "conflictos; fases mínimas:", k)
for fase in range(k):
    print("  fase", fase + 1, [m for m in c if c[m] == fase])
print("Voraz (de mayor a menor grado):", max(nx.greedy_color(S, strategy="largest_first").values()) + 1, "colores")

# 2. La ciudad: número cromático, voraz y planaridad
k, c = cromatico(G)
print("Ciudad: número cromático", k, c)
plano, inmersion = nx.check_planarity(G)
print("¿La ciudad es plana?", plano, " caras:", 2 - G.number_of_nodes() + G.number_of_edges())
for nombre, H in [("K5", nx.complete_graph(5)), ("K33", nx.complete_bipartite_graph(3, 3)), ("Petersen", nx.petersen_graph())]:
    plano, testigo = nx.check_planarity(H, counterexample=True)
    print(nombre, "plano:", plano, " testigo de Kuratowski con", testigo.number_of_nodes(), "vértices y",
          testigo.number_of_edges(), "aristas")

# 3. Conductores y rutas: emparejamiento máximo y cubrimiento mínimo (König)
B = nx.Graph()
puede = {"c1": ["R1", "R2"], "c2": ["R1", "R2"], "c3": ["R1", "R2"], "c4": ["R3", "R4", "R5"], "c5": ["R2", "R5"]}
for cond, rutas in puede.items():
    B.add_edges_from((cond, r) for r in rutas)
M = nx.bipartite.hopcroft_karp_matching(B, top_nodes=puede.keys())
pares = {u: v for u, v in M.items() if u in puede}
print("Emparejamiento máximo:", pares, "->", len(pares), "parejas")
cubierta = nx.bipartite.to_vertex_cover(B, M, top_nodes=puede.keys())
print("Cubrimiento mínimo:", sorted(cubierta), "->", len(cubierta), "vértices")
print("Hall falla en {c1, c2, c3}: sus rutas posibles son", sorted({r for x in ("c1", "c2", "c3") for r in puede[x]}))
```

2. Córrelo:

```
# Windows
python colores.py

# macOS y Linux
python3 colores.py
```

**Qué observar:** el semáforo tiene 20 conflictos y necesita 4 fases. La fuerza bruta encuentra las fases por acceso ({Nr, Ni}, {Er, Ei} y así), otra solución óptima distinta de los giros protegidos del texto. La ciudad tiene número cromático 3 y es plana, con $2-8+14=8$ caras. $K_5$, $K_{3,3}$ y Petersen no son planos, y el testigo de Petersen tiene 9 vértices y 12 aristas: es una subdivisión de $K_{3,3}$ con tres vértices de más. El emparejamiento máximo tiene 4 parejas y el cubrimiento mínimo 4 vértices, como dice König; cuáles parejas salen puede cambiar con la versión de networkx.

> **En la práctica.** **Del semáforo a los trasplantes.** Las mismas ideas sostienen sistemas que deciden cosas serias. Los controladores de tráfico agrupan movimientos compatibles en fases y anillos, que son conjuntos independientes del grafo de conflictos. Los programas de intercambio de riñones buscan emparejamientos en grafos de donantes y receptores compatibles, con algoritmos que vienen de Edmonds y de los caminos aumentantes. Y en 2012 Alvin Roth y Lloyd Shapley recibieron el premio de Economía en memoria de Alfred Nobel por la teoría de las asignaciones estables, que se usa para asignar médicos residentes a hospitales y estudiantes a escuelas: otro problema de emparejamiento, con preferencias en lugar de pesos.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Calcula el número cromático del ciclo $C_n$ y de la rueda $W_n$ (un ciclo $C_n$ más un vértice unido a todos).

**Solución.** $\chi(C_n)=2$ si $n$ es par y 3 si es impar. La rueda necesita un color más que el ciclo para el centro, vecino de todos: 3 si $n$ es par y 4 si es impar.

**Ejercicio 11.2** ★★☆. Demuestra el teorema de los seis colores sin cadenas de Kempe: todo grafo plano simple es 6-coloreable.

**Pista.** Inducción en $V$, quitando un vértice de grado a lo sumo 5.

**Solución.** Hay un vértice $v$ con $\deg(v)\le5$. Por inducción, $G-v$ se colorea con 6 colores. Los vecinos de $v$ usan a lo sumo 5, y a $v$ le queda uno.

**Ejercicio 11.3** ★★☆. Usa la fórmula de Euler para demostrar que no hay un poliedro convexo cuyas caras sean todas hexágonos y en el que cada vértice tenga grado 3.

**Solución.** Si todas las caras son hexágonos, $6F=2E$; si todos los vértices tienen grado 3, $3V=2E$. Entonces $V-E+F=\tfrac{2E}{3}-E+\tfrac{E}{3}=0\ne2$. Por eso una pelota de fútbol necesita 12 pentágonos.

**Ejercicio 11.4** ★★★. Usa el teorema de Hall para demostrar que todo grafo bipartito $k$-regular, con $k\ge1$, tiene un emparejamiento perfecto.

**Solución.** Sea $S\subseteq X$. De $S$ salen $k|S|$ aristas y todas llegan a $N(S)$, donde cada vértice recibe a lo sumo $k$. Entonces $k|N(S)|\ge k|S|$ y se cumple Hall, así que hay un emparejamiento que cubre $X$. Como $k|X|=k|Y|$ (contando las aristas desde cada lado), $|X|=|Y|$ y el emparejamiento es perfecto.

### Prompt para la IA: Revisa mi coloración

```
Te voy a dar un grafo como lista de aristas y una coloración. Verifica que sea propia, dime si se puede usar un color menos y, si no se puede, muéstrame una camarilla u otro argumento que lo demuestre.
```

## La idea clave

Los conflictos se modelan como aristas y los recursos como colores. El semáforo de Centro necesita 4 fases porque hay 4 movimientos que chocan todos entre sí, y la ciudad necesita 3 colores porque tiene triángulos. El voraz da $\Delta+1$ colores y Brooks baja la cota a $\Delta$ salvo en completos y ciclos impares. En los grafos planos, la fórmula de Euler $V-E+F=2$ limita las aristas a $3V-6$, prueba que $K_5$ y $K_{3,3}$ no son planos (y Kuratowski dice que son los únicos obstáculos) y garantiza un vértice de grado a lo sumo 5, la llave de los cinco colores; los cuatro necesitaron una computadora. Por último, emparejar conductores con rutas es posible exactamente cuando ningún grupo tiene menos opciones que miembros, y cuando no lo es, el máximo de parejas es el mínimo de vértices que tocan todas las líneas.

## Pruébate

### Pruébate

- **¿Por qué el semáforo de Centro no puede funcionar con 3 fases?**
  Respuesta: Porque Ni, Sr, Ei y Or chocan todos entre sí: son una camarilla de 4 en el grafo de conflictos, y una camarilla necesita tantos colores como vértices.
- **¿El algoritmo voraz siempre encuentra el número cromático?**
  Respuesta: No. Depende del orden: en un grafo bipartito con 2k vértices un mal orden puede usar k colores. Lo único que garantiza es Δ + 1.
- **Un grafo plano simple tiene 10 vértices. ¿Cuántas aristas puede tener como máximo?**
  Respuesta: 3 · 10 − 6 = 24.
- **¿Por qué el acertijo de las tres casas y los tres servicios no tiene solución?**
  Respuesta: Porque es K₃,₃, que no tiene triángulos y tiene 9 aristas, más que el máximo de 2 · 6 − 4 = 8 que permite la fórmula de Euler a un grafo plano sin triángulos.
- **¿Qué tuvo de especial la demostración de Appel y Haken de 1976?**
  Respuesta: Fue la primera demostración importante que dependía de una computadora para revisar casi 2.000 configuraciones, imposible de verificar a mano.
- **En el problema de los conductores, ¿qué dice el grupo {c1, c2, c3}?**
  Respuesta: Que no hay emparejamiento que cubra a los cinco: tres conductores solo saben manejar dos rutas, R1 y R2, y la condición de Hall falla.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el teorema de la curva de Jordan y por qué su demostración es más difícil de lo que parece?
   Pista: busca «teorema de la curva de Jordan demostración».
2. ¿Qué es el polinomio cromático de un grafo y qué cuenta?
   Pista: busca «chromatic polynomial Birkhoff 1912».
3. ¿Cuántos colores necesita un mapa dibujado sobre un toro (la superficie de una dona)?
   Pista: busca «Heawood number torus seven colors».
4. ¿Qué es la conjetura de Hadwiger y cómo generaliza el teorema de los cuatro colores?
   Pista: busca «Hadwiger conjecture graph minors».
5. ¿Qué es un emparejamiento estable y cómo funciona el algoritmo de Gale y Shapley?
   Pista: busca «Gale Shapley deferred acceptance 1962».

## Para saber más

### Para saber más

- [Graph Theory, de Reinhard Diestel](https://diestel-graph-theory.com/) · con las demostraciones completas de Brooks (capítulo 5) y Kuratowski (capítulo 4), en inglés
- [The Four Color Theorem](https://people.math.gatech.edu/~thomas/FC/fourcolor.html) · la página de Robin Thomas sobre la prueba de 1997: la idea, las 633 configuraciones y los programas, en inglés
- [La prueba formal en Rocq](https://github.com/rocq-community/fourcolor) · el código de la verificación de Gonthier, que cualquiera puede volver a comprobar, en inglés
- [Planaridad en networkx](https://networkx.org/documentation/stable/reference/algorithms/planarity.html) · check_planarity y los testigos de Kuratowski, en inglés
- [Emparejamientos bipartitos en networkx](https://networkx.org/documentation/stable/reference/algorithms/bipartite.html) · Hopcroft-Karp, el teorema de König y la asignación de costo mínimo, en inglés
