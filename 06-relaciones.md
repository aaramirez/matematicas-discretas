---
titulo: "Relaciones y relaciones de equivalencia"
curso: "Matemáticas discretas"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/matematicas-discretas/06-relaciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Relaciones y relaciones de equivalencia

*«Hay una avenida entre estos dos barrios», «esta estación va antes que aquella», «estas dos casas están en el mismo barrio»: son relaciones. Este capítulo las escribe como pares, matrices y flechas, mide sus propiedades y muestra que una relación de equivalencia es lo mismo que partir un conjunto en clases.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/matematicas-discretas/06-relaciones.html.

El material de Computación está en proceso de curado: puede tener errores.

## Relaciones como conjuntos de pares, matrices y dígrafos

En Ciudad Ejemplo, entre Centro y Puerto hay una avenida directa de 3 km; entre Centro y Bellavista no hay ninguna. En la Línea 1 del metro, que va de Puerto a Bellavista pasando por Centro, Mirador y San Rafael, la estación Centro va antes que Mirador. Una placa con la primera letra «M» y otra con la primera letra «M» comparten algo que no comparten con una «Q». Las tres frases dicen si dos objetos están **relacionados**, y la matemática de este capítulo se ocupa de qué tienen en común.

> **Imagínalo así.** Piensa en una lista de invitados a una boda en la que cada línea dice «A conoce a B». La lista no explica nada: solo enumera qué parejas cumplen la condición. Con ella se pueden contestar muchas preguntas (¿alguien conoce a todos?, ¿si A conoce a B, B conoce a A?, ¿los amigos de mis amigos son mis amigos?) sin saber nada más de los invitados. Una relación es esa lista.

**Definición 6.1** (relación). Una **relación binaria** (*binary relation*) de un conjunto $A$ en un conjunto $B$ es un subconjunto $R\subseteq A\times B$. Escribimos $a\,R\,b$ cuando $(a,b)\in R$. Si $A=B$, decimos que $R$ es una relación **sobre** $A$. La **relación inversa** es $R^{-1}=\{(b,a):(a,b)\in R\}$.

Sea $\mathcal B=\{C,P,M,V,D,R,E,B\}$ el conjunto de los ocho barrios. La relación «hay una avenida directa entre $x$ e $y$» es

$$
\mathsf{Av}=\{(C,P),(P,C),(C,M),(M,C),\dots,(M,R),(R,M)\},
$$

con 28 pares: cada una de las 14 avenidas aparece en los dos sentidos. En la Línea 1, sobre las cinco estaciones $\{P,C,M,R,B\}$, la relación «$x$ va antes que $y$ en dirección a Bellavista» tiene $\binom52=10$ pares, de $(P,C)$ a $(R,B)$.

Una relación sobre un conjunto finito se puede ver de tres maneras equivalentes:

- como **conjunto de pares**, la definición;
- como **matriz de ceros y unos** $M_R$ (*relation matrix*), con un 1 en la fila $a$ y la columna $b$ si $a\,R\,b$;
- como **dígrafo** (*directed graph*), con un punto por elemento y una flecha de $a$ a $b$ si $a\,R\,b$. Un par $(a,a)$ es una flecha que sale y vuelve al mismo punto: un **lazo** (*loop*).

*Diagrama: **Una relación, tres vistas.** La relación «va antes que» en la Línea 1 (Puerto, Centro, Mirador, San Rafael, Bellavista). A la izquierda, sus 10 pares. Al centro, su matriz de $5\times5$: unos arriba de la diagonal, porque cada estación va antes que todas las que le siguen. A la derecha, el dígrafo: las cinco estaciones en fila con una flecha de cada una a cada estación posterior. Las tres vistas guardan exactamente la misma información.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#06-diagrama-1))

Cuántas relaciones hay es una pregunta de conteo del capítulo 2. Sobre un conjunto de $n$ elementos hay $n^2$ pares posibles, y una relación es elegir cuáles entran: hay $2^{n^2}$ relaciones. Sobre los ocho barrios son $2^{64}$, más de $1{,}8\times10^{19}$. Casi todas son caóticas. Las interesantes cumplen alguna de las propiedades de la sección siguiente.

## Reflexiva, simétrica, antisimétrica y transitiva

**Definición 6.2** (propiedades de una relación). Sea $R$ una relación sobre $A$. Decimos que $R$ es

- **reflexiva** (*reflexive*) si $a\,R\,a$ para todo $a\in A$;
- **irreflexiva** (*irreflexive*) si $a\,R\,a$ no se cumple para ningún $a$;
- **simétrica** (*symmetric*) si $a\,R\,b$ implica $b\,R\,a$;
- **antisimétrica** (*antisymmetric*) si $a\,R\,b$ y $b\,R\,a$ implican $a=b$;
- **transitiva** (*transitive*) si $a\,R\,b$ y $b\,R\,c$ implican $a\,R\,c$.

Cada propiedad tiene una cara en la matriz y otra en el dígrafo, y conviene aprenderlas juntas:

| Propiedad | En la matriz | En el dígrafo |
|---|---|---|
| reflexiva | diagonal llena de unos | lazo en cada punto |
| irreflexiva | diagonal llena de ceros | ningún lazo |
| simétrica | $M_R$ es igual a su traspuesta | cada flecha tiene su flecha de vuelta |
| antisimétrica | fuera de la diagonal, nunca dos unos simétricos | nunca hay ida y vuelta entre puntos distintos |
| transitiva | si $M_{ab}=M_{bc}=1$, entonces $M_{ac}=1$ | todo camino de dos flechas tiene su atajo directo |

*Diagrama: **Las propiedades como dibujos.** Cuatro recuadros. Reflexiva: tres puntos, cada uno con su lazo. Simétrica: dos puntos con flechas de ida y de vuelta. Antisimétrica: flechas en un solo sentido entre puntos distintos, y una ida y vuelta tachada. Transitiva: un camino $a\to b\to c$ y la flecha directa $a\to c$ que lo completa (punteada). Debajo de cada uno, la condición en la matriz.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#06-diagrama-2))

**Ejemplo 6.3** (las relaciones de la ciudad)

- $\mathsf{Av}$ es irreflexiva (ninguna avenida sale y vuelve al mismo barrio) y simétrica. No es transitiva: $C\,\mathsf{Av}\,P$ y $P\,\mathsf{Av}\,B$, pero no hay avenida directa de Centro a Bellavista. Tampoco es antisimétrica.
- «Va antes que» en la Línea 1 es irreflexiva, antisimétrica y transitiva.
- «$x$ e $y$ tienen el mismo número de avenidas» es reflexiva, simétrica y transitiva. Esta combinación es la de la sección siguiente.
- La relación vacía es simétrica, antisimétrica y transitiva (no hay pares que pongan a prueba esas propiedades), pero no es reflexiva si $A\neq\varnothing$.

Simétrica y antisimétrica no son opuestas: la relación de igualdad $\{(a,a):a\in A\}$ cumple las dos, y la relación $\{(1,2),(2,1),(1,3)\}$ no cumple ninguna. Contar cuántas relaciones tienen cada propiedad ayuda a ver cuánto restringe cada una.

**Proposición 6.4** (cuántas relaciones tienen cada propiedad). Sobre un conjunto de $n$ elementos hay

$$
2^{\,n^2-n}\ \text{reflexivas},\qquad 2^{\,n(n+1)/2}\ \text{simétricas},\qquad 2^{\,n}\,3^{\,n(n-1)/2}\ \text{antisimétricas}.
$$

**Demostración · [Proposición 6.4](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#rel-contar).** Separemos los $n^2$ pares en los $n$ pares de la diagonal, $(a,a)$, y las $\binom n2=n(n-1)/2$ parejas $\{(a,b),(b,a)\}$ con $a\neq b$.

*Reflexivas.* Los $n$ pares de la diagonal están obligados; cada uno de los otros $n^2-n$ pares entra o no. Por la regla del producto, $2^{n^2-n}$.

*Simétricas.* Cada par de la diagonal entra o no: $2^n$. En cada pareja $\{(a,b),(b,a)\}$, la simetría obliga a que entren los dos o ninguno: 2 opciones por pareja, $2^{n(n-1)/2}$ en total. El producto es $2^{n+n(n-1)/2}=2^{n(n+1)/2}$.

*Antisimétricas.* La diagonal es libre: $2^n$. En cada pareja con $a\neq b$ está prohibido que entren los dos, así que quedan 3 opciones: ninguno, solo $(a,b)$ o solo $(b,a)$. El total es $2^n\cdot3^{n(n-1)/2}$. $\square$

∎

Para la transitividad no hay fórmula cerrada conocida: el número de relaciones transitivas sobre $n$ elementos se ha calculado por computadora solo para $n$ pequeño, y el problema sigue abierto.

> **Laboratorio interactivo: La matriz de una relación**
>
> Toca las casillas de la matriz para agregar o quitar pares. El dígrafo se redibuja y, a la derecha, cada propiedad dice si se cumple; si falla, muestra el par que la rompe. Empieza con los ejemplos (la Línea 1, la divisibilidad, el orden ≤) y trata de construir una relación simétrica y antisimétrica a la vez, o una transitiva que no sea reflexiva.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#06-lab-1

## Relaciones de equivalencia y particiones: los barrios de la ciudad

Cada domicilio de Ciudad Ejemplo está en un barrio, y en uno solo. La relación «el domicilio $x$ está en el mismo barrio que el domicilio $y$» es reflexiva (todo domicilio está en su propio barrio), simétrica y transitiva. Agrupa los domicilios en ocho bloques que no se tocan y cubren la ciudad entera: Centro, Puerto, Mirador, La Vega, El Prado, San Rafael, Los Cedros y Bellavista. Ese es el patrón general.

**Definición 6.5** (relación de equivalencia). Una **relación de equivalencia** (*equivalence relation*) sobre $A$ es una relación reflexiva, simétrica y transitiva. Se suele escribir $a\sim b$. La **clase de equivalencia** (*equivalence class*) de $a$ es

$$
[a]=\{x\in A: x\sim a\},
$$

y el conjunto de todas las clases es el **conjunto cociente** (*quotient set*) $A/{\sim}$.

**Definición 6.6** (partición). Una **partición** (*partition*) de $A$ es una familia de subconjuntos de $A$, llamados **bloques**, que no son vacíos, son disjuntos dos a dos y cuya unión es $A$.

*Diagrama: **Los barrios como clases.** El mapa de Ciudad Ejemplo dividido en ocho zonas de colores, una por barrio, con los domicilios como puntitos. Cada domicilio cae en una sola zona: la relación «mismo barrio» parte la ciudad en ocho clases. Encima, las 14 avenidas con su largo, que unen los barrios. A la derecha, el conjunto cociente: los ocho bloques, cada uno representado por su nombre.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#06-diagrama-3))

El teorema central del capítulo dice que equivalencias y particiones son lo mismo.

**Lema 6.7** (propiedades de las clases). Sea $\sim$ una equivalencia sobre $A$. Para todos $a,b\in A$:

1. $a\in[a]$;
2. $a\sim b$ si y solo si $[a]=[b]$;
3. si $a\not\sim b$, entonces $[a]\cap[b]=\varnothing$.

**Demostración · [Lema 6.7](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#rel-clases).** (1) Por reflexividad, $a\sim a$.

(2) Supongamos $a\sim b$ y sea $x\in[a]$, es decir, $x\sim a$. Por transitividad, $x\sim b$, así que $x\in[b]$. Esto prueba $[a]\subseteq[b]$. Por simetría $b\sim a$, y el mismo argumento da $[b]\subseteq[a]$. Recíprocamente, si $[a]=[b]$, como $a\in[a]$ por (1), $a\in[b]$, es decir, $a\sim b$.

(3) Si existiera $x\in[a]\cap[b]$, tendríamos $x\sim a$ y $x\sim b$. Por simetría $a\sim x$ y, por transitividad, $a\sim b$, contra la hipótesis. $\square$

∎

**Teorema 6.8** (equivalencias y particiones). Sea $A$ un conjunto.

1. Si $\sim$ es una equivalencia sobre $A$, sus clases forman una partición de $A$.
2. Si $\mathcal P$ es una partición de $A$, la relación «$a$ y $b$ están en el mismo bloque de $\mathcal P$» es una equivalencia cuyas clases son los bloques de $\mathcal P$.
3. Las dos construcciones son inversas una de la otra: hay una biyección entre las equivalencias sobre $A$ y las particiones de $A$.

**Demostración · [Teorema 6.8](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#rel-equiv-particion).** (1) Las clases no son vacías, porque $a\in[a]$. Cubren $A$, porque cada $a$ está en su clase. Dos clases son iguales o disjuntas: si $[a]\cap[b]\neq\varnothing$, por el [Lema 6.7](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#rel-clases) (3) es $a\sim b$, y por (2) $[a]=[b]$.

(2) Llamemos $a\equiv b$ a «están en el mismo bloque». Como los bloques cubren $A$, cada $a$ está en algún bloque, y $a\equiv a$. La simetría es evidente. Si $a\equiv b$ y $b\equiv c$, el bloque de $a$ y el de $c$ contienen a $b$; como los bloques son disjuntos, es el mismo bloque, y $a\equiv c$. La clase de $a$ es el único bloque que lo contiene.

(3) Partiendo de $\sim$, pasando a sus clases y volviendo con (2), se obtiene «$a$ y $b$ están en la misma clase», que por el [Lema 6.7](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#rel-clases) (2) es exactamente $a\sim b$. Partiendo de $\mathcal P$, la equivalencia de (2) tiene por clases los bloques de $\mathcal P$. Las dos composiciones son la identidad. $\square$

∎

*Diagrama: **Una partición es una matriz en bloques.** A la izquierda, la matriz de $8\times8$ de la relación «mismo número de avenidas» con los barrios en el orden C, P, M, V, D, R, E, B: los unos aparecen salpicados. A la derecha, la misma matriz con los barrios reordenados por clase, C, M, V, R (grado 4) y P, D, E, B (grado 3): los unos forman dos cuadrados llenos sobre la diagonal. Toda equivalencia, bien ordenada, se ve así.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#06-diagrama-4))

Algunos ejemplos que vuelven en otros capítulos:

- **Mismo grado.** Sobre los barrios, «tienen el mismo número de avenidas» tiene dos clases: $\{C,M,V,R\}$, con 4 avenidas cada uno, y $\{P,D,E,B\}$, con 3.
- **Misma primera letra.** Sobre las $17.576.000$ placas de tres letras y tres dígitos, «empiezan con la misma letra» tiene 26 clases, cada una con $26^2\cdot10^3=676.000$ placas.
- **Mismo resto.** Sobre los enteros, $a\equiv b \pmod n$ si $n$ divide a $a-b$. Tiene $n$ clases, los restos $0,1,\dots,n-1$, y es la base de la aritmética modular del capítulo 13.
- **Núcleo de una función.** Si $f:A\to B$ es una función, «$f(a)=f(b)$» es una equivalencia, llamada **núcleo** (*kernel*) de $f$. Toda equivalencia es de este tipo: basta tomar $f(a)=[a]$. Las tres anteriores son los núcleos de «barrio de», «grado de», «primera letra de» y «resto al dividir por $n$».

No toda relación que parece «estar cerca» es de equivalencia. «Estar a menos de 1 km» es reflexiva y simétrica, pero no transitiva: una cadena de casas separadas por 900 metros recorre la ciudad entera. Esas relaciones, reflexivas y simétricas pero no transitivas, se llaman de **tolerancia** y son la razón por la que agrupar datos parecidos (*clustering*) es difícil.

¿Cuántas equivalencias hay sobre un conjunto de $n$ elementos? Por el [Teorema 6.8](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#rel-equiv-particion), tantas como particiones: el **número de Bell** $B_n$. Los primeros son $1,1,2,5,15,52,203,877,4.140$. Hay $B_8=4.140$ formas de agrupar los ocho barrios en distritos, y si se fija el número $k$ de distritos, la cuenta es el número de Stirling de segunda especie del capítulo 3. En el capítulo 5 apareció su función generadora exponencial, $e^{e^x-1}$.

En los programas, una partición que crece se guarda con una estructura de datos llamada **unión y búsqueda** (*union-find* o *disjoint-set*): cada clase es un árbol cuya raíz es su representante, «buscar» sube hasta la raíz y «unir» cuelga una raíz de otra. Con dos mejoras clásicas, cada operación cuesta en la práctica un tiempo casi constante. Es la estructura que usa el algoritmo de Kruskal para el árbol generador mínimo; su análisis está en [Algoritmos](https://aaramirez.github.io/algoritmos/temario.html).

> **Laboratorio interactivo: La equivalencia que generan las avenidas cortas**
>
> Mueve el largo máximo de las avenidas que se pueden usar. Las avenidas permitidas se dibujan gruesas; la relación «se puede ir de $x$ a $y$ por avenidas permitidas» es la equivalencia generada, y sus clases se pintan de colores en el mapa. Abajo, la matriz con los barrios ordenados por clase muestra los bloques. También puedes tocar una avenida para quitarla o ponerla a mano.
>
> Toca una avenida para forzarla (permitida o prohibida) sin importar su largo. Mover el deslizador borra esos cambios.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#06-lab-3

## Clausuras reflexiva, simétrica y transitiva

$\mathsf{Av}$ no es transitiva: hay avenida de Centro a Puerto y de Puerto a Bellavista, pero no de Centro a Bellavista. Si lo que interesa es «se puede ir de $x$ a $y$», hay que agregar los pares que faltan, y ninguno más. Esa es la idea de clausura.

**Definición 6.9** (clausura). Sea $\mathsf P$ una propiedad de relaciones (reflexiva, simétrica o transitiva). La **clausura** (*closure*) de $R$ respecto de $\mathsf P$ es la menor relación que contiene a $R$ y tiene la propiedad $\mathsf P$: si $S\supseteq R$ tiene $\mathsf P$, entonces $S$ contiene a la clausura.

Que exista «la menor» no es obvio. Para estas tres propiedades se debe a que se conservan al intersecar: la intersección de todas las relaciones transitivas que contienen a $R$ es transitiva (si $(a,b)$ y $(b,c)$ están en todas, $(a,c)$ también) y está contenida en cada una. Lo mismo pasa con reflexiva y simétrica. Además, cada clausura tiene una fórmula.

**Teorema 6.10** (fórmulas de las clausuras). Sea $R$ una relación sobre $A$ y $\Delta=\{(a,a):a\in A\}$. Las clausuras reflexiva $r(R)$, simétrica $s(R)$ y transitiva $t(R)$ son

$$
r(R)=R\cup\Delta,\qquad s(R)=R\cup R^{-1},\qquad t(R)=\bigcup_{k\ge1}R^k,
$$

donde $R^1=R$ y $R^{k+1}=R^k\circ R$ (la composición se define en la sección siguiente): $a\,R^k\,b$ significa que hay un camino de $k$ flechas de $a$ a $b$.

**Demostración · [Teorema 6.10](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#rel-formulas-clausura).** Para $r$: $R\cup\Delta$ contiene a $R$ y es reflexiva, y toda relación reflexiva que contiene a $R$ contiene a $\Delta$ y a $R$. Para $s$ es igual: $R\cup R^{-1}$ es simétrica, y una relación simétrica que contiene a $R$ contiene también los pares invertidos.

Para $t$, sea $T=\bigcup_kR^k$. Contiene a $R=R^1$. Es transitiva: si $a\,T\,b$ y $b\,T\,c$, hay un camino de $j$ flechas de $a$ a $b$ y otro de $k$ flechas de $b$ a $c$; juntos forman uno de $j+k$ flechas de $a$ a $c$, así que $a\,R^{j+k}\,c$ y $a\,T\,c$. Por último, si $S\supseteq R$ es transitiva, por inducción sobre $k$ contiene a cada $R^k$: el caso $k=1$ es la hipótesis, y si $a\,R^k\,b$ y $b\,R\,c$, entonces $a\,S\,b$ (hipótesis inductiva) y $b\,S\,c$, y por transitividad $a\,S\,c$. Así $T\subseteq S$. $\square$

∎

**Corolario 6.11** (basta con n pasos). Si $A$ tiene $n$ elementos, $t(R)=R\cup R^2\cup\cdots\cup R^n$.

**Demostración · [Corolario 6.11](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#rel-n-pasos).** Sea $a=x_0\,R\,x_1\,R\cdots R\,x_k=b$ un camino de largo mínimo entre los que van de $a$ a $b$, y supongamos $k>n$. Las posiciones $0,1,\dots,k-1$ son $k\ge n+1$ y solo hay $n$ elementos, así que por el principio del palomar (capítulo 3) hay $i<j\le k-1$ con $x_i=x_j$. Quitando el tramo entre $x_i$ y $x_j$ queda un camino de $a$ a $b$ con $k-(j-i)\ge1$ flechas, más corto, contra la minimalidad. Así todo par de $t(R)$ se alcanza con a lo más $n$ flechas. $\square$

∎

En la Línea 1, la relación «$y$ es la estación siguiente a $x$» tiene cuatro pares: $(P,C),(C,M),(M,R),(R,B)$. Su clausura transitiva es «va antes que», con 10. Su clausura simétrica es «son estaciones vecinas». Y la clausura transitiva de la simétrica, con la reflexiva, es la relación total: todas las estaciones están en la misma línea.

Para obtener la **equivalencia generada** por $R$, la menor equivalencia que contiene a $R$, hay que aplicar las tres clausuras, y el orden importa: la respuesta correcta es $t(s(r(R)))$. Al revés puede fallar. Con $R=\{(1,2),(3,2)\}$, la clausura transitiva no agrega nada (no hay caminos de dos flechas), y la simétrica de eso es $\{(1,2),(2,1),(3,2),(2,3)\}$, que no es transitiva: $1\to2\to3$ sin $1\to3$. En cambio, si primero se simetriza, la clausura transitiva sí agrega $(1,3)$. La clausura simétrica no estropea la reflexividad y la transitiva no estropea ni la reflexividad ni la simetría, pero la simétrica sí puede estropear la transitividad.

> **Laboratorio interactivo: Clausuras en orden**
>
> Elige una relación inicial y aplica las clausuras con los botones r, s y t, en el orden que quieras. La matriz marca en color los pares que agregó cada paso y el historial muestra la secuencia. Prueba con el ejemplo $\{(1,2),(3,2)\}$: compara t después de s con s después de t, y mira cuál de los dos órdenes termina en una equivalencia.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#06-lab-4

## Composición de relaciones y la clausura transitiva de Warshall

**Definición 6.12** (composición). Si $R\subseteq A\times B$ y $S\subseteq B\times C$, su **composición** (*composition*) es

$$
S\circ R=\{(a,c)\in A\times C:\ \text{existe } b\in B \text{ con } a\,R\,b \text{ y } b\,S\,c\}.
$$

Se escribe $S\circ R$, con $R$ a la derecha, como la composición de funciones: primero se da un paso por $R$ y después uno por $S$. Si $R$ es «hay avenida» y $S$ también, $S\circ R=\mathsf{Av}^2$ es «se llega con exactamente dos avenidas»; desde Puerto se llega así a siete barrios, incluido el propio Puerto (ida y vuelta).

En matrices, la composición es un producto en el que la suma se cambia por «o» y el producto por «y». El **producto booleano** (*Boolean product*) es

$$
(M_R\odot M_S)_{ac}=\bigvee_{b}\big((M_R)_{ab}\wedge(M_S)_{bc}\big),
$$

y vale $M_{S\circ R}=M_R\odot M_S$: hay un 1 en $(a,c)$ si y solo si algún $b$ hace de puente. Por inducción, $M_{R^k}$ es la potencia booleana $k$-ésima de $M_R$, y por el [Corolario 6.11](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#rel-n-pasos) la clausura transitiva es $M_R\vee M_R^{\odot2}\vee\cdots\vee M_R^{\odot n}$. Calcularla así cuesta $n$ productos de $n^3$ operaciones, unas $n^4$ en total. Stephen Warshall publicó en 1962 un algoritmo que lo hace en $n^3$, y Bernard Roy había llegado a lo mismo en 1959.

La idea de Warshall es no ordenar los caminos por su largo sino por **qué puntos se permite pisar en el medio**. Numeremos los elementos $1,\dots,n$.

**Definición 6.13** (algoritmo de Warshall). Sea $W_0=M_R$. Para $k=1,\dots,n$:

$$
W_k[i][j]=W_{k-1}[i][j]\ \vee\ \big(W_{k-1}[i][k]\wedge W_{k-1}[k][j]\big).
$$

El resultado es $W_n$.

*Diagrama: **El algoritmo de Warshall.** A la izquierda, el diagrama de flujo: tres ciclos anidados, $k$ por fuera y $i$, $j$ por dentro, y una sola pregunta: «¿$i$ llega a $k$ y $k$ llega a $j$?». Si la respuesta es sí, se escribe un 1 en $(i,j)$. A la derecha, el invariante dibujado: después de la etapa $k$, un 1 en $(i,j)$ dice que hay un camino de $i$ a $j$ cuyos puntos intermedios están todos entre los $k$ primeros (la franja sombreada). La etapa $k$ solo agrega los caminos que pasan por $k$.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#06-diagrama-5))

**Teorema 6.14** (corrección de Warshall). Para cada $k$, $W_k[i][j]=1$ si y solo si hay un camino de $i$ a $j$, de al menos una flecha, cuyos puntos intermedios (todos salvo el primero y el último) están en $\{1,\dots,k\}$. En particular, $W_n=M_{t(R)}$, y el algoritmo hace $n^3$ pasos.

**Demostración · [Teorema 6.14](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#rel-warshall).** Por inducción sobre $k$. Con $k=0$, un camino sin puntos intermedios es una sola flecha, así que la afirmación dice $W_0=M_R$, que es la definición.

Supongamos que vale para $k-1$. Si $W_k[i][j]=1$, o bien $W_{k-1}[i][j]=1$ y por hipótesis hay un camino con intermedios en $\{1,\dots,k-1\}$, o bien hay un camino de $i$ a $k$ y uno de $k$ a $j$, ambos con intermedios en $\{1,\dots,k-1\}$; pegados forman un camino de $i$ a $j$ cuyos intermedios están en $\{1,\dots,k\}$.

Recíprocamente, sea $\gamma$ un camino de $i$ a $j$ con intermedios en $\{1,\dots,k\}$, y supongamos que es de largo mínimo. Si $k$ no es intermedio de $\gamma$, la hipótesis da $W_{k-1}[i][j]=1$. Si lo es, aparece una sola vez como intermedio (si apareciera dos, quitando el tramo entre las dos apariciones quedaría un camino más corto). Entonces $\gamma$ se parte en un tramo de $i$ a $k$ y otro de $k$ a $j$, con intermedios en $\{1,\dots,k-1\}$, y la hipótesis da $W_{k-1}[i][k]=W_{k-1}[k][j]=1$. En los dos casos $W_k[i][j]=1$.

Con $k=n$ todos los puntos están permitidos, así que $W_n[i][j]=1$ si y solo si hay algún camino de $i$ a $j$, que por el [Teorema 6.10](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#rel-formulas-clausura) es $i\,t(R)\,j$. Cada etapa revisa $n^2$ casillas y hay $n$ etapas. $\square$

∎

**Ejemplo 6.15** (una noche de obras). Supongamos que una noche, por obras, cinco avenidas quedan habilitadas en un solo sentido: $P\to C$, $C\to M$, $M\to P$, $M\to R$ y $R\to B$. ¿Desde dónde se puede llegar adónde? Con los barrios en el orden $P,C,M,R,B$:

- Etapa $P$: el único camino nuevo que pasa por Puerto es $M\to P\to C$; se agrega $(M,C)$.
- Etapa $C$: pasando por Centro se agregan $(P,M)$ y $(M,M)$, la vuelta $M\to P\to C\to M$.
- Etapa $M$: se agregan $(P,P)$, $(P,R)$, $(C,P)$, $(C,C)$ y $(C,R)$.
- Etapa $R$: se agregan $(P,B)$, $(C,B)$ y $(M,B)$.
- Etapa $B$: Bellavista no tiene salidas, no agrega nada.

Quedan 16 pares: Puerto, Centro y Mirador llegan a todos los barrios, incluido el propio; San Rafael solo llega a Bellavista; y desde Bellavista no se sale.

Robert Floyd publicó ese mismo año, en 1962, la variante que guarda distancias en lugar de ceros y unos, y calcula los caminos más cortos entre todos los pares; ese algoritmo, como el resto de los caminos mínimos, está en [Algoritmos](https://aaramirez.github.io/algoritmos/temario.html). En la práctica las filas de $W$ se guardan como cadenas de bits, y una etapa hace «o» de filas enteras de un golpe: el costo baja a $n^3/w$ operaciones, con $w=64$ bits por palabra de máquina.

> **Laboratorio interactivo: Clausura transitiva paso a paso**
>
> Elige una relación y avanza las etapas de Warshall. En cada etapa $k$ se resaltan la fila y la columna de $k$: un 1 nuevo aparece en $(i,j)$ cuando hay un 1 en $(i,k)$ y otro en $(k,j)$. En el dígrafo, las flechas nuevas aparecen punteadas. Al final, la matriz es la de alcanzabilidad.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#06-lab-2

### Práctica (en la terminal): Relaciones como conjuntos de pares en Python

Vas a escribir las relaciones de la ciudad como conjuntos de tuplas, revisar sus propiedades, calcular las clases de la equivalencia que generan las avenidas cortas y correr Warshall sobre la noche de obras. No necesitas instalar nada. Entra a la carpeta `discretas` y activa el entorno (si no la tienes, créala como en la primera práctica del capítulo 5).

1. Guarda este programa como `relaciones.py`:

```
"""Relaciones sobre los barrios de Ciudad Ejemplo: propiedades, clases de equivalencia y Warshall.

Una relación es un conjunto de pares. Sin bibliotecas. Uso: python relaciones.py
"""
BARRIOS = "CPMVDREB"          # Centro, Puerto, Mirador, La Vega, El Prado, San Rafael, Los Cedros, Bellavista
AVENIDAS = {("C", "P"): 3, ("C", "M"): 2, ("C", "V"): 4, ("C", "D"): 5, ("P", "M"): 4, ("P", "B"): 6,
            ("M", "V"): 3, ("V", "D"): 2, ("V", "R"): 4, ("D", "E"): 3, ("R", "E"): 5, ("R", "B"): 2,
            ("E", "B"): 6, ("M", "R"): 7}

def simetrica(pares):
    return pares | {(b, a) for (a, b) in pares}

def propiedades(R, A):
    return {
        "reflexiva": all((a, a) in R for a in A),
        "simétrica": all((b, a) in R for (a, b) in R),
        "antisimétrica": all(a == b or (b, a) not in R for (a, b) in R),
        "transitiva": all((a, d) in R for (a, b) in R for (c, d) in R if b == c),
    }

def warshall(R, A):
    """Clausura transitiva: en la etapa k se permiten caminos que pasan por los k primeros elementos."""
    W = set(R)
    for k in A:
        W |= {(i, j) for (i, k2) in W if k2 == k for (k3, j) in W if k3 == k}
    return W

def clases(R, A):
    """Clases de la equivalencia generada por R (clausura reflexiva, simétrica y transitiva)."""
    E = warshall(simetrica(R) | {(a, a) for a in A}, A)
    vistas, salida = set(), []
    for a in A:
        if a not in vistas:
            clase = sorted(b for b in A if (a, b) in E)
            vistas |= set(clase)
            salida.append("".join(clase))
    return salida

# 1. «Hay una avenida directa entre x e y»
avenida = simetrica(set(AVENIDAS))
print("Pares de la relación avenida:", len(avenida))
print("Propiedades:", propiedades(avenida, BARRIOS))

# 2. «x e y tienen el mismo número de avenidas»: una equivalencia
grado = {b: sum(1 for (x, y) in avenida if x == b) for b in BARRIOS}
mismo_grado = {(a, b) for a in BARRIOS for b in BARRIOS if grado[a] == grado[b]}
print("Grados:", grado)
print("Propiedades de mismo grado:", propiedades(mismo_grado, BARRIOS))
print("Clases por grado:", clases(mismo_grado, BARRIOS))

# 3. «Se puede ir de x a y por avenidas de a lo más u km»: la equivalencia generada
for u in range(1, 8):
    cortas = {par for par, km in AVENIDAS.items() if km <= u}
    print(f"Avenidas de a lo más {u} km -> clases:", clases(cortas, BARRIOS))

# 4. Warshall en una noche de obras con avenidas de un solo sentido
ESTACIONES = "PCMRB"
sentido = {("P", "C"), ("C", "M"), ("M", "P"), ("M", "R"), ("R", "B")}
cierre = warshall(sentido, ESTACIONES)
print("Clausura transitiva:", len(cierre), "pares")
for a in ESTACIONES:
    print(" ", a, "->", "".join(b for b in ESTACIONES if (a, b) in cierre) or "(ninguno)")
```

2. Córrelo:

```
# Windows
python relaciones.py

# macOS y Linux
python3 relaciones.py
```

3. Cambia la propiedad transitiva por una versión que imprima el primer trío $(a,b,c)$ que la rompe en la relación avenida.

**Qué observar:** la relación avenida tiene 28 pares y solo es simétrica. «Mismo grado» cumple reflexiva, simétrica y transitiva, y sus clases son `CMRV` y `BDEP`. Con avenidas de a lo más 2 km quedan cinco clases (`CM`, `P`, `DV`, `BR`, `E`); con 3 km, dos (`CDEMPV` y `BR`); desde 4 km, una sola: toda la ciudad. En la noche de obras la clausura tiene 16 pares, como en el [Ejemplo 6.15](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#rel-ej-warshall). Fíjate en que `warshall` usa los barrios como los $k$ del algoritmo, en el orden en que aparecen.

## Relaciones n-arias: el puente hacia las bases de datos relacionales

Una avenida tiene dos extremos y un largo. Para guardar las tres cosas juntas hace falta una relación con tres lugares.

**Definición 6.16** (relación n-aria). Una **relación $n$-aria** (*n-ary relation*) sobre los conjuntos $A_1,\dots,A_n$ es un subconjunto de $A_1\times\cdots\times A_n$. Sus elementos son **tuplas** (*tuples*) $(a_1,\dots,a_n)$.

La relación $\mathsf{Avenida}\subseteq\mathcal B\times\mathcal B\times\mathbb N$ tiene 14 tuplas, de $(C,P,3)$ a $(M,R,7)$. Si se la escribe como tabla, con una fila por tupla y una columna por lugar, es exactamente una tabla de una base de datos. En 1970, Edgar F. Codd, investigador de IBM, propuso en el artículo «A Relational Model of Data for Large Shared Data Banks» organizar los datos así, como relaciones matemáticas, y consultarlos con operaciones sobre conjuntos. De ese artículo vienen las bases de datos **relacionales** (*relational databases*) y el lenguaje SQL, en las que hoy corren desde los bancos hasta los teléfonos: PostgreSQL, MySQL, SQL Server, Oracle o SQLite.

Las operaciones básicas del **álgebra relacional** (*relational algebra*) son operaciones de este capítulo:

- **Selección** $\sigma$: quedarse con las tuplas que cumplen una condición, como $\sigma_{\text{km}\le3}(\mathsf{Avenida})$, las seis avenidas cortas.
- **Proyección** $\pi$: quedarse con algunas columnas. $\pi_{\text{origen},\text{destino}}(\mathsf{Avenida})$ es la relación binaria de las avenidas en un sentido.
- **Unión** y **diferencia**, las de conjuntos. La clausura simétrica es la unión de una relación con su inversa.
- **Junta** (*join*) $\bowtie$: combinar dos tablas por una columna común. La composición $S\circ R$ es una junta de $R$ y $S$ por la columna del medio, seguida de una proyección que la olvida.

*Diagrama: **Una tabla es una relación; una junta es una composición.** Arriba, la tabla `avenida(origen, destino, km)` con algunas filas, y al lado la misma información como pares con un largo. Abajo, la junta de `tramo` consigo misma por la columna del medio: cada fila de la izquierda con destino Centro se empareja con cada fila de la derecha con origen Centro, y al proyectar quedan los pares a dos tramos de distancia. A la derecha, la consulta SQL que lo hace.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html#06-diagrama-6))

Un último detalle conecta con las clausuras. El álgebra relacional de Codd no puede calcular la clausura transitiva de una tabla, porque cada consulta da un número fijo de pasos de composición. Por eso el estándar SQL:1999 agregó las consultas recursivas con `WITH RECURSIVE`, que repiten una composición hasta que no aparecen filas nuevas: es la clausura transitiva calculada por la base de datos. El diseño de esquemas, las claves, la normalización y la ejecución de consultas están en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html).

### Práctica (en la terminal): Las avenidas como tabla en SQLite

Vas a cargar los barrios y las avenidas en una base de datos SQLite en memoria, que viene incluida con Python, y a escribir una selección con junta, una composición y una clausura transitiva con `WITH RECURSIVE`. Entra a `discretas` y activa el entorno.

1. Guarda este programa como `ciudad_sql.py`:

```
"""Relaciones como tablas: las avenidas de Ciudad Ejemplo en SQLite, con una consulta recursiva.

sqlite3 viene con Python: no hay que instalar nada. Uso: python ciudad_sql.py
"""
import sqlite3

AVENIDAS = [("C", "P", 3), ("C", "M", 2), ("C", "V", 4), ("C", "D", 5), ("P", "M", 4), ("P", "B", 6),
            ("M", "V", 3), ("V", "D", 2), ("V", "R", 4), ("D", "E", 3), ("R", "E", 5), ("R", "B", 2),
            ("E", "B", 6), ("M", "R", 7)]
BARRIOS = [("C", "Centro"), ("P", "Puerto"), ("M", "Mirador"), ("V", "La Vega"), ("D", "El Prado"),
           ("R", "San Rafael"), ("E", "Los Cedros"), ("B", "Bellavista")]

db = sqlite3.connect(":memory:")                      # una base de datos en memoria
db.execute("CREATE TABLE barrio (codigo TEXT PRIMARY KEY, nombre TEXT)")
db.execute("CREATE TABLE avenida (origen TEXT, destino TEXT, km INTEGER)")
db.executemany("INSERT INTO barrio VALUES (?, ?)", BARRIOS)
db.executemany("INSERT INTO avenida VALUES (?, ?, ?)", AVENIDAS)
db.execute("CREATE VIEW tramo AS SELECT origen, destino, km FROM avenida "
           "UNION SELECT destino, origen, km FROM avenida")          # la clausura simétrica

# Selección y proyección: las avenidas cortas, con los nombres (un join con la tabla barrio)
print("Avenidas de a lo más 3 km:")
for fila in db.execute("""SELECT a.nombre, b.nombre, t.km FROM avenida t
                          JOIN barrio a ON a.codigo = t.origen JOIN barrio b ON b.codigo = t.destino
                          WHERE t.km <= 3 ORDER BY t.km"""):
    print("  ", fila)

# Composición: barrios a dos avenidas de Puerto (tramo ∘ tramo, un join de la vista consigo misma)
dos = db.execute("""SELECT DISTINCT t2.destino FROM tramo t1 JOIN tramo t2 ON t1.destino = t2.origen
                    WHERE t1.origen = 'P' ORDER BY 1""").fetchall()
print("A exactamente dos avenidas de Puerto:", [d for (d,) in dos])

# Clausura transitiva con WITH RECURSIVE: adónde se llega desde Puerto con avenidas de a lo más 3 km
alcanzables = db.execute("""
    WITH RECURSIVE llega(barrio) AS (
        SELECT 'P'
        UNION
        SELECT t.destino FROM tramo t JOIN llega l ON t.origen = l.barrio WHERE t.km <= 3
    )
    SELECT nombre FROM barrio WHERE codigo IN (SELECT barrio FROM llega) ORDER BY nombre""").fetchall()
print("Desde Puerto, por avenidas de a lo más 3 km:", [n for (n,) in alcanzables])
```

2. Córrelo:

```
# Windows
python ciudad_sql.py

# macOS y Linux
python3 ciudad_sql.py
```

3. Cambia `t.km <= 3` por `t.km <= 2` en la consulta recursiva y compara con las clases de la práctica anterior.

**Qué observar:** la selección devuelve las seis avenidas de a lo más 3 km, ordenadas por largo. La composición da siete barrios (C, D, E, M, P, R, V): todos menos Bellavista, que es vecino directo de Puerto pero no está a dos tramos, y con Puerto incluido, por la ida y vuelta. La consulta recursiva devuelve la clase de Puerto en la equivalencia generada por las avenidas cortas: Centro, El Prado, La Vega, Los Cedros, Mirador y Puerto, los mismos seis de la práctica anterior. La palabra `UNION` (y no `UNION ALL`) es la que descarta las filas repetidas y hace que la recursión termine.

> **En la práctica.** **Las relaciones en los sistemas de una ciudad.** El catastro de una ciudad real guarda cada predio con su barrio: es la relación «mismo barrio», y cuando se redibuja un límite, se cambia una partición. Los sistemas de información geográfica, como PostGIS sobre PostgreSQL o QGIS, calculan con relaciones espaciales («está dentro de», «toca a», «cruza a») que tienen exactamente las propiedades de este capítulo: «está dentro de» es reflexiva, antisimétrica y transitiva, y «toca a» es simétrica pero no transitiva. El modelo de esas relaciones está estandarizado (el modelo DE-9IM del Open Geospatial Consortium), y las consultas que responden «¿qué barrios atraviesa esta línea de metro?» son juntas espaciales entre dos tablas.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Sobre $\{1,2,3,4\}$, decide qué propiedades tiene la relación $R$ formada por los cuatro pares de la diagonal, $(1,1)$ a $(4,4)$, más $(1,2)$, $(2,1)$ y $(3,4)$.

**Pista.** Revisa la diagonal, los pares invertidos y los caminos de dos flechas.

**Solución.** Reflexiva (toda la diagonal). No simétrica: $(3,4)$ sin $(4,3)$. No antisimétrica: $(1,2)$ y $(2,1)$. Transitiva: los caminos de dos flechas son $1\to2\to1$, $2\to1\to2$ y los que pasan por lazos, y todos tienen su atajo.

**Ejercicio 6.2** ★☆☆. ¿Cuántas relaciones simétricas y reflexivas hay sobre un conjunto de $n$ elementos?

**Pista.** La diagonal está obligada y cada pareja $\{(a,b),(b,a)\}$ entra completa o no entra.

**Solución.** $2^{n(n-1)/2}$. Para $n=3$ son 8.

**Ejercicio 6.3** ★★☆. Sobre las placas de Ciudad Ejemplo, sea $x\sim y$ si $x$ e $y$ tienen los mismos tres dígitos. Demuestra que es una equivalencia, di cuántas clases tiene y cuántas placas hay en cada una.

**Pista.** Es el núcleo de la función «parte numérica de la placa».

**Solución.** Es el núcleo de $f(\text{placa})=$ sus tres dígitos, así que es una equivalencia. Hay $10^3=1.000$ clases, una por cada parte numérica, con $26^3=17.576$ placas cada una.

**Ejercicio 6.4** ★★☆. Demuestra que si $R$ es simétrica, también lo es $t(R)$. Concluye que $t(s(r(R)))$ es una equivalencia.

**Pista.** Un camino de $a$ a $b$ en una relación simétrica, recorrido al revés, es un camino de $b$ a $a$.

**Solución.** Si $a\,t(R)\,b$, hay un camino $a=x_0\,R\,x_1\,R\cdots R\,x_k=b$. Por simetría $x_{i+1}\,R\,x_i$, y el camino al revés da $b\,t(R)\,a$. Para la conclusión: $r(R)$ es reflexiva; $s$ y $t$ solo agregan pares, así que conservan la reflexividad; $s(r(R))$ es simétrica y, por lo anterior, $t$ la conserva; y $t$ da transitividad.

**Ejercicio 6.5** ★★☆. Calcula a mano la clausura transitiva de $R=\{(1,2),(2,3),(3,4),(4,2)\}$ con Warshall, mostrando qué pares agrega cada etapa.

**Pista.** El 1 no tiene flechas de llegada, así que la etapa 1 no agrega nada.

**Solución.** Etapa 1: nada. Etapa 2: $(1,3)$ y $(4,3)$. Etapa 3: $(1,4)$, $(2,4)$ y $(4,4)$. Etapa 4: $(2,2)$, $(3,2)$ y $(3,3)$. El 1 llega a $2,3,4$, y cada uno de $2,3,4$ llega a $2,3,4$: 12 pares.

**Ejercicio 6.6** ★★★. Demuestra que el número de relaciones antisimétricas y reflexivas sobre un conjunto de $n$ elementos es $3^{n(n-1)/2}$, y úsalo para mostrar que, cuando $n$ crece, la fracción de relaciones antisimétricas entre todas tiende a 0.

**Pista.** Compara $2^n3^{n(n-1)/2}$ con $2^{n^2}=2^n\cdot4^{n(n-1)/2}$.

**Solución.** La diagonal está obligada y cada pareja tiene 3 opciones: $3^{n(n-1)/2}$. La fracción de antisimétricas es $\frac{2^n3^{n(n-1)/2}}{2^n4^{n(n-1)/2}}=(3/4)^{n(n-1)/2}\to0$.

## Con la IA

### Prompt para la IA: Buscar contraejemplos

```
Para cada una de las 16 combinaciones de reflexiva, simétrica, antisimétrica y transitiva (sí o no), dame una relación sobre $\{1,2,3\}$ que tenga exactamente esas propiedades, o explícame por qué no existe. Muéstramelas como matrices y déjame verificar una antes de seguir.
```

### Prompt para la IA: Revisar mi demostración

```
Te paso mi demostración de que las clases de una equivalencia forman una partición. Dime qué propiedad de la relación usé en cada paso y si me faltó demostrar que las clases no son vacías o que cubren el conjunto.
```

## La idea clave

Una relación es un conjunto de pares, y se puede ver como matriz o como dígrafo; sus propiedades (reflexiva, simétrica, antisimétrica, transitiva) son condiciones sobre la diagonal, sobre la traspuesta y sobre los caminos de dos flechas. Las relaciones reflexivas, simétricas y transitivas, las de equivalencia, son exactamente las que parten un conjunto en clases: los barrios de la ciudad son las clases de «mismo barrio», y cada clase se puede representar por un elemento. Cuando a una relación le faltan pares, la clausura agrega los mínimos necesarios, y la transitiva se calcula con Warshall en $n^3$ pasos. Las relaciones con más lugares son las tablas de las bases de datos, y la composición es su junta. Lo que se lleva el capítulo: **una relación de equivalencia y una partición son la misma cosa vista de dos lados**.

## Pruébate

### Pruébate

- **¿Cómo se ve en la matriz que una relación es simétrica?**
  Respuesta: La matriz es igual a su traspuesta: el 1 de la casilla $(a,b)$ está también en $(b,a)$.
- **¿Por qué «hay una avenida directa» no es transitiva?**
  Respuesta: Porque hay avenida de Centro a Puerto y de Puerto a Bellavista, pero no de Centro a Bellavista.
- **¿Cuántas clases tiene «mismo número de avenidas» sobre los barrios?**
  Respuesta: Dos: {Centro, Mirador, La Vega, San Rafael}, con 4 avenidas, y {Puerto, El Prado, Los Cedros, Bellavista}, con 3.
- **¿Cuántas equivalencias hay sobre un conjunto de 4 elementos?**
  Respuesta: Tantas como particiones: el número de Bell $B_4=15$.
- **¿Qué agrega la etapa $k$ de Warshall?**
  Respuesta: Los pares $(i,j)$ que todavía no estaban y para los que hay un camino de $i$ a $k$ y otro de $k$ a $j$, es decir, los caminos que pasan por $k$.
- **¿Por qué se aplica la clausura simétrica antes que la transitiva para obtener una equivalencia?**
  Respuesta: Porque la simétrica puede romper la transitividad, mientras que la transitiva conserva la simetría.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuántas relaciones transitivas hay sobre un conjunto de 4 elementos y hasta qué $n$ se conoce ese número?
   Pista: busca «number of transitive relations OEIS A006905».
2. ¿Qué es la función inversa de Ackermann y por qué aparece en el costo de la estructura de unión y búsqueda?
   Pista: busca «union find inverse Ackermann Tarjan 1975».
3. ¿Qué son las formas normales de Codd y qué problema de las tablas resuelve la tercera forma normal?
   Pista: busca «third normal form functional dependency».
4. ¿Cómo demostraron Aho y Ullman que ninguna consulta del álgebra relacional calcula la clausura transitiva de cualquier tabla?
   Pista: busca «Aho Ullman 1979 universality of data retrieval languages».
5. ¿Qué es Datalog y qué relación tiene con las consultas recursivas de SQL?
   Pista: busca «Datalog recursion transitive closure».

## Para saber más

### Para saber más

- [A Relational Model of Data for Large Shared Data Banks](https://www.seas.upenn.edu/~zives/03f/cis550/codd.pdf) · el artículo de Codd (1970), en PDF, en inglés
- [SQLite: WITH RECURSIVE](https://www.sqlite.org/lang_with.html) · la documentación de las consultas recursivas de SQLite, con ejemplos de clausuras, en inglés
- [Mathematics for Computer Science](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/) · el curso del MIT de Lehman, Leighton y Meyer, con un capítulo de relaciones y órdenes, en inglés
- [OEIS, A000110](https://oeis.org/A000110) · los números de Bell en la enciclopedia de sucesiones, en inglés
