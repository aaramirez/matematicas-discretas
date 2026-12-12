# Matemáticas discretas

> La matemática de lo que se cuenta y se conecta: inducción, combinatoria, recurrencias y funciones generadoras, relaciones y órdenes, teoría de grafos, teoría de números y probabilidad discreta, sobre la red de una ciudad.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/matematicas-discretas/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/matematicas-discretas/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Contar y demostrar

La inducción para demostrar sobre todos los naturales y las reglas para contar sin enumerar.

### 01. Inducción y recursión

Demostrar algo para infinitos casos con un paso base y un paso inductivo, y definir objetos que se construyen a sí mismos.

- Lo discreto frente a lo continuo: por qué la computación vive en lo discreto
- El principio de inducción y el buen orden de los naturales
- Inducción fuerte: suponer todos los casos anteriores
- Definiciones recursivas: sucesiones, conjuntos y cadenas
- Inducción estructural sobre listas y árboles
- Errores clásicos: la demostración de que todos los caballos son del mismo color
- De la recursión al programa: la correspondencia con las funciones recursivas

**Laboratorios**

- La fila de dominós: mueve el paso base y el paso inductivo y mira cuándo caen todas las fichas
- Las torres de Hanói: resuelve con 3 a 8 discos y compara los movimientos con la fórmula 2ⁿ − 1

**La idea clave:** Para demostrar algo de todos los casos, basta demostrar el primero y que cada caso arrastra al siguiente.

### 02. Conteo: permutaciones y combinaciones

Reglas de suma y de producto, permutaciones, combinaciones y coeficientes binomiales para contar sin enumerar.

- Las placas de la ciudad: la regla del producto
- La regla de la suma y la del cociente
- Permutaciones: con y sin repetición
- Combinaciones y el coeficiente binomial
- Estrellas y barras: repartir objetos iguales
- El triángulo de Pascal y el teorema del binomio
- Demostraciones combinatorias: contar lo mismo de dos maneras

**Laboratorios**

- La calculadora de conteo: elige si importa el orden y si se repite, y mira la fórmula y la lista de casos
- Rutas en la cuadrícula de calles: cuenta los caminos más cortos entre dos esquinas y compara con C(m+n, n)
- El triángulo de Pascal que se colorea: marca los impares y aparece el triángulo de Sierpinski

**La idea clave:** Contar es encontrar una biyección con algo que ya se sabe contar.

### 03. El palomar y la inclusión-exclusión

Dos principios que parecen obvios y demuestran resultados sorprendentes, de los desarreglos a los números de Ramsey.

- El principio del palomar y su versión generalizada
- Aplicaciones: subsucesiones monótonas (Erdős-Szekeres) y colisiones de *hashing*
- La inclusión-exclusión para dos, tres y n conjuntos
- Desarreglos: nadie recibe su propio sombrero
- Funciones sobreyectivas y números de Stirling de segunda especie
- Teoría de Ramsey: entre seis personas, tres se conocen o tres no se conocen

**Laboratorios**

- El juego de Ramsey: colorea las aristas de K₆ en dos colores e intenta evitar un triángulo de un solo color
- El diagrama de Venn de inclusión-exclusión: agrega conjuntos y mira qué zonas se suman y cuáles se restan

**La idea clave:** Si hay más objetos que cajas, alguna caja se repite; si los conjuntos se solapan, se suma y se corrige.

## Parte 2 · Recurrencias

Cuando el conteo de hoy depende del de ayer: resolver recurrencias con ecuaciones y con series.

### 04. Relaciones de recurrencia

Modelar con recurrencias y resolverlas: lineales homogéneas, no homogéneas y de divide y vencerás.

- Modelar con recurrencias: Fibonacci, conejos y escaleras
- Recurrencias lineales homogéneas y la ecuación característica
- Raíces repetidas y raíces complejas
- Recurrencias no homogéneas: la solución particular
- Divide y vencerás y el teorema maestro, demostrado
- El análisis de algoritmos concretos está en Algoritmos

**Laboratorios**

- Escribe una recurrencia y sus condiciones iniciales: mira los términos y la fórmula cerrada lado a lado
- El árbol de recursión de T(n) = aT(n/b) + f(n): mueve a, b y f y mira qué nivel domina

**La idea clave:** Una recurrencia lineal se resuelve con las raíces de un polinomio.

### 05. Funciones generadoras

Guardar una sucesión entera en una serie de potencias y contar multiplicando polinomios.

- Una sucesión como tendedero de coeficientes
- Series formales de potencias y sus operaciones
- Resolver recurrencias con funciones generadoras
- Contar con productos: monedas, dados y particiones de enteros
- Los números de Catalan: paréntesis, árboles binarios y triangulaciones
- Funciones generadoras exponenciales

**Laboratorios**

- El cambio de monedas: elige las denominaciones y mira cómo el producto de polinomios cuenta las formas de pagar
- Catalan en cuatro disfraces: para n dado, recorre los paréntesis balanceados, los árboles y las triangulaciones

**La idea clave:** Convertir un problema de conteo en álgebra de series y leer la respuesta en los coeficientes.

## Parte 3 · Relaciones y órdenes

Cómo se vinculan los elementos de un conjunto: equivalencias que agrupan y órdenes que jerarquizan.

### 06. Relaciones y relaciones de equivalencia

Propiedades de una relación, sus clausuras y las equivalencias que parten un conjunto en clases.

- Relaciones como conjuntos de pares, matrices y dígrafos
- Reflexiva, simétrica, antisimétrica y transitiva
- Relaciones de equivalencia y particiones: los barrios de la ciudad
- Clausuras reflexiva, simétrica y transitiva
- Composición de relaciones y la clausura transitiva de Warshall
- Relaciones n-arias: el puente hacia las bases de datos relacionales

**Laboratorios**

- La matriz de una relación: marca pares y mira qué propiedades se cumplen y cuáles se rompen
- Clausura transitiva paso a paso: el algoritmo de Warshall llena la matriz de alcanzabilidad

**La idea clave:** Una relación de equivalencia y una partición son la misma cosa vista de dos lados.

### 07. Órdenes parciales y retículos

Diagramas de Hasse, orden topológico, cadenas y anticadenas, y retículos como el álgebra de Boole.

- Órdenes parciales y totales: la divisibilidad y la inclusión
- Diagramas de Hasse
- Elementos maximales, mínimos y cotas
- Orden topológico: las obras de la ciudad que dependen unas de otras
- Cadenas, anticadenas y el teorema de Dilworth
- Retículos y el álgebra de Boole como retículo (las compuertas están en Arquitectura del computador)

**Laboratorios**

- El diagrama de Hasse de los divisores de n: cambia n y mira cómo cambia la forma
- Ordena las obras: arrastra tareas respetando las dependencias y mira todos los órdenes topológicos válidos

**La idea clave:** Un orden parcial se dibuja sin flechas redundantes y siempre admite un orden total compatible.

## Parte 4 · Grafos

La ciudad como vértices y aristas: recorridos, árboles, colores y mapas planos.

### 08. Grafos: vértices, aristas y grados

Definiciones, representaciones, isomorfismo, conexidad y grafos bipartitos.

- Los puentes de Königsberg (1736) y el nacimiento de la teoría de grafos
- Grafos, multigrafos y dígrafos
- Grados y el lema del apretón de manos
- Representaciones: listas y matrices de adyacencia
- Isomorfismo: cuándo dos dibujos son el mismo grafo
- Caminos, ciclos y componentes conexas
- Grafos bipartitos y la caracterización por ciclos impares

**Laboratorios**

- El editor de grafos: dibuja la red de calles y mira grados, matriz de adyacencia y componentes en vivo
- ¿Son isomorfos? Arrastra los vértices de un grafo hasta que coincida con el otro

**La idea clave:** Muchos problemas cambian de cara al verlos como un grafo: lo que importa es quién se conecta con quién.

### 09. Circuitos de Euler y ciclos de Hamilton

Recorrer cada calle una vez o visitar cada esquina una vez: un problema fácil y uno difícil.

- El teorema de Euler, demostrado: cuándo existe un circuito euleriano
- El algoritmo de Hierholzer
- El camión de la basura y el problema del cartero chino
- Ciclos hamiltonianos: los teoremas de Dirac y de Ore
- Por qué Hamilton es difícil: un adelanto de la NP-completitud (en Teoría de la computación)
- Los algoritmos de caminos mínimos están en Algoritmos

**Laboratorios**

- Recorre cada calle una vez: el laboratorio marca los vértices de grado impar y te dice si es posible
- Hierholzer animado: mira cómo se empalman los ciclos hasta formar el circuito

**La idea clave:** Euler se decide contando grados; Hamilton no tiene un criterio tan simple.

### 10. Árboles y árboles generadores

Las caracterizaciones de un árbol, los árboles con raíz y cuántos árboles generadores tiene un grafo.

- Cinco definiciones equivalentes de árbol, demostradas
- Árboles con raíz, binarios y de decisión
- Árboles generadores: la red de fibra mínima que une la ciudad
- La fórmula de Cayley: nⁿ⁻² árboles y los códigos de Prüfer
- El teorema de la matriz-árbol de Kirchhoff
- Kruskal y Prim como algoritmos están en Algoritmos

**Laboratorios**

- Prüfer en las dos direcciones: dibuja un árbol y obtén su código, o escribe el código y aparece el árbol
- Cuenta árboles generadores: dibuja un grafo y compara el conteo exhaustivo con el determinante de Kirchhoff

**La idea clave:** Un árbol es el grafo conexo más austero: quitar una arista lo rompe y agregar una crea un ciclo.

### 11. Coloración, planaridad y emparejamientos

Cuántos colores necesita un grafo, cuándo se dibuja sin cruces y cuándo se pueden emparejar todos.

- Las fases del semáforo: coloración de vértices y número cromático
- Cotas y el algoritmo voraz; el teorema de Brooks
- Grafos planos y la fórmula de Euler V − E + F = 2
- K₅ y K₃,₃: el teorema de Kuratowski
- El teorema de los cuatro colores y la primera demostración por computadora
- Emparejamientos: el teorema de Hall y el de König

**Laboratorios**

- Las fases del semáforo: colorea el grafo de conflictos de un cruce y busca el mínimo de colores
- Desenreda el grafo: arrastra vértices para quitar los cruces, o descubre que contiene K₅ o K₃,₃
- La condición de Hall: forma parejas entre conductores y rutas y mira el subconjunto que lo impide

**La idea clave:** Los conflictos se modelan como aristas y los recursos como colores.

## Parte 5 · Números y azar

La aritmética de los enteros, base de la criptografía, y el azar sobre conjuntos finitos.

### 12. Divisibilidad, primos y el algoritmo de Euclides

Divisores, primos, el teorema fundamental de la aritmética y el máximo común divisor con Euclides.

- Divisibilidad y el algoritmo de la división
- Números primos: infinitud (Euclides) y la criba de Eratóstenes
- El teorema fundamental de la aritmética, demostrado
- El máximo común divisor y el algoritmo de Euclides
- Euclides extendido y la identidad de Bézout
- Cuántos pasos da Euclides: el teorema de Lamé y Fibonacci

**Laboratorios**

- La criba de Eratóstenes animada: tacha múltiplos y mira quedar los primos
- Euclides extendido paso a paso: escribe dos números y mira la tabla de cocientes y los coeficientes de Bézout

**La idea clave:** El máximo común divisor se calcula sin factorizar, en un número de pasos logarítmico.

### 13. Aritmética modular y congruencias

Contar en un reloj: inversos, los teoremas de Fermat y de Euler, el teorema chino del resto y la puerta a RSA.

- Congruencias y la aritmética del reloj
- Inversos modulares y cuándo existen
- El pequeño teorema de Fermat y el teorema de Euler con la función φ
- El teorema chino del resto: los buses de dos líneas que coinciden
- Exponenciación rápida por cuadrados
- Dígitos de control: cédulas, tarjetas y códigos de barras
- Un adelanto de RSA; la criptografía completa está en Criptografía

**Laboratorios**

- El reloj modular: elige n y a, y mira la tabla de multiplicar y qué elementos tienen inverso
- El teorema chino del resto: dos líneas de bus con frecuencias distintas y el próximo minuto en que coinciden
- RSA de juguete: elige dos primos pequeños, cifra un mensaje y descífralo

**La idea clave:** Trabajar módulo n mantiene los números pequeños y conserva las operaciones.

### 14. Probabilidad discreta

Probabilidad sobre espacios finitos contada con combinatoria, esperanza lineal y el método probabilístico.

- Espacios muestrales finitos: probabilidad como conteo
- Probabilidad condicional, independencia y el teorema de Bayes
- Variables aleatorias y la linealidad de la esperanza
- La paradoja del cumpleaños y las colisiones de *hashing*
- El método probabilístico de Erdős: demostrar que algo existe sin construirlo
- Las distribuciones y la estadística a fondo están en Probabilidad y estadística

**Laboratorios**

- La paradoja del cumpleaños: mueve el número de personas y compara la fórmula con mil simulaciones
- Linealidad de la esperanza: cuántos pasajeros se sientan en su puesto si todos eligen al azar

**La idea clave:** La esperanza de una suma es la suma de las esperanzas, aunque las variables dependan entre sí.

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

---

# Relaciones de recurrencia

*¿De cuántas maneras se sube la escalera de la estación Mirador? ¿Cuántos movimientos pide Hanói con 20 discos? ¿Cuánto tarda un algoritmo que parte el problema en mitades? Cuando el conteo de hoy depende del de ayer, aparece una recurrencia, y este capítulo enseña a resolverla: con las raíces de un polinomio y, para divide y vencerás, con el teorema maestro.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html.

El material de Computación está en proceso de curado: puede tener errores.

## Modelar con recurrencias: Fibonacci, conejos y escaleras

La estación Mirador de la Línea 1 tiene una escalera de 10 escalones. Un niño la sube de a uno o de a dos escalones, como le dé la gana. ¿De cuántas maneras distintas puede subirla? Enumerarlas es tedioso, pero hay un atajo: mirar el **primer** paso. Si sube uno, le quedan 9 escalones; si sube dos, le quedan 8. Así que las maneras de subir 10 son las de subir 9 más las de subir 8.

> **Imagínalo así.** Es como heredar una receta: no hace falta escribirla de cero para cada generación, basta con decir qué cambia respecto de la anterior. Una recurrencia describe cada término por su relación con los anteriores, y con eso, más el punto de partida, la sucesión queda completamente determinada.

Si $E_n$ es el número de maneras de subir $n$ escalones, el argumento da $E_n = E_{n-1} + E_{n-2}$ para $n \ge 2$, con $E_0 = 1$ (subir cero escalones: una manera, no hacer nada) y $E_1 = 1$. Los valores son $1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89$: la escalera de 10 escalones se sube de $E_{10} = 89$ maneras.

**Definición 4.1** (relación de recurrencia). Una **relación de recurrencia** (*recurrence relation*) para una sucesión $(a_n)$ es una ecuación que expresa $a_n$ en función de términos anteriores, válida para todo $n$ a partir de cierto valor. Las **condiciones iniciales** (*initial conditions*) son los valores de los primeros términos. Una **solución** es una sucesión que cumple la ecuación; una **fórmula cerrada** (*closed form*) la da como función explícita de $n$.

*Diagrama: **Las maneras de subir 4 escalones, según el primer paso.** A la izquierda, las tres maneras que empiezan con un paso de 1 (y siguen con alguna de las 3 maneras de subir los 3 escalones restantes): 1-1-1-1, 1-1-2 y 1-2-1. A la derecha, las dos que empiezan con un paso de 2 (y siguen con alguna de las 2 maneras de subir 2): 2-1-1 y 2-2. En total $E_4 = E_3 + E_2 = 3 + 2 = 5$. Abajo, la sucesión 1, 1, 2, 3, 5, 8, 13, …, 89 hasta los 10 escalones de la estación Mirador.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html#04-diagrama-1))

La misma sucesión apareció en 1202, en el *Liber Abaci* de Leonardo de Pisa, llamado Fibonacci, con un problema de conejos: una pareja recién nacida madura en un mes y desde entonces produce una pareja nueva cada mes, que hace lo mismo. Las parejas del mes $n$ son las del mes anterior (los conejos no mueren) más las recién nacidas, que son tantas como las parejas maduras, es decir, las que ya existían hace dos meses. Es la recurrencia de Fibonacci, $F_n = F_{n-1} + F_{n-2}$, con $F_0 = 0$ y $F_1 = 1$; la escalera es la misma sucesión corrida un lugar: $E_n = F_{n+1}$.

Otras recurrencias ya aparecieron en el curso: los movimientos de Hanói, $H_n = 2H_{n-1} + 1$; los desarreglos, $D_n = (n-1)(D_{n-1} + D_{n-2})$; los números de Stirling, en dos índices. Y otras más modelan situaciones de la ciudad:

- **Cadenas sin dos unos seguidos.** Un semáforo registra cada minuto un 1 si hubo una falla y un 0 si no; una regla de calidad prohíbe dos fallas seguidas. Si $c_n$ cuenta las cadenas válidas de largo $n$, mirando el primer símbolo: si es 0, sigue cualquier cadena válida de largo $n-1$; si es 1, el siguiente es 0 y sigue una de largo $n - 2$. Otra vez $c_n = c_{n-1} + c_{n-2}$, con $c_1 = 2$ y $c_2 = 3$: $c_n = F_{n+2}$.
- **Un saldo con interés y cuota fija.** Si un préstamo tiene saldo $s_n$ después de $n$ meses, interés mensual $i$ y cuota $c$, entonces $s_n = (1+i)s_{n-1} - c$. Es una recurrencia «no homogénea», por el término $-c$, como la de Hanói.
- **Divide y vencerás.** Un algoritmo que parte un problema de tamaño $n$ en dos mitades, resuelve cada una y junta los resultados con $n$ operaciones, tarda $T(n) = 2T(n/2) + n$. Es la recurrencia de la última sección.

## Recurrencias lineales homogéneas y la ecuación característica

Calcular $F_{100}$ con la recurrencia exige calcular los 99 anteriores. Una fórmula cerrada da el valor de una vez, y además dice cómo crece la sucesión. Para la familia más importante de recurrencias hay un método general.

**Definición 4.2** (recurrencia lineal homogénea con coeficientes constantes). Una recurrencia de la forma

$$
a_n = c_1 a_{n-1} + c_2 a_{n-2} + \dots + c_k a_{n-k}, \qquad n \ge k,
$$

con $c_1, \dots, c_k$ números fijos y $c_k \ne 0$, es **lineal**, **homogénea** (no hay términos que no dependan de la sucesión) y **de orden** $k$. Su **polinomio característico** (*characteristic polynomial*) es $x^k - c_1x^{k-1} - \dots - c_k$, y la ecuación que lo iguala a cero es la **ecuación característica**.

La idea es buscar soluciones de la forma más simple que se pueda: una potencia, $a_n = r^n$ con $r \ne 0$. Sustituyendo en una recurrencia de orden 2, $r^n = c_1 r^{n-1} + c_2 r^{n-2}$, y dividiendo por $r^{n-2}$, queda $r^2 = c_1 r + c_2$: **$r^n$ es solución si y solo si $r$ es raíz del polinomio característico**. Además, las soluciones se pueden sumar y multiplicar por constantes.

**Lema 4.3** (las soluciones forman un espacio vectorial). Si $(u_n)$ y $(v_n)$ cumplen una recurrencia lineal homogénea, también la cumple $(\alpha u_n + \beta v_n)$ para todos $\alpha, \beta$.

**Demostración · [Lema 4.3](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html#c4-lineal).** $\alpha u_n + \beta v_n = \alpha \sum_i c_i u_{n-i} + \beta \sum_i c_i v_{n-i} = \sum_i c_i (\alpha u_{n-i} + \beta v_{n-i})$. $\blacksquare$

∎

**Teorema 4.4** (raíces distintas). Sea $a_n = c_1 a_{n-1} + c_2 a_{n-2}$ con $c_2 \ne 0$, y supongamos que $x^2 - c_1 x - c_2$ tiene dos raíces distintas $r_1 \ne r_2$. Entonces una sucesión cumple la recurrencia si y solo si

$$
a_n = \alpha\, r_1^n + \beta\, r_2^n \quad \text{para todo } n \ge 0\tag{4.1}
$$

para algunas constantes $\alpha, \beta$, que quedan determinadas por $a_0$ y $a_1$.

**Demostración · [Teorema 4.4](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html#c4-raices-distintas).** Si $a_n$ tiene la forma [(4.1)](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html#eq:c4-general), cumple la recurrencia por el lema, porque $r_1^n$ y $r_2^n$ la cumplen. Recíprocamente, sea $(a_n)$ una solución. Buscamos $\alpha, \beta$ con

$$
\alpha + \beta = a_0, \qquad \alpha r_1 + \beta r_2 = a_1.
$$

El determinante del sistema es $r_2 - r_1 \ne 0$, así que tiene una única solución: $\alpha = (a_1 - a_0 r_2)/(r_1 - r_2)$ y $\beta = (a_0 r_1 - a_1)/(r_1 - r_2)$. Con esas constantes, $b_n = \alpha r_1^n + \beta r_2^n$ es una solución que coincide con $(a_n)$ en $n = 0$ y $n = 1$. Por inducción fuerte, coinciden en todo $n$: si coinciden en $n-1$ y en $n-2$, la recurrencia da el mismo valor para $a_n$ y para $b_n$. $\blacksquare$

∎

**Ejemplo 4.5** (la fórmula de Binet para Fibonacci). Para $F_n = F_{n-1} + F_{n-2}$ el polinomio es $x^2 - x - 1$, con raíces $\varphi = \frac{1 + \sqrt 5}{2} \approx 1{,}618$ (la **razón áurea**, *golden ratio*) y $\psi = \frac{1 - \sqrt 5}{2} \approx -0{,}618$. Las condiciones $F_0 = 0$ y $F_1 = 1$ dan $\alpha + \beta = 0$ y $\alpha\varphi + \beta\psi = 1$, así que $\alpha = 1/\sqrt5 = -\beta$:

$$
F_n = \frac{\varphi^n - \psi^n}{\sqrt 5}.
$$

Es la **fórmula de Binet** (1843), que ya conocían de Moivre y Euler. Como $|\psi| < 1$, el término $\psi^n/\sqrt5$ es menor que $1/2$ en valor absoluto, y $F_n$ es el entero más cercano a $\varphi^n/\sqrt5$: la sucesión crece como una potencia de $1{,}618$. Para la escalera, $E_{10} = F_{11} = \text{redondeo}(\varphi^{11}/\sqrt5) = \text{redondeo}(88{,}998) = 89$.

**Ejemplo 4.6** (dos raíces enteras). Para $a_n = a_{n-1} + 6a_{n-2}$ con $a_0 = 1$ y $a_1 = 8$: el polinomio $x^2 - x - 6 = (x - 3)(x + 2)$ tiene raíces $3$ y $-2$. De $\alpha + \beta = 1$ y $3\alpha - 2\beta = 8$ sale $\alpha = 2$, $\beta = -1$: $a_n = 2 \cdot 3^n - (-2)^n$. Comprobación: $a_2 = 8 + 6 = 14$ y $2 \cdot 9 - 4 = 14$.

*Diagrama: **El método de la ecuación característica, paso a paso.** En la columna izquierda, los cinco pasos: ① escribir la recurrencia; ② formar el polinomio característico; ③ hallar sus raíces; ④ escribir la forma general según el tipo de raíces (distintas, repetidas o complejas); ⑤ despejar las constantes con las condiciones iniciales. En la columna derecha, cada paso hecho con Fibonacci, hasta la fórmula de Binet.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html#04-diagrama-2))

> **Laboratorio interactivo: Escribe una recurrencia y sus condiciones iniciales: mira los términos y la fórmula cerrada lado a lado**
>
> Elige los coeficientes $c_1$ y $c_2$ de $a_n = c_1 a_{n-1} + c_2 a_{n-2} + d$, las condiciones iniciales y, si quieres, un término constante $d$. El laboratorio calcula las raíces, escribe la fórmula cerrada y compara, término a término, lo que da la recurrencia con lo que da la fórmula. Prueba los ejemplos de la lista: raíces distintas, una raíz doble y raíces complejas.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html#04-lab-1

## Raíces repetidas y raíces complejas

Si el polinomio característico tiene una raíz doble $r$, el método anterior da una sola potencia, $r^n$, y hace falta una segunda solución para ajustar las dos condiciones iniciales. La sorpresa es que $n r^n$ también sirve.

**Teorema 4.7** (raíz doble). Si $x^2 - c_1 x - c_2$ tiene una raíz doble $r \ne 0$, las soluciones de $a_n = c_1 a_{n-1} + c_2 a_{n-2}$ son exactamente $a_n = (\alpha + \beta n)\, r^n$.

**Demostración · [Teorema 4.7](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html#c4-raiz-doble).** Que $r$ sea raíz doble significa $x^2 - c_1x - c_2 = (x - r)^2$, es decir, $c_1 = 2r$ y $c_2 = -r^2$. Comprobamos que $n r^n$ es solución:

$$
c_1 (n-1) r^{n-1} + c_2 (n-2) r^{n-2} = 2(n-1) r^n - (n-2) r^n = n r^n.
$$

Por el lema, toda $(\alpha + \beta n) r^n$ es solución. Para ajustar $a_0$ y $a_1$ hay que resolver $\alpha = a_0$ y $(\alpha + \beta) r = a_1$, que tiene solución única porque $r \ne 0$; y, como en el teorema anterior, dos soluciones que coinciden en $n = 0, 1$ coinciden siempre. $\blacksquare$

∎

Por ejemplo, $a_n = 4a_{n-1} - 4a_{n-2}$ con $a_0 = 1$ y $a_1 = 4$ tiene polinomio $(x - 2)^2$, y de $\alpha = 1$, $2(1 + \beta) = 4$ sale $a_n = (n + 1)\,2^n$. El factor $n$ hace que crezca un poco más rápido que $2^n$.

Si las raíces son **complejas**, la fórmula [(4.1)](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html#eq:c4-general) sigue valiendo (la demostración no usó que fueran reales), pero conviene escribirla sin números imaginarios. Si los coeficientes son reales, las raíces complejas vienen en pares conjugados $\rho e^{\pm i\theta} = \rho(\cos\theta \pm i \sin\theta)$, y por la fórmula de De Moivre, $(\rho e^{i\theta})^n = \rho^n(\cos n\theta + i\sin n\theta)$.

**Teorema 4.8** (raíces complejas). Si $c_1, c_2$ son reales y las raíces de $x^2 - c_1x - c_2$ son $\rho e^{\pm i\theta}$ con $\rho > 0$ y $0 < \theta < \pi$, las soluciones reales de la recurrencia son exactamente

$$
a_n = \rho^n\big(\alpha \cos n\theta + \beta \sin n\theta\big), \qquad \alpha, \beta \in \mathbb{R}.
$$

**Demostración · [Teorema 4.8](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html#c4-complejas).** $z_n = (\rho e^{i\theta})^n$ es una solución compleja. Como los coeficientes $c_1, c_2$ son reales, la parte real y la parte imaginaria de una solución compleja también son soluciones (se separa la igualdad $z_n = c_1 z_{n-1} + c_2 z_{n-2}$ en sus partes real e imaginaria). Así que $\rho^n \cos n\theta$ y $\rho^n \sin n\theta$ son soluciones, y por el lema también sus combinaciones. Para ajustar las condiciones iniciales hay que resolver $\alpha = a_0$ y $\rho(\alpha\cos\theta + \beta\sin\theta) = a_1$, posible porque $\sin\theta \ne 0$; y la unicidad es la de siempre. $\blacksquare$

∎

El caso más vistoso es $a_n = a_{n-1} - a_{n-2}$: el polinomio $x^2 - x + 1$ tiene raíces $e^{\pm i\pi/3}$, con $\rho = 1$ y $\theta = 60°$. Con $a_0 = 0$ y $a_1 = 1$, la sucesión es $0, 1, 1, 0, -1, -1, 0, 1, 1, \dots$, periódica de período 6, y su fórmula es $a_n = \frac{2}{\sqrt3}\sin\frac{n\pi}{3}$. El módulo $\rho$ dice si la oscilación crece ($\rho > 1$), se apaga ($\rho < 1$) o se repite ($\rho = 1$).

*Diagrama: **Tres tipos de raíces, tres comportamientos.** Tres gráficas de los primeros términos. A la izquierda, raíces distintas: $2 \cdot 3^n - (-2)^n$ crece como $3^n$, la raíz de mayor módulo, con un leve vaivén que pone la raíz $-2$. En el centro, raíz doble: $(n+1)2^n$ comparada con $2^n$; el factor $n$ separa las curvas. A la derecha, raíces complejas de módulo 1: la sucesión de período 6, que sube y baja sin crecer ni apagarse.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html#04-diagrama-3))

Todo esto se extiende a cualquier orden $k$: si el polinomio característico tiene las raíces $r_1, \dots, r_s$ con multiplicidades $m_1, \dots, m_s$, las soluciones son las sumas de términos $n^j r_i^n$ con $0 \le j < m_i$, multiplicados por constantes. La demostración usa álgebra lineal (el sistema para las constantes tiene un determinante de tipo Vandermonde distinto de cero) o las funciones generadoras del capítulo siguiente, que dan una segunda manera de llegar a las mismas fórmulas.

## Recurrencias no homogéneas: la solución particular

La recurrencia de Hanói, $H_n = 2H_{n-1} + 1$, tiene un término, el $+1$, que no depende de la sucesión. Se dice **no homogénea** (*non-homogeneous*), y su **parte homogénea** es la que resulta de borrar ese término: $H_n = 2H_{n-1}$.

**Teorema 4.9** (solución general de una recurrencia no homogénea). Sea $a_n = c_1 a_{n-1} + \dots + c_k a_{n-k} + F(n)$ y sea $(p_n)$ una solución cualquiera, llamada **solución particular** (*particular solution*). Entonces toda solución es de la forma $a_n = p_n + h_n$, donde $(h_n)$ es una solución de la parte homogénea.

**Demostración · [Teorema 4.9](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html#c4-no-homogenea).** Si $(a_n)$ es una solución, la diferencia $h_n = a_n - p_n$ cumple $h_n = \sum_i c_i a_{n-i} + F(n) - \sum_i c_i p_{n-i} - F(n) = \sum_i c_i h_{n-i}$: es solución de la homogénea. Recíprocamente, si $(h_n)$ es solución de la homogénea, $p_n + h_n$ cumple la recurrencia completa, por la misma cuenta al revés. $\blacksquare$

∎

El método, entonces, es: resolver la parte homogénea, encontrar **una** solución particular y ajustar las constantes con las condiciones iniciales al final. Para la particular se prueba una forma parecida a $F(n)$, con coeficientes por determinar:

| Si $F(n)$ es… | se prueba como solución particular… |
|---|---|
| una constante $d$ | una constante $A$ |
| un polinomio de grado $t$ | un polinomio de grado $t$ |
| $d \cdot s^n$ | $A s^n$ |
| (polinomio de grado $t$) $\cdot\, s^n$ | (polinomio de grado $t$) $\cdot\, s^n$ |

con una regla de corrección: si $s$ (o $1$, para los polinomios) es raíz del polinomio característico con multiplicidad $m$, la forma propuesta se multiplica por $n^m$. Es la **resonancia** (*resonance*): si $F(n)$ ya es solución de la homogénea, no puede ser la particular.

**Ejemplo 4.10** (Hanói otra vez). $H_n = 2H_{n-1} + 1$, $H_0 = 0$. Homogénea: $h_n = \alpha 2^n$. Particular: probamos una constante $A$: $A = 2A + 1$, así que $A = -1$. General: $H_n = \alpha 2^n - 1$, y $H_0 = 0$ da $\alpha = 1$: $H_n = 2^n - 1$, la fórmula del capítulo 1, ahora deducida en lugar de adivinada.

**Ejemplo 4.11** (la suma de Gauss como recurrencia). $S_n = S_{n-1} + n$, $S_0 = 0$. La homogénea $S_n = S_{n-1}$ tiene raíz $1$, y $F(n) = n$ es un polinomio de grado 1: como $1$ es raíz simple, se prueba $p_n = n(An + B)$. Sustituyendo, $An^2 + Bn = A(n-1)^2 + B(n-1) + n$, es decir, $0 = -2An + A - B + n$ para todo $n$: $A = B = 1/2$. Con $S_0 = 0$ la parte homogénea es cero, y $S_n = n(n+1)/2$.

**Ejemplo 4.12** (resonancia). $a_n = 2a_{n-1} + 2^n$, $a_0 = 1$. Probar $A 2^n$ falla ($A 2^n = A 2^n + 2^n$ es imposible), porque $2$ es raíz de $x - 2$. Se prueba $A n 2^n$: $An2^n = 2A(n-1)2^{n-1} + 2^n$ da $A = 1$. La general es $a_n = \alpha 2^n + n 2^n$, y con $a_0 = 1$, $a_n = (n+1)2^n$.

### Práctica (en la terminal): Resolver recurrencias con SymPy

SymPy tiene una función, `rsolve`, que aplica los métodos de este capítulo. Vas a resolver con ella los ejemplos y a comparar con las fórmulas. Entra a la carpeta `discretas` y activa el entorno, como en el capítulo 1.

1. Guarda este programa como `recurrencias.py`:

```
"""Recurrencias lineales resueltas con SymPy (rsolve) y comprobadas término a término.

Uso: python recurrencias.py
"""
from sympy import Function, rsolve, simplify, symbols, sqrt, nsimplify

n = symbols("n", integer=True, nonnegative=True)
a = Function("a")

casos = {
    "Fibonacci": (a(n) - a(n - 1) - a(n - 2), {a(0): 0, a(1): 1}),
    "Raíces 3 y -2": (a(n) - a(n - 1) - 6 * a(n - 2), {a(0): 1, a(1): 8}),
    "Raíz doble 2": (a(n) - 4 * a(n - 1) + 4 * a(n - 2), {a(0): 1, a(1): 4}),
    "Período 6": (a(n) - a(n - 1) + a(n - 2), {a(0): 0, a(1): 1}),
    "Hanói": (a(n) - 2 * a(n - 1) - 1, {a(0): 0}),
    "Gauss": (a(n) - a(n - 1) - n, {a(0): 0}),
    "Resonancia": (a(n) - 2 * a(n - 1) - 2**n, {a(0): 1}),
}
for nombre, (ecuacion, iniciales) in casos.items():
    formula = simplify(rsolve(ecuacion, a(n), iniciales))
    valores = [nsimplify(simplify(formula.subs(n, k))) for k in range(10)]
    print(f"{nombre:14} a(n) = {formula}")
    print(f"{'':14} primeros: {valores}")
```

2. Córrelo:

```
# Windows
python recurrencias.py

# macOS y Linux
python3 recurrencias.py
```

**Qué observar:** para Fibonacci, SymPy devuelve la fórmula de Binet con $\sqrt5$, y aun así los diez primeros valores son enteros: 0, 1, 1, 2, 3, 5, 8, 13, 21, 34. Las otras fórmulas son las del capítulo, a veces escritas de otra manera: $2 \cdot 3^n - (-2)^n$, $(n+1)2^n$, $2^n - 1$ y $n(n+1)/2$. Para el período 6, SymPy escribe la solución con potencias de números complejos (o con senos y cosenos, según la versión), pero los valores son $0, 1, 1, 0, -1, -1, 0, \dots$: la parte imaginaria se cancela, como dice el teorema de las raíces complejas.

## Divide y vencerás y el teorema maestro, demostrado

La estrategia de **divide y vencerás** (*divide and conquer*) resuelve un problema de tamaño $n$ partiéndolo en $a$ subproblemas de tamaño $n/b$, resolviéndolos con la misma estrategia y combinando las respuestas con un trabajo $f(n)$. Su costo cumple

$$
T(n) = a\,T(n/b) + f(n).\tag{4.2}
$$

Buscar una placa en una lista ordenada de un millón, mirando la del medio y descartando la mitad que no sirve, es $T(n) = T(n/2) + 1$. Ordenar una lista partiéndola en dos mitades, ordenándolas y mezclándolas es $T(n) = 2T(n/2) + n$. Estas recurrencias no son lineales con coeficientes constantes en $n$, pero tienen su propio teorema. Para enunciarlo hace falta comparar el crecimiento de funciones.

**Definición 4.13** (notación asintótica). Para funciones positivas $f$ y $g$, se escribe $f(n) = O(g(n))$ (**O grande**, *big O*) si existen $C > 0$ y $n_0$ con $f(n) \le C\,g(n)$ para todo $n \ge n_0$; $f(n) = \Omega(g(n))$ si $g(n) = O(f(n))$; y $f(n) = \Theta(g(n))$ si valen las dos: $f$ y $g$ crecen al mismo ritmo, salvo constantes.

**Lema 4.14** (intercambio de bases). Para $a, b > 0$, $b \ne 1$ y $n > 0$: $a^{\log_b n} = n^{\log_b a}$.

**Demostración · [Lema 4.14](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html#c4-potencias).** Los dos lados son positivos y sus logaritmos en base $b$ son iguales: $\log_b n \cdot \log_b a$ en ambos casos. $\blacksquare$

∎

**Teorema 4.15** (teorema maestro). Sean $a \ge 1$, $b \ge 2$ enteros, $c > 0$ y $d \ge 0$ reales, y sea $T$ definida en las potencias de $b$ por $T(1) = t_0 > 0$ y $T(n) = a\,T(n/b) + c\,n^d$ para $n \ge b$. Entonces

$$
T(n) = \begin{cases} \Theta(n^d) & \text{si } a < b^d, \\ \Theta(n^d \log n) & \text{si } a = b^d, \\ \Theta(n^{\log_b a}) & \text{si } a > b^d. \end{cases}
$$

La idea de la demostración es desplegar la recurrencia en un árbol: en el nivel $j$ hay $a^j$ subproblemas de tamaño $n/b^j$, y el trabajo total del nivel es una progresión geométrica de razón $a/b^d$. Qué término de la progresión domina decide el caso.

**Demostración · [Teorema 4.15](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html#c4-maestro).** Sea $n = b^k$. Aplicando la recurrencia $k$ veces (formalmente, por inducción sobre $j$),

$$
T(n) = a^j\,T\!\Big(\frac{n}{b^j}\Big) + c\sum_{i=0}^{j-1} a^i \Big(\frac{n}{b^i}\Big)^{d},
$$

y con $j = k$, usando $n/b^k = 1$ y el lema ($a^k = a^{\log_b n} = n^{\log_b a}$),

$$
T(n) = t_0\, n^{\log_b a} + c\, n^d \sum_{i=0}^{k-1} r^i, \qquad r = \frac{a}{b^d}.\tag{4.3}
$$

El primer término es el trabajo de las $n^{\log_b a}$ hojas del árbol; el segundo, el de los niveles internos. Distinguimos según $r$.

**Caso $a < b^d$, es decir, $r < 1$.** La suma geométrica cumple $1 \le \sum_{i<k} r^i < \frac{1}{1-r}$, así que el segundo término está entre $c\,n^d$ y $\frac{c}{1-r}n^d$. Como $r < 1$ equivale a $\log_b a < d$, el primer término es a lo sumo $t_0 n^d$. En total, $c\,n^d \le T(n) \le \big(t_0 + \frac{c}{1-r}\big) n^d$: $T(n) = \Theta(n^d)$.

**Caso $a = b^d$, es decir, $r = 1$.** La suma vale $k = \log_b n$ y $\log_b a = d$, así que $T(n) = t_0 n^d + c\,n^d \log_b n = \Theta(n^d \log n)$.

**Caso $a > b^d$, es decir, $r > 1$.** La suma vale $\frac{r^k - 1}{r - 1} < \frac{r^k}{r-1}$, y $r^k = a^k / b^{dk} = n^{\log_b a}/n^d$. El segundo término es entonces menor que $\frac{c}{r-1}n^{\log_b a}$, y el primero es $t_0 n^{\log_b a}$. En total, $t_0 n^{\log_b a} \le T(n) \le \big(t_0 + \frac{c}{r-1}\big) n^{\log_b a}$: $T(n) = \Theta(n^{\log_b a})$. $\blacksquare$

∎

*Diagrama: **El árbol de recursión de $T(n) = aT(n/b) + cn^d$.** Arriba, el árbol con $a = 2$ y $b = 2$: en el nivel $j$ hay $2^j$ subproblemas de tamaño $n/2^j$, y a la derecha, el trabajo de cada nivel, $c\,n^d r^j$ con $r = a/b^d$. Abajo, las tres formas de la columna de trabajos: si $r < 1$, los niveles se achican y domina la raíz, $\Theta(n^d)$; si $r = 1$, todos los niveles pesan lo mismo y hay $\log_b n$ niveles, $\Theta(n^d \log n)$; si $r > 1$, los niveles crecen y dominan las hojas, que son $n^{\log_b a}$, $\Theta(n^{\log_b a})$.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html#04-diagrama-4))

Con el teorema se leen los costos de los ejemplos sin hacer cuentas:

- **Búsqueda binaria**, $T(n) = T(n/2) + 1$: $a = 1$, $b = 2$, $d = 0$, y $a = b^d$. $T(n) = \Theta(\log n)$: un millón de placas se busca en unas 20 comparaciones.
- **Ordenamiento por mezcla** (*merge sort*), $T(n) = 2T(n/2) + n$: $a = 2 = b^d$. $T(n) = \Theta(n \log n)$.
- **Multiplicación de Karatsuba**, $T(n) = 3T(n/2) + n$: $a = 3 > 2$. $T(n) = \Theta(n^{\log_2 3}) \approx \Theta(n^{1{,}585})$, menos que los $n^2$ pasos de la multiplicación de la escuela.
- **Multiplicación de matrices de Strassen**, $T(n) = 7T(n/2) + n^2$: $a = 7 > 4$. $T(n) = \Theta(n^{\log_2 7}) \approx \Theta(n^{2{,}807})$.

El teorema vale también cuando $n$ no es una potencia de $b$ y los subproblemas tienen tamaños $\lfloor n/b \rfloor$ o $\lceil n/b \rceil$, y cuando $f(n)$ es solo $\Theta(n^d)$ en lugar de exactamente $c\,n^d$: se acota $T$ entre dos recurrencias del tipo demostrado y se usa que $T$ es creciente. La versión general, con $f(n)$ cualquiera, tiene un tercer caso con una condición extra de regularidad, y la generalización de Akra y Bazzi (1998) permite subproblemas de tamaños distintos. El nombre de «teorema maestro» se popularizó con el libro de Cormen, Leiserson, Rivest y Stein; la forma general se debe a Bentley, Haken y Saxe (1980). Hay recurrencias que quedan fuera, como $T(n) = 2T(n/2) + n\log n$, cuyo $f(n)$ no es una potencia de $n$: el árbol de recursión sigue funcionando y da $\Theta(n \log^2 n)$.

> **Laboratorio interactivo: El árbol de recursión de T(n) = aT(n/b) + f(n): mueve a, b y f y mira qué nivel domina**
>
> Mueve $a$ (cuántos subproblemas), $b$ (en cuánto se divide el tamaño) y el exponente $d$ de $f(n) = n^d$. Cada fila es un nivel del árbol: a la izquierda, cuántos subproblemas tiene; a la derecha, una barra con su trabajo total. Mira cuándo pesa más la raíz, cuándo pesan todos igual y cuándo pesan más las hojas, y compara con el caso del teorema.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html#04-lab-2

### Práctica (en la terminal): El teorema maestro en números

Vas a calcular exactamente $T(n)$ para los cuatro algoritmos de la lista, con $n$ potencia de 2, y a dividirlo por lo que predice el teorema: si el cociente se estabiliza, el teorema acierta. En la carpeta `discretas`, con el entorno activo:

1. Guarda este programa como `maestro.py`:

```
"""T(n) = a T(n/b) + n^d calculado exactamente y comparado con el teorema maestro.

Uso: python maestro.py
"""
from functools import lru_cache
from math import log

casos = {"búsqueda binaria": (1, 2, 0), "merge sort": (2, 2, 1),
         "Karatsuba": (3, 2, 1), "Strassen": (7, 2, 2)}

for nombre, (a, b, d) in casos.items():
    @lru_cache(maxsize=None)
    def T(n):
        return 1 if n == 1 else a * T(n // b) + n**d

    e = log(a, b)
    if a < b**d:
        prediccion, texto = (lambda n: n**d), f"n^{d}"
    elif a == b**d:
        prediccion, texto = (lambda n: n**d * log(n, b)), f"n^{d} log n"
    else:
        prediccion, texto = (lambda n: n**e), f"n^{e:.3f}"
    cocientes = [T(b**k) / prediccion(b**k) for k in (5, 10, 15, 20)]
    print(f"{nombre:17} a={a} b={b} d={d}  Θ({texto:10})  T/predicción:",
          "  ".join(f"{q:.3f}" for q in cocientes))
```

2. Córrelo:

```
# Windows
python maestro.py

# macOS y Linux
python3 maestro.py
```

**Qué observar:** para cada algoritmo, los cuatro cocientes (con $n = 2^5, 2^{10}, 2^{15}, 2^{20}$) se acercan a una constante: algo más de 1 para la búsqueda binaria y el *merge sort* (el $+1$ de las hojas pesa cada vez menos), 3 para Karatsuba y $7/3 \approx 2{,}333$ para Strassen, las constantes $t_0 + \frac{c}{r-1}$ de la demostración. Si en vez de dividir por la predicción correcta divides por $n^2$ en Karatsuba, el cociente se va a cero: $n^{1{,}585}$ crece más despacio.

## El análisis de algoritmos concretos está en Algoritmos

Este capítulo dio las herramientas para **resolver** recurrencias. Escribir la recurrencia de un algoritmo concreto (contar con cuidado qué hace en cada llamada), demostrar que es correcto y compararlo con otros es el trabajo del curso de [Algoritmos](https://aaramirez.github.io/algoritmos/temario.html), que analiza búsqueda binaria, *merge sort*, *quicksort*, los algoritmos de multiplicación y la programación dinámica con estas herramientas. El capítulo siguiente de este curso, el de funciones generadoras, da una segunda manera de resolver recurrencias lineales, sin adivinar la forma de la solución particular.

*Diagrama: **Quién hace qué con una recurrencia.** A la izquierda, este curso: modelar con recurrencias, resolverlas con la ecuación característica o con funciones generadoras y demostrar el teorema maestro. A la derecha, el curso de Algoritmos: escribir la recurrencia de cada algoritmo y compararlos. En el medio, cuatro algoritmos con sus parámetros $(a, b, d)$ y el resultado del teorema: búsqueda binaria, *merge sort*, Karatsuba y Strassen.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html#04-diagrama-5))

Las recurrencias lineales también viven fuera del análisis de algoritmos. Un **registro de desplazamiento con retroalimentación lineal** (*linear feedback shift register*, LFSR) es un circuito que genera bits con una recurrencia lineal módulo 2, como $s_n = s_{n-3} + s_{n-7} \pmod 2$. Se usa para mezclar los bits antes de transmitirlos en Wi-Fi, para generar los códigos de los satélites GPS y para calcular sumas de verificación: su período y sus propiedades se estudian con el polinomio característico, igual que aquí, pero con aritmética módulo 2.

> **Un caso real.** En 1960, Andréi Kolmogórov, uno de los matemáticos más importantes del siglo, conjeturó en un seminario en Moscú que multiplicar dos números de $n$ cifras requería del orden de $n^2$ operaciones. Una semana después, Anatoli Karatsuba, un estudiante de 23 años, le mostró un método que hacía tres multiplicaciones de mitades en lugar de cuatro, con costo $\Theta(n^{\log_2 3})$, y la conjetura cayó. El método se publicó en 1962. Hoy está en el código de casi todos los programas que multiplican números grandes: el intérprete de Python lo usa para multiplicar enteros cuando pasan de cierto tamaño, y bibliotecas como GMP lo combinan con métodos aún más rápidos para números de millones de cifras.

> **En la práctica.** **Cuándo basta el teorema y cuándo no.** El teorema maestro da el ritmo de crecimiento, pero no la constante: un algoritmo $\Theta(n^{1{,}585})$ con una constante grande pierde contra uno $\Theta(n^2)$ con una constante pequeña mientras $n$ sea chico. Por eso Python multiplica con el método de la escuela los enteros pequeños y cambia a Karatsuba solo por encima de unas decenas de «dígitos» internos, y las bibliotecas de álgebra lineal usan Strassen solo para matrices grandes, si es que lo usan. Medir con datos reales, como en la práctica, es tan importante como el teorema.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Resuelve $a_n = 5a_{n-1} - 6a_{n-2}$ con $a_0 = 2$ y $a_1 = 5$.

**Pista.** $x^2 - 5x + 6 = (x-2)(x-3)$.

**Solución.** $a_n = \alpha 2^n + \beta 3^n$; $\alpha + \beta = 2$ y $2\alpha + 3\beta = 5$ dan $\alpha = \beta = 1$: $a_n = 2^n + 3^n$.

**Ejercicio 4.2** ★☆☆. ¿Cuántas cadenas de 10 bits no tienen dos unos seguidos?

**Pista.** $c_n = F_{n+2}$.

**Solución.** $c_{10} = F_{12} = 144$.

**Ejercicio 4.3** ★★☆. Resuelve $a_n = 6a_{n-1} - 9a_{n-2}$ con $a_0 = 1$ y $a_1 = 6$.

**Pista.** Raíz doble.

**Solución.** $(x - 3)^2$: $a_n = (\alpha + \beta n)3^n$, con $\alpha = 1$ y $3(1 + \beta) = 6$, $\beta = 1$: $a_n = (n+1)3^n$.

**Ejercicio 4.4** ★★☆. Un préstamo de 10.000 se paga con interés mensual del 1 % y cuota fija $c$: $s_n = 1{,}01\,s_{n-1} - c$, $s_0 = 10.000$. Encuentra $s_n$ y la cuota que lo deja en cero en 24 meses.

**Pista.** Particular constante: $A = 1{,}01A - c$.

**Solución.** $A = 100c$, así que $s_n = (10.000 - 100c)\,1{,}01^n + 100c$. Con $s_{24} = 0$: $c = \dfrac{100 \cdot 1{,}01^{24}}{1{,}01^{24} - 1} \approx 470{,}73$.

**Ejercicio 4.5** ★★☆. Aplica el teorema maestro a $T(n) = 4T(n/2) + n$, $T(n) = 4T(n/2) + n^2$ y $T(n) = 4T(n/2) + n^3$.

**Pista.** Compara $a = 4$ con $b^d = 2^d$.

**Solución.** $\Theta(n^2)$ (las hojas dominan), $\Theta(n^2 \log n)$ (empate) y $\Theta(n^3)$ (la raíz domina).

**Ejercicio 4.6** ★★★. Demuestra que $F_{m+n} = F_{m}F_{n+1} + F_{m-1}F_n$ para $m \ge 1$, $n \ge 0$, y deduce que $F_{2n} = F_n(F_{n+1} + F_{n-1})$.

**Pista.** Inducción sobre $n$, o cuenta las maneras de subir una escalera de $m + n - 1$ escalones según si pisas el escalón $m - 1$ o no.

**Solución.** Por inducción sobre $n$: con $n = 0$ queda $F_m = F_m$, y con $n = 1$, $F_{m+1} = F_m + F_{m-1}$. Si vale para $n - 1$ y $n$, sumando las dos igualdades y usando la recurrencia en cada factor se obtiene la de $n + 1$. Con $m = n$ queda $F_{2n} = F_nF_{n+1} + F_{n-1}F_n$. Esta fórmula y su compañera para $F_{2n+1}$ calculan $F_n$ en $O(\log n)$ pasos.

## La idea clave

Una recurrencia describe una sucesión por su relación con los términos anteriores, y aparece cada vez que un conteo se arma mirando el primer paso: escaleras, conejos, cadenas, Hanói. Si es lineal, homogénea y de coeficientes constantes, se resuelve buscando soluciones $r^n$: $r$ debe ser raíz del polinomio característico, las raíces dobles agregan un factor $n$ y las complejas dan oscilaciones con senos y cosenos; las condiciones iniciales fijan las constantes. Si no es homogénea, se suma una solución particular. Las recurrencias de divide y vencerás, $T(n) = aT(n/b) + cn^d$, se resuelven con el teorema maestro, que compara $a$ con $b^d$ en el árbol de recursión: domina la raíz, empatan todos los niveles o dominan las hojas. Una recurrencia lineal se resuelve con las raíces de un polinomio.

## Pruébate

### Pruébate

- **¿Por qué la escalera de 10 escalones se sube de 89 maneras?**
  Respuesta: Porque, mirando el primer paso, $E_n = E_{n-1} + E_{n-2}$ con $E_0 = E_1 = 1$, que es Fibonacci corrida: $E_{10} = F_{11} = 89$.
- **¿Cuál es el polinomio característico de $a_n = 3a_{n-1} + 4a_{n-2}$ y cuál es su solución general?**
  Respuesta: $x^2 - 3x - 4 = (x-4)(x+1)$; la solución general es $\alpha 4^n + \beta(-1)^n$.
- **¿Qué cambia cuando la raíz es doble?**
  Respuesta: Hace falta una segunda solución independiente, y es $n r^n$; la general es $(\alpha + \beta n) r^n$.
- **¿Qué indica el módulo de las raíces complejas?**
  Respuesta: Si la oscilación crece ($\rho > 1$), se apaga ($\rho < 1$) o se repite sin cambiar de tamaño ($\rho = 1$).
- **¿Por qué para $a_n = 2a_{n-1} + 2^n$ no sirve probar $A 2^n$?**
  Respuesta: Porque $2^n$ ya es solución de la parte homogénea, así que no puede producir el término $2^n$; hay que probar $A n 2^n$.
- **¿Qué dice el teorema maestro de $T(n) = 2T(n/2) + n$?**
  Respuesta: $a = 2 = b^d$: todos los niveles del árbol pesan lo mismo, $n$, y hay $\log_2 n$ niveles, así que $T(n) = \Theta(n \log n)$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué relación hay entre la razón áurea y el pentágono regular, y por qué $F_{n+1}/F_n$ tiende a ella?
   Pista: busca «razón áurea pentágono cociente Fibonacci».
2. ¿Qué es el teorema de Akra-Bazzi y qué recurrencias resuelve que el teorema maestro no?
   Pista: busca «Akra Bazzi method 1998».
3. ¿Qué algoritmo usa GMP para multiplicar números de millones de cifras y qué tiene que ver con la transformada de Fourier?
   Pista: busca «Schönhage-Strassen multiplication FFT GMP».
4. ¿Qué es un LFSR de período máximo y qué tiene que ver con los polinomios primitivos módulo 2?
   Pista: busca «LFSR maximal length primitive polynomial».
5. ¿Qué es la recurrencia logística $x_{n+1} = r x_n (1 - x_n)$ y por qué no se puede resolver con los métodos de este capítulo?
   Pista: busca «mapa logístico caos no lineal».

## Para saber más

### Para saber más

- [Discrete Mathematics: An Open Introduction](https://discrete.openmathbooks.org/dmoi3/sec_recurrence.html) · la sección del libro abierto de Oscar Levin sobre recurrencias y la ecuación característica, en inglés
- [Mathematics for Computer Science](https://courses.csail.mit.edu/6.042/spring18/mcs.pdf) · el libro del MIT, con un capítulo sobre recurrencias lineales y de divide y vencerás, en inglés
- [rsolve en SymPy](https://docs.sympy.org/latest/modules/solvers/solvers.html) · la documentación de los resolutores de SymPy, con rsolve para recurrencias, en inglés
- [Sucesión A000045 en la OEIS](https://oeis.org/A000045) · la sucesión de Fibonacci y cientos de sus propiedades, en inglés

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

---

# Órdenes parciales y retículos

*Para pavimentar una avenida primero hay que excavar, pero el estudio de suelos y el aviso a los vecinos se pueden hacer en cualquier orden. Un orden parcial guarda exactamente eso: qué va antes de qué, y qué da igual. Este capítulo lo dibuja con diagramas de Hasse, encuentra todos los órdenes de trabajo válidos y cuenta cuántas cuadrillas hacen falta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html.

El material de Computación está en proceso de curado: puede tener errores.

## Órdenes parciales y totales: la divisibilidad y la inclusión

La Secretaría de Obras de Ciudad Ejemplo va a renovar la avenida Centro–Mirador, la de 2 km. En la misma zanja irán una tubería de agua nueva y un ducto para la fibra de Fibra Ejemplo, el operador de la ciudad. La lista de trabajos tiene diez obras, y algunas dependen de otras:

| Código | Obra | Debe esperar a |
|---|---|---|
| Es | Estudio de suelos | — |
| Av | Aviso a los vecinos | — |
| Ma | Compra de materiales | — |
| Ci | Cierre del tránsito | Av |
| Ex | Excavación de la zanja | Es, Ci |
| Ag | Tubería de agua | Ex, Ma |
| Fi | Ducto de fibra | Ex |
| Re | Relleno y compactación | Ag, Fi |
| Pa | Pavimento | Re |
| Se | Señalización y reapertura | Pa |

La relación «la obra $x$ tiene que estar terminada antes de empezar $y$» no compara todo con todo: el estudio de suelos y el aviso a los vecinos no tienen orden entre sí. Esa es la diferencia entre un orden **parcial** y uno **total**, y el capítulo entero trabaja sobre esa diferencia.

> **Imagínalo así.** Piensa en cómo te vistes por la mañana. Los calcetines van antes que los zapatos y la camisa antes que la corbata, pero entre los calcetines y la camisa no hay regla: cualquiera puede ir primero. Hay muchas formas correctas de vestirse, y todas respetan las mismas pocas reglas. Un orden parcial es la lista de esas reglas; cada forma correcta de vestirse es un orden total que las respeta.

**Definición 7.1** (orden parcial). Un **orden parcial** (*partial order*) sobre un conjunto $P$ es una relación $\preceq$ reflexiva, antisimétrica y transitiva. El par $(P,\preceq)$ es un **conjunto parcialmente ordenado** (*partially ordered set*, abreviado *poset*). Dos elementos son **comparables** si $a\preceq b$ o $b\preceq a$; si no, son **incomparables**. Un orden en el que todo par es comparable se llama **orden total** (*total order*) o lineal.

Escribimos $a\prec b$ cuando $a\preceq b$ y $a\neq b$. La relación $\prec$ es el **orden estricto** asociado: irreflexiva y transitiva. Pasar de uno al otro es agregar o quitar la diagonal, y se usa el que convenga. Para las obras es más natural el estricto: $\mathrm{Av}\prec\mathrm{Ci}$, «el aviso va antes que el cierre».

**Ejemplo 7.2** (tres órdenes clásicos)

- **Divisibilidad.** Sobre los enteros positivos, $a\mid b$ («$a$ divide a $b$») es reflexiva ($a\mid a$), antisimétrica (si $a\mid b$ y $b\mid a$, entonces $a=b$, porque los dos son positivos) y transitiva (si $b=ka$ y $c=mb$, entonces $c=(km)a$). Es parcial: $2$ y $3$ son incomparables.
- **Inclusión.** Sobre los subconjuntos de un conjunto $S$, $A\subseteq B$ es un orden parcial. Con $S=\{\text{agua},\text{fibra},\text{gas}\}$, los servicios que se pueden tender en una zanja, $\{\text{agua}\}$ y $\{\text{fibra}\}$ son incomparables.
- **Orden lexicográfico.** Las placas de Ciudad Ejemplo se emiten en el orden del diccionario: $\mathrm{AAA000}<\mathrm{AAA001}<\cdots<\mathrm{AAA999}<\mathrm{AAB000}<\cdots$. Se compara la primera posición donde difieren. Es un orden total sobre las 17.576.000 placas, y es el que usa `sorted()` de Python para ordenar cadenas.

Un contraejemplo útil: «$x$ está a menos km que $y$ del Centro» no es antisimétrica si dos barrios están a la misma distancia, así que no es un orden parcial sobre los barrios. Para tener orden hay que comparar algo que no empate o aceptar empates como iguales.

## Diagramas de Hasse

El dígrafo de un orden parcial tiene muchas flechas que no dicen nada nuevo: los lazos de la reflexividad y las flechas que la transitividad ya implica. Los divisores de 12 con la divisibilidad tienen 18 pares, pero basta con 7 flechas para reconstruirlos todos.

**Definición 7.3** (relación de cubrimiento). Sea $(P,\preceq)$ un orden parcial. Decimos que $b$ **cubre** a $a$ (*$b$ covers $a$*) si $a\prec b$ y no existe $c$ con $a\prec c\prec b$. El **diagrama de Hasse** (*Hasse diagram*) dibuja cada elemento como un punto, con $b$ más arriba que $a$ si $a\prec b$, y une con un segmento cada par en el que uno cubre al otro.

Como «arriba» reemplaza a la punta de la flecha, el diagrama no lleva flechas. Lleva el nombre de Helmut Hasse, que los usó en la década de 1930, aunque ya aparecían en trabajos de fines del siglo XIX.

*Diagrama: **Del dígrafo al diagrama de Hasse.** Los divisores de 12 con la divisibilidad. A la izquierda, el dígrafo completo: 18 pares, con 6 lazos y varias flechas largas (de 1 a 12, de 2 a 12…) que la transitividad ya implica. Al centro, se quitan los lazos y las flechas implicadas. A la derecha, el diagrama de Hasse: los seis divisores por pisos según cuántos factores primos tienen, y solo 7 segmentos, los de cubrimiento.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#07-diagrama-1))

Que el diagrama alcance para reconstruir el orden es un teorema, y la finitud es esencial.

**Teorema 7.4** (el diagrama de Hasse determina el orden). Sea $P$ un orden parcial finito y $\lessdot$ su relación de cubrimiento. Entonces $\preceq$ es la clausura reflexiva y transitiva de $\lessdot$: $a\prec b$ si y solo si hay una cadena $a=c_0\lessdot c_1\lessdot\cdots\lessdot c_k=b$ con $k\ge1$.

La idea: entre $a$ y $b$ se van intercalando elementos mientras se pueda; como $P$ es finito, el proceso termina y deja una cadena de cubrimientos.

**Demostración · [Teorema 7.4](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#ord-hasse).** Si hay una cadena de cubrimientos de $a$ a $b$, cada paso es $c_i\prec c_{i+1}$ y, por transitividad, $a\prec b$.

Recíprocamente, supongamos $a\prec b$ y tomemos una cadena $a=c_0\prec c_1\prec\cdots\prec c_k=b$ de largo $k$ máximo. Existe, porque los $c_i$ son distintos (si $c_i=c_j$ con $i<j$, la transitividad daría $c_i\prec c_i$) y por eso $k<|P|$: los largos posibles están acotados. Si algún paso $c_i\prec c_{i+1}$ no fuera un cubrimiento, habría $d$ con $c_i\prec d\prec c_{i+1}$, y metiendo $d$ obtendríamos una cadena de largo $k+1$, contra la maximalidad. Así que todos los pasos son cubrimientos. $\square$

∎

En un conjunto infinito puede fallar. En los racionales con el orden usual ningún número cubre a otro, porque entre dos racionales siempre hay un tercero: el diagrama de Hasse no tendría ningún segmento.

*Diagrama: **Dos órdenes, el mismo dibujo.** A la izquierda, los subconjuntos de $\{\text{agua},\text{fibra},\text{gas}\}$ ordenados por inclusión: el vacío abajo, los tres conjuntos de un servicio en el primer piso, los tres de dos servicios en el segundo y el conjunto completo arriba. A la derecha, los divisores de 30 por divisibilidad: 1 abajo, después 2, 3 y 5, después 6, 10 y 15, y 30 arriba. Los dos diagramas son un cubo, y la correspondencia agua ↔ 2, fibra ↔ 3, gas ↔ 5 los hace coincidir punto por punto.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#07-diagrama-2))

Dos órdenes parciales con el mismo diagrama de Hasse, salvo el nombre de los puntos, son **isomorfos** (*isomorphic*): hay una biyección $f$ con $a\preceq b\iff f(a)\preceq f(b)$. Los divisores de 30 y los subconjuntos de un conjunto de tres elementos lo son, porque $30=2\cdot3\cdot5$ y cada divisor de 30 es elegir qué primos lleva. Con 12 no pasa: $12=2^2\cdot3$ y el diagrama es una escalera de $3\times2$, no un cubo. El laboratorio deja ver la forma para cada $n$.

> **Laboratorio interactivo: El diagrama de Hasse de los divisores de n**
>
> Elige $n$ y mira el diagrama de Hasse de sus divisores, con un piso por cada número de factores primos (contados con repetición). Toca dos divisores para ver su máximo común divisor y su mínimo común múltiplo, que son el punto más alto por debajo de los dos y el más bajo por encima. Prueba con 12, 30, 36, 60 y 64, y busca los $n$ cuyo diagrama es un cubo.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#07-lab-1

## Elementos maximales, mínimos y cotas

En el orden de las obras, la señalización y reapertura no tiene nada después: es la última. En cambio, al principio hay tres obras sin requisitos. Hace falta distinguir entre «nadie está por encima» y «está por encima de todos».

**Definición 7.5** (maximales, máximo y cotas). Sea $(P,\preceq)$ un orden parcial y $S\subseteq P$.

- $m\in S$ es **maximal** en $S$ si no hay $x\in S$ con $m\prec x$; es **minimal** si no hay $x\in S$ con $x\prec m$.
- $m\in S$ es el **máximo** (*greatest element*) de $S$ si $x\preceq m$ para todo $x\in S$; es el **mínimo** (*least element*) si $m\preceq x$ para todo $x\in S$.
- $u\in P$ es una **cota superior** (*upper bound*) de $S$ si $x\preceq u$ para todo $x\in S$, y una **cota inferior** (*lower bound*) si $u\preceq x$ para todo $x\in S$.
- El **supremo** $\sup S$ es la menor cota superior, si existe; el **ínfimo** $\inf S$ es la mayor cota inferior.

Un máximo es maximal, pero no al revés. En las obras, Es, Av y Ma son minimales y no hay mínimo: ninguna de las tres va antes que las otras dos. En los divisores de 12 sin el 12, es decir en $\{1,2,3,4,6\}$, los maximales son 4 y 6, y no hay máximo. Si existe un máximo, es único: si $m$ y $m'$ lo son, $m\preceq m'$ y $m'\preceq m$, y por antisimetría $m=m'$.

*Diagrama: **Maximal no es lo mismo que máximo.** El diagrama de Hasse de $\{1,2,3,4,6\}$ con la divisibilidad. 4 y 6 están arriba y nadie los supera, así que son maximales; pero 4 no divide a 6 ni 6 a 4, así que no hay máximo. 1 es mínimo: divide a todos. A la derecha, el conjunto $S=\{4,6\}$ dentro de los divisores de 24: sus cotas superiores son 12 y 24, y la menor, 12, es su supremo; sus cotas inferiores son 1 y 2, y la mayor, 2, es su ínfimo.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#07-diagrama-3))

**Proposición 7.6** (todo orden finito tiene minimales). Todo orden parcial finito y no vacío tiene al menos un elemento minimal y uno maximal.

**Demostración · [Proposición 7.6](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#ord-minimal-existe).** Tomemos cualquier $a_0\in P$. Si no es minimal, hay $a_1\prec a_0$; si $a_1$ no es minimal, hay $a_2\prec a_1$, y así. Los $a_i$ son distintos entre sí, porque $a_j\prec a_i$ para $j>i$ y un orden estricto es irreflexivo y transitivo. Como $P$ es finito, la sucesión se detiene en algún $a_k$, que es minimal. Para el maximal se hace lo mismo subiendo. $\square$

∎

En un conjunto infinito puede no haber minimales: los enteros con el orden usual no tienen ninguno. La proposición es pequeña, pero es el motor del resultado más útil del capítulo.

> **Laboratorio interactivo: Cotas, supremo e ínfimo**
>
> Elige un orden parcial y toca elementos para formar un subconjunto $S$. El diagrama marca en un color las cotas superiores de $S$ y en otro las inferiores, y dice si hay supremo e ínfimo. Busca en el ejemplo sin retículo un par de elementos con dos cotas superiores mínimas y ninguna menor que las dos.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#07-lab-2

## Orden topológico: las obras de la ciudad que dependen unas de otras

La cuadrilla de la avenida trabaja en una obra a la vez. Necesita una lista: una secuencia de las diez obras en la que cada una aparece después de todas las que debe esperar.

*Diagrama: **Las obras de la avenida Centro–Mirador como orden parcial.** Las diez obras en su diagrama de Hasse, de izquierda a derecha en lugar de abajo arriba: Estudio de suelos, Aviso a los vecinos y Compra de materiales al comienzo; el aviso lleva al cierre del tránsito; estudio y cierre llevan a la excavación; la excavación se abre en tubería de agua y ducto de fibra (la tubería también espera a los materiales); las dos se juntan en el relleno, y siguen pavimento y señalización. Debajo, un orden válido como lista numerada.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#07-diagrama-4))

**Definición 7.7** (extensión lineal). Una **extensión lineal** (*linear extension*) de un orden parcial $(P,\preceq)$ es un orden total $\le$ sobre $P$ compatible con él: si $a\preceq b$, entonces $a\le b$. Si $P$ es finito, una extensión lineal es una lista de todos sus elementos en la que cada uno aparece después de todos los que tiene por debajo, y se llama también **orden topológico** (*topological order*).

**Teorema 7.8** (todo orden finito tiene una extensión lineal). Todo orden parcial finito tiene al menos una extensión lineal.

**Demostración · [Teorema 7.8](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#ord-extension).** Por inducción sobre $n=|P|$. Si $n=0$, la lista vacía sirve. Si $n\ge1$, por [Proposición 7.6](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#ord-minimal-existe) hay un elemento minimal $m$. El conjunto $P\setminus\{m\}$, con el orden restringido, es un orden parcial con $n-1$ elementos, y por hipótesis inductiva tiene una extensión lineal $x_1,\dots,x_{n-1}$. La lista $m,x_1,\dots,x_{n-1}$ es una extensión lineal de $P$: entre dos elementos de $P\setminus\{m\}$ respeta el orden por hipótesis, y si $a\preceq m$, entonces $a=m$ por ser $m$ minimal, así que nadie debería ir antes que $m$. $\square$

∎

Para conjuntos infinitos vale lo mismo (teorema de Szpilrajn, 1930), pero la demostración necesita el lema de Zorn. La demostración por inducción es, además, un algoritmo: sacar un elemento minimal, ponerlo en la lista y repetir. Arthur Kahn lo publicó en 1962 para ordenar las tareas de grandes proyectos, y es la versión que se usa todavía.

*Diagrama: **El algoritmo de Kahn.** Un diagrama de flujo: se cuenta, para cada obra, cuántas obras le faltan por esperar (su grado de entrada); las que tienen 0 van a una cola. Mientras la cola no esté vacía, se saca una obra, se agrega a la lista y se le resta 1 al contador de cada obra que la esperaba; las que llegan a 0 entran a la cola. Si al final la lista no tiene todas las obras, había un ciclo: un grupo de obras que se esperan entre sí y que ningún orden puede cumplir. A la derecha, la cola y los contadores en los tres primeros pasos con las obras de la avenida.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#07-diagrama-5))

Kahn hace un trabajo proporcional al número de obras más el número de dependencias: cada obra entra y sale de la cola una vez y cada dependencia se descuenta una vez. Y detecta los ciclos, que en la práctica son errores: si el pavimento esperara a la señalización y la señalización al pavimento, la obra no podría terminar nunca. Un dígrafo sin ciclos es un **grafo acíclico dirigido** (*directed acyclic graph*, DAG), y sus alcanzabilidades son justamente los órdenes estrictos finitos: la clausura transitiva del capítulo 6 convierte un DAG en un orden estricto, y el diagrama de Hasse lo devuelve a su mínima expresión.

¿Cuántos órdenes válidos hay? Para las obras, 33. Ma puede ir en muchos lugares (antes que la tubería), Es se intercala entre los primeros, y Ag y Fi pueden ir en cualquier orden. Contar extensiones lineales en general es difícil: Graham Brightwell y Peter Winkler demostraron en 1991 que es un problema #P-completo, la versión de conteo de los problemas NP-completos que se estudian en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html).

> **Laboratorio interactivo: Ordena las obras**
>
> Reordena la lista de obras con las flechas ↑ y ↓. Cada dependencia que la lista viola se marca en rosado en la lista y en el diagrama. Cuando no queda ninguna, la lista es un orden topológico. El botón «Kahn» arma uno paso a paso, eligiendo entre las obras disponibles, y «Ver los órdenes válidos» enumera los 33 y resalta el tuyo.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#07-lab-3

El orden topológico está en todas partes donde hay dependencias:

- **Compilación.** `make` (Stuart Feldman, Bell Labs, 1976) lee qué archivos dependen de cuáles y recompila en orden topológico. Lo mismo hacen Bazel, Gradle o el compilador de cualquier lenguaje con módulos.
- **Paquetes.** `pip`, `npm` o `apt` instalan las dependencias antes que el paquete que las necesita, y avisan cuando hay un ciclo.
- **Hojas de cálculo.** Al cambiar una celda, la planilla recalcula las que dependen de ella en orden topológico, y marca un error de referencia circular si hay un ciclo.
- **Flujos de datos.** Herramientas como Apache Airflow describen cada proceso como un DAG de tareas.
- **Herencia en Python.** El orden en que Python busca un método en una clase con varios padres, el `__mro__`, es una extensión lineal del orden de herencia calculada con la linealización C3, propuesta para el lenguaje Dylan en 1996 y adoptada por Python 2.3 en 2003.

En la biblioteca estándar de Python, desde la versión 3.9, `graphlib.TopologicalSorter` implementa el algoritmo de Kahn.

### Práctica (en la terminal): Las obras en orden con graphlib

Vas a ordenar las obras de la avenida con `graphlib`, que viene con Python, agruparlas por etapas, contar los 33 órdenes válidos y buscar la anticadena más grande. Después vas a ver el orden de herencia de Python. No hay nada que instalar. Entra a `discretas` y activa el entorno.

1. Guarda este programa como `obras.py`:

```
"""Las obras de la avenida Centro–Mirador como orden parcial: orden topológico, conteo y anticadenas.

graphlib viene con Python 3.9 o más reciente. Uso: python obras.py
"""
from functools import lru_cache
from graphlib import TopologicalSorter
from itertools import combinations

OBRAS = {                      # obra: obras que deben terminar antes
    "Es": [],                  # estudio de suelos
    "Av": [],                  # aviso a los vecinos
    "Ma": [],                  # compra de materiales
    "Ci": ["Av"],              # cierre del tránsito
    "Ex": ["Es", "Ci"],        # excavación de la zanja
    "Ag": ["Ex", "Ma"],        # tubería de agua
    "Fi": ["Ex"],              # ducto de fibra
    "Re": ["Ag", "Fi"],        # relleno y compactación
    "Pa": ["Re"],              # pavimento
    "Se": ["Pa"],              # señalización y reapertura
}

# 1. Un orden topológico (graphlib usa el algoritmo de Kahn)
print("Un orden válido:", list(TopologicalSorter(OBRAS).static_order()))

# 2. Por etapas: en cada vuelta, todas las obras que ya se pueden empezar
ts = TopologicalSorter(OBRAS)
ts.prepare()
etapa = 1
while ts.is_active():
    listas = ts.get_ready()
    print(f"Etapa {etapa}:", sorted(listas))
    ts.done(*listas)
    etapa += 1

# 3. Cuántos órdenes válidos hay (extensiones lineales), contando por subconjuntos ya hechos
@lru_cache(maxsize=None)
def extensiones(hechas=frozenset()):
    if len(hechas) == len(OBRAS):
        return 1
    return sum(extensiones(hechas | {o}) for o, antes in OBRAS.items()
               if o not in hechas and all(a in hechas for a in antes))

print("Órdenes válidos:", extensiones())

# 4. La relación «a debe ir antes que b» (clausura transitiva) y la anticadena más grande
def ancestros(o):
    vistos, pila = set(), list(OBRAS[o])
    while pila:
        a = pila.pop()
        if a not in vistos:
            vistos.add(a)
            pila.extend(OBRAS[a])
    return vistos

antes = {o: ancestros(o) for o in OBRAS}
comparables = lambda a, b: a in antes[b] or b in antes[a]
for k in range(len(OBRAS), 0, -1):
    grandes = [c for c in combinations(OBRAS, k) if not any(comparables(a, b) for a, b in combinations(c, 2))]
    if grandes:
        print(f"Ancho: {k}; anticadenas de ese tamaño:", grandes)
        break
```

2. Guarda este otro como `mro.py`:

```
"""El orden de resolución de métodos de Python es una extensión lineal (linealización C3).

Uso: python mro.py
"""

class Obra: ...
class Subterranea(Obra): ...
class Vial(Obra): ...
class Tuberia(Subterranea): ...
class Ducto(Subterranea): ...
class Zanja(Tuberia, Ducto, Vial): ...

print([c.__name__ for c in Zanja.__mro__])
print("Zanja hereda de Vial:", issubclass(Zanja, Vial), "| Vial hereda de Tuberia:", issubclass(Vial, Tuberia))

try:
    class Mal(Obra, Vial): ...     # pide Obra antes que su propia subclase: contradice el orden
except TypeError as e:
    print("Error:", e)
```

3. Córrelos:

```
# Windows
python obras.py
python mro.py

# macOS y Linux
python3 obras.py
python3 mro.py
```

4. En `obras.py`, agrega `"Se"` a la lista de requisitos de `"Es"` y vuelve a correrlo.

**Qué observar:** el primer orden empieza por las tres obras sin requisitos y termina en `Se`. Las etapas son siete: `Av, Es, Ma`, después `Ci`, `Ex`, `Ag, Fi`, `Re`, `Pa` y `Se`. El conteo da 33 órdenes y el ancho, 3, con dos anticadenas de ese tamaño: `(Es, Av, Ma)` y `(Es, Ma, Ci)`. En `mro.py`, el orden de búsqueda es `Zanja, Tuberia, Ducto, Subterranea, Vial, Obra, object`: cada clase aparece antes que sus padres. La clase `Mal` falla con `Cannot create a consistent method resolution order`, porque pide `Obra` antes que su subclase `Vial`. Con el ciclo del paso 4, `graphlib` lanza `CycleError` y muestra el ciclo.

## Cadenas, anticadenas y el teorema de Dilworth

La Secretaría tiene varias cuadrillas. Cada cuadrilla hace sus obras una tras otra, en un orden que respete las dependencias. ¿Cuántas cuadrillas hacen falta para repartir las diez obras de modo que cada cuadrilla tenga una lista de obras encadenadas, donde cada una espera a la anterior?

**Definición 7.9** (cadenas y anticadenas). Una **cadena** (*chain*) de un orden parcial es un subconjunto en el que todo par es comparable. Una **anticadena** (*antichain*) es un subconjunto en el que ningún par de elementos distintos es comparable. La **altura** (*height*) es el tamaño de la cadena más larga y el **ancho** (*width*), el de la anticadena más grande.

En las obras, $\{\mathrm{Av},\mathrm{Ci},\mathrm{Ex},\mathrm{Ag},\mathrm{Re},\mathrm{Pa},\mathrm{Se}\}$ es una cadena de 7 elementos, y $\{\mathrm{Es},\mathrm{Av},\mathrm{Ma}\}$ es una anticadena de 3. Una cadena y una anticadena comparten a lo más un elemento: dos elementos comunes serían comparables e incomparables a la vez. De ahí sale la mitad fácil de los dos teoremas que siguen.

**Teorema 7.10** (Mirsky). En un orden parcial finito, el menor número de anticadenas en que se puede partir $P$ es igual a la altura.

**Demostración · [Teorema 7.10](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#ord-mirsky).** Sea $h$ la altura. Como una cadena de $h$ elementos toca cada anticadena a lo más una vez, hacen falta al menos $h$ anticadenas.

Para ver que alcanzan $h$, a cada $x$ le asignamos $\ell(x)$, el tamaño de la cadena más larga que termina en $x$; es un número entre 1 y $h$. Si $x\prec y$, toda cadena que termina en $x$ se alarga con $y$, así que $\ell(y)>\ell(x)$. Por eso los elementos con el mismo $\ell$ son incomparables entre sí, y los conjuntos $A_j=\{x:\ell(x)=j\}$, para $j=1,\dots,h$, son $h$ anticadenas que parten $P$. $\square$

∎

Los $A_j$ de la demostración son las etapas de la práctica: con cuadrillas de sobra y una obra por día, la obra se termina en 7 días, y el día $j$ se hacen las obras de $A_j$. El teorema dual, cambiando el papel de cadenas y anticadenas, es más difícil y es el que responde la pregunta de las cuadrillas.

**Teorema 7.11** (Dilworth, 1950). En un orden parcial finito, el menor número de cadenas en que se puede partir $P$ es igual al ancho.

Una anticadena de tamaño $w$ obliga a usar al menos $w$ cadenas, porque cada cadena toma a lo más uno de sus elementos. Lo difícil es que siempre alcanzan $w$. La demostración que sigue es de Fred Galvin (1994), por inducción, y elige con cuidado qué cadena se lleva el último elemento.

**Demostración · [Teorema 7.11](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#ord-dilworth).** Ya vimos que hacen falta al menos $w$ cadenas. Probemos por inducción sobre $|P|$ que alcanzan $w$; el caso $P=\varnothing$ es trivial.

Sea $a$ un elemento maximal de $P$ (existe por [Proposición 7.6](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#ord-minimal-existe)) y $P'=P\setminus\{a\}$, de ancho $k$. Por hipótesis inductiva, $P'$ se parte en $k$ cadenas $C_1,\dots,C_k$. Toda anticadena de tamaño $k$ de $P'$ toca cada $C_i$ exactamente una vez (toca cada una a lo más una vez, y son $k$ elementos para $k$ cadenas). Para cada $i$, sea $x_i$ el mayor elemento de $C_i$ que pertenece a alguna anticadena de tamaño $k$ de $P'$.

*$A=\{x_1,\dots,x_k\}$ es una anticadena.* Supongamos $x_i\prec x_j$. Sea $A_j$ una anticadena de tamaño $k$ que contiene a $x_j$, y sea $y$ el elemento donde $A_j$ toca a $C_i$. Como $y$ está en $C_i$ y en una anticadena de tamaño $k$, por la elección de $x_i$ es $y\preceq x_i$. Entonces $y\preceq x_i\prec x_j$, y $y$ y $x_j$, que están en $A_j$, serían comparables. Contradicción.

*Caso 1: $A\cup\{a\}$ es una anticadena.* Entonces $P$ tiene ancho $k+1$ y las cadenas $C_1,\dots,C_k,\{a\}$ lo parten en $k+1$.

*Caso 2: $a$ es comparable con algún $x_i$.* Como $a$ es maximal, $x_i\prec a$. Sea $K=\{a\}\cup\{z\in C_i: z\preceq x_i\}$, una cadena. En $P\setminus K$ no hay anticadenas de tamaño $k$: una así sería una anticadena de tamaño $k$ de $P'$, tocaría a $C_i$ en un elemento $\preceq x_i$, que está en $K$. Así $P\setminus K$ tiene ancho a lo más $k-1$ y, por hipótesis inductiva, se parte en $k-1$ cadenas. Con $K$ son $k$ cadenas, y el ancho de $P$ es $k$ porque $A$ es una anticadena de tamaño $k$ y $a$ no la agranda. $\square$

∎

*Diagrama: **Tres cuadrillas alcanzan.** El diagrama de las obras con una partición en tres cadenas, una por color: Av, Ci, Ex, Fi, Re, Pa y Se (morado); Ma y Ag (verde); Es sola (naranja). Encima, resaltada, la anticadena Es, Av, Ma: tres obras que no dependen unas de otras, así que dos cuadrillas no podrían repartírselas en listas encadenadas. Ancho 3, tres cadenas: el teorema de Dilworth.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#07-diagrama-6))

En las obras, el ancho es 3 y alcanzan tres cuadrillas con listas encadenadas. Si además cada obra tiene una duración y se quiere terminar lo antes posible, el problema es de programación de proyectos, con el método de la ruta crítica, que está en [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/temario.html). El teorema de Dilworth se demuestra también como un caso del teorema de König sobre emparejamientos (capítulo 11), y así se calcula en la práctica: la menor partición en cadenas sale de un emparejamiento máximo en un grafo bipartito. El teorema de Erdős-Szekeres del capítulo 3 es un corolario de los dos de esta sección.

> **Laboratorio interactivo: Cadenas y anticadenas**
>
> Toca elementos para armar un conjunto: el laboratorio dice si es una cadena, una anticadena o ninguna de las dos. Debajo, el ancho y la altura del orden, una partición en el menor número de cadenas (de colores) y una anticadena del mayor tamaño (marcada). Cambia de ejemplo y comprueba que el número de cadenas siempre coincide con el ancho.
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#07-lab-4

## Retículos y el álgebra de Boole como retículo

En los divisores de 12, dos elementos cualesquiera tienen un supremo, su mínimo común múltiplo, y un ínfimo, su máximo común divisor. En los subconjuntos de un conjunto, el supremo de dos es su unión y el ínfimo, su intersección. Los órdenes con esa propiedad tienen nombre.

**Definición 7.12** (retículo). Un **retículo** (*lattice*) es un orden parcial en el que todo par de elementos $a,b$ tiene supremo $a\vee b$ (se lee «$a$ o $b$», en inglés *join*) e ínfimo $a\wedge b$ (se lee «$a$ y $b$», *meet*).

Las obras no forman un retículo: Es y Av no tienen ínfimo, porque nada está por debajo de los dos. Los divisores de $n$ con $\gcd$ y $\operatorname{lcm}$ sí, y también los subconjuntos con $\cup$ y $\cap$. En todo retículo valen las leyes conmutativa, asociativa, de idempotencia ($a\vee a=a$) y de absorción ($a\vee(a\wedge b)=a$), que salen directamente de la definición de supremo e ínfimo.

*Diagrama: **Retículos y no retículos.** Cuatro diagramas de Hasse. Los divisores de 12, un retículo distributivo. El pentágono $N_5$, un retículo que no es distributivo. El diamante $M_3$, otro retículo no distributivo. Y una «mariposa», con dos elementos abajo y dos arriba, cada uno de abajo unido a los dos de arriba: no es un retículo, porque los dos de abajo tienen dos cotas superiores mínimas y ninguna menor que la otra.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#07-diagrama-7))

Un retículo es **distributivo** si $a\wedge(b\vee c)=(a\wedge b)\vee(a\wedge c)$ para todos $a,b,c$; los divisores y los subconjuntos lo son. Es **complementado** si tiene un mínimo $0$ y un máximo $1$, y cada $a$ tiene un **complemento** $a'$ con $a\wedge a'=0$ y $a\vee a'=1$.

**Definición 7.13** (álgebra de Boole). Un **álgebra de Boole** (*Boolean algebra*) es un retículo distributivo y complementado.

El modelo es $\{0,1\}$ con $\vee$ = «o», $\wedge$ = «y» y $a'$ = «no $a$», el álgebra de la lógica que George Boole publicó en 1854 en *Las leyes del pensamiento*. Sus potencias $\{0,1\}^k$, con las operaciones bit a bit, son los subconjuntos de un conjunto de $k$ elementos: cada vector de bits dice qué elementos están. Así que los subconjuntos de $\{\text{agua},\text{fibra},\text{gas}\}$, los divisores de 30 y los vectores de 3 bits son la misma álgebra de Boole con tres nombres.

**Proposición 7.14** (cuándo los divisores son un álgebra de Boole). Los divisores de $n$, con $\gcd$ y $\operatorname{lcm}$, forman un álgebra de Boole si y solo si $n$ no es divisible por el cuadrado de ningún primo.

**Demostración · [Proposición 7.14](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#ord-divisores-boole).** El mínimo es 1 y el máximo, $n$. Los divisores siempre forman un retículo distributivo, porque si se escribe cada divisor por sus exponentes primos, $\gcd$ toma el mínimo de cada exponente y $\operatorname{lcm}$ el máximo, y $\min(a,\max(b,c))=\max(\min(a,b),\min(a,c))$ vale para números. Falta ver cuándo hay complementos.

Si $n=p_1p_2\cdots p_k$ con primos distintos, el complemento de $d$ es $n/d$: no comparten primos, así que $\gcd(d,n/d)=1$, y juntos tienen todos, así que $\operatorname{lcm}(d,n/d)=n$.

Si $p^2\mid n$ para algún primo $p$, el divisor $p$ no tiene complemento. Si $d'$ lo fuera, $\operatorname{lcm}(p,d')=n$ obliga a que $d'$ tenga el exponente de $p$ que tiene $n$, que es al menos 2; entonces $p\mid d'$ y $\gcd(p,d')=p\neq1$. $\square$

∎

Por eso el diagrama de 30 es un cubo y el de 12 no. El teorema de representación de Marshall Stone (1936) dice algo más fuerte: toda álgebra de Boole finita es isomorfa a los subconjuntos de algún conjunto, así que tiene $2^k$ elementos. No hay un álgebra de Boole de 6 elementos.

Las álgebras de Boole son el lenguaje de los circuitos digitales: cada compuerta calcula una operación de $\{0,1\}$, y simplificar un circuito es simplificar una expresión booleana. Las compuertas y los circuitos están en [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/temario.html) y la lógica proposicional, en [Lógica simbólica](https://aaramirez.github.io/logica-simbolica/temario.html). Los retículos aparecen además en otros dos lugares de la computación:

- **Análisis estático.** Un compilador que quiere saber qué valores puede tener una variable sin ejecutar el programa trabaja sobre un retículo de «informaciones posibles» y combina las ramas de un `if` con el supremo. El método, la **interpretación abstracta** (*abstract interpretation*), es de Patrick y Radhia Cousot (1977), y la usan los compiladores y los analizadores de código; está en [Compiladores](https://aaramirez.github.io/compiladores/temario.html).
- **Datos replicados.** Cuando dos copias de un mismo dato se editan sin conexión, como una lista compartida en dos teléfonos, al reconectarse hay que fusionarlas. Los **CRDT** (*conflict-free replicated data types*) guardan el estado en un semirretículo y fusionan con el supremo, que es conmutativo, asociativo e idempotente: no importa en qué orden ni cuántas veces lleguen los cambios. Están en [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/temario.html).

> **En la práctica.** **El plan de obras de una ciudad.** Las oficinas de obras públicas y las empresas constructoras planifican con herramientas de gestión de proyectos, como Microsoft Project, Primavera P6 o las alternativas libres como ProjectLibre. Todas guardan las tareas y sus dependencias como un grafo acíclico dirigido, rechazan las dependencias circulares y calculan un orden topológico antes de asignar fechas. Cuando dos obras de servicios distintos van en la misma calle, como el agua y la fibra de este capítulo, coordinarlas para abrir la zanja una sola vez es una decisión de orden parcial: las dos tuberías son incomparables entre sí, pero ambas van entre la excavación y el relleno.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Dibuja el diagrama de Hasse de los divisores de 18 y di cuántos segmentos tiene.

**Pista.** $18=2\cdot3^2$: los divisores forman una escalera de $2\times3$.

**Solución.** Divisores: 1, 2, 3, 6, 9, 18. Segmentos: 1–2, 1–3, 2–6, 3–6, 3–9, 6–18, 9–18. Son 7.

**Ejercicio 7.2** ★☆☆. En el orden de las obras, encuentra los elementos minimales y maximales, y di si hay mínimo y máximo.

**Pista.** Mira la columna «Debe esperar a» y quién no aparece en ella.

**Solución.** Minimales: Es, Av, Ma (no esperan a nadie). Maximal: Se, que además es el máximo, porque todas las obras van antes que ella. No hay mínimo.

**Ejercicio 7.3** ★★☆. ¿Cuántas extensiones lineales tiene una anticadena de $n$ elementos? ¿Y una cadena? ¿Y la unión disjunta de dos cadenas de $a$ y $b$ elementos?

**Pista.** En el último caso, un orden total queda determinado por qué posiciones ocupan los elementos de la primera cadena.

**Solución.** Una anticadena: $n!$. Una cadena: 1. Dos cadenas disjuntas: $\binom{a+b}{a}$, porque se eligen las posiciones de la primera y el orden dentro de cada cadena es forzado.

**Ejercicio 7.4** ★★☆. Demuestra que en un retículo vale la absorción: $a\vee(a\wedge b)=a$.

**Pista.** $a\wedge b\preceq a$, y el supremo de dos elementos comparables es el mayor.

**Solución.** Como $a\wedge b$ es cota inferior de $\{a,b\}$, $a\wedge b\preceq a$. Entonces $a$ es cota superior de $\{a,a\wedge b\}$, y cualquier otra cota superior está por encima de $a$. Así $a$ es la menor: $a\vee(a\wedge b)=a$.

**Ejercicio 7.5** ★★☆. Muestra que los divisores de 12 forman un retículo que no es un álgebra de Boole, encontrando un elemento sin complemento.

**Pista.** Usa [Proposición 7.14](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html#ord-divisores-boole) con $p=2$.

**Solución.** El 2 no tiene complemento: un $d'$ con $\operatorname{lcm}(2,d')=12$ debe ser múltiplo de 4, y entonces $\gcd(2,d')=2\neq1$. También le pasa al 6.

**Ejercicio 7.6** ★★★. Demuestra el teorema de Erdős-Szekeres a partir del de Mirsky: toda sucesión de $rs+1$ números distintos tiene una subsucesión creciente de largo $r+1$ o una decreciente de largo $s+1$.

**Pista.** Ordena las posiciones $i$ con $i\preceq j$ si $i\le j$ y $x_i\le x_j$. Las cadenas son subsucesiones crecientes y las anticadenas, decrecientes.

**Solución.** Con ese orden, una cadena es una subsucesión creciente y una anticadena, una decreciente (dos posiciones $i<j$ incomparables tienen $x_i>x_j$). Si no hay creciente de largo $r+1$, la altura es a lo más $r$ y, por Mirsky, las $rs+1$ posiciones se parten en a lo más $r$ anticadenas. Por el palomar, alguna tiene al menos $s+1$ elementos: una subsucesión decreciente de largo $s+1$.

## Con la IA

### Prompt para la IA: Revisar la demostración de Dilworth

```
Te paso mi resumen de la demostración de Galvin del teorema de Dilworth. Dime en qué paso se usa que $a$ es maximal y en cuál que cada anticadena de tamaño $k$ toca cada cadena exactamente una vez, y si mi resumen se salta alguno.
```

### Prompt para la IA: Mi propio orden parcial

```
Ayúdame a modelar como orden parcial las tareas de un proyecto mío (una mudanza, un viaje, una entrega). Pregúntame las tareas y sus dependencias, dibuja el diagrama de Hasse en texto y dime su ancho, su altura y un orden topológico, explicando cómo los calculaste.
```

## La idea clave

Un orden parcial dice qué va antes de qué y deja libres los pares que no importan. Su diagrama de Hasse lo dibuja con solo los cubrimientos, y en un conjunto finito eso alcanza para reconstruirlo todo. Todo orden finito tiene elementos minimales, y por eso siempre se puede completar a un orden total: sacando minimales uno por uno, el algoritmo de Kahn ordena obras, compilaciones, paquetes y celdas de una planilla. El ancho cuenta cuántas cosas pueden ir en paralelo y, por el teorema de Dilworth, cuántas cadenas hacen falta; la altura, por el de Mirsky, cuántas etapas. Cuando todo par tiene supremo e ínfimo, el orden es un retículo, y el álgebra de Boole de los circuitos es el retículo de los subconjuntos. Lo que se lleva el capítulo: **un orden parcial se dibuja sin flechas redundantes y siempre admite un orden total compatible**.

## Pruébate

### Pruébate

- **¿Por qué la divisibilidad es antisimétrica en los enteros positivos pero no en todos los enteros?**
  Respuesta: Porque en los enteros $2\mid-2$ y $-2\mid2$ sin que sean iguales. En los positivos, $a\mid b$ y $b\mid a$ obligan a $a=b$.
- **¿Qué segmentos tiene el diagrama de Hasse de $\{1,2,4,8\}$ con la divisibilidad?**
  Respuesta: Tres: 1–2, 2–4 y 4–8. Es una cadena, y los demás pares (como 1 y 8) los da la transitividad.
- **¿En qué se diferencia un elemento maximal del máximo?**
  Respuesta: Un maximal no tiene a nadie por encima; el máximo está por encima de todos. Puede haber varios maximales y ningún máximo, como 4 y 6 en $\{1,2,3,4,6\}$.
- **¿Qué hace el algoritmo de Kahn si hay un ciclo de dependencias?**
  Respuesta: Se queda sin obras con contador 0 antes de terminar: la lista sale incompleta y eso delata el ciclo.
- **¿Cuántas cuadrillas con listas encadenadas hacen falta para las obras de la avenida y por qué?**
  Respuesta: Tres. El ancho es 3 (por ejemplo, Es, Av y Ma son incomparables) y, por Dilworth, tres cadenas alcanzan.
- **¿Por qué los divisores de 30 forman un álgebra de Boole y los de 12 no?**
  Respuesta: Porque 30 = 2·3·5 no tiene primos repetidos y cada divisor tiene complemento ($d$ y $30/d$); en 12 = 2²·3, el 2 no tiene complemento.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el lema de Zorn y por qué hace falta para extender un orden parcial infinito a uno total?
   Pista: busca «Szpilrajn extension theorem Zorn's lemma».
2. ¿Qué es la conjetura 1/3–2/3 sobre las extensiones lineales y quién la propuso?
   Pista: busca «1/3-2/3 conjecture linear extensions Kislitsyn Fredman».
3. ¿Cómo se usa el teorema de König para calcular una partición mínima en cadenas con un emparejamiento bipartito?
   Pista: busca «Dilworth minimum chain cover bipartite matching Fulkerson».
4. ¿Qué es la función de Möbius de un orden parcial y cómo generaliza la inclusión-exclusión?
   Pista: busca «Möbius function poset Rota 1964».
5. ¿Qué son los relojes vectoriales y por qué ordenan los eventos de un sistema distribuido solo parcialmente?
   Pista: busca «vector clocks partial order happened-before Lamport».

## Para saber más

### Para saber más

- [graphlib, documentación de Python](https://docs.python.org/3/library/graphlib.html) · el ordenamiento topológico de la biblioteca estándar, en inglés
- [The Python 2.3 Method Resolution Order](https://docs.python.org/3/howto/mro.html) · el texto de Michele Simionato que explica la linealización C3, en inglés
- [Mathematics for Computer Science](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/) · el curso del MIT, con órdenes parciales, DAG y planificación de tareas, en inglés
- [Dilworth's theorem](https://en.wikipedia.org/wiki/Dilworth%27s_theorem) · el teorema, sus demostraciones y sus relaciones con König y Mirsky, en inglés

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

---

# Aritmética modular y congruencias

*Un tren de la Línea 1 que va y viene entre Puerto y Bellavista vuelve a empezar cada ocho tramos: para saber dónde está después de 2.026 tramos solo importa el resto. Este capítulo convierte esa idea en una aritmética completa, con inversos, los teoremas de Fermat, de Euler y chino del resto, la potencia rápida, los dígitos de control y la cuenta que hace funcionar a RSA.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/matematicas-discretas/13-congruencias.html.

El material de Computación está en proceso de curado: puede tener errores.

## Congruencias y la aritmética del reloj

La Línea 1 del metro de Ciudad Ejemplo tiene cinco estaciones: Puerto, Centro, Mirador, San Rafael y Bellavista. Un tren sale de Puerto, llega a Bellavista y vuelve, sin parar nunca. Cada recorrido de ida y vuelta tiene ocho tramos (cuatro de ida y cuatro de vuelta), así que después de 8, 16 o 800 tramos el tren está otra vez en Puerto. ¿Dónde está después de 2.026 tramos? Como $2.026 = 253 \cdot 8 + 2$, está donde estaba después de 2 tramos: en Mirador. Lo único que importa es el resto de dividir por 8.

> **Imagínalo así.** Un reloj de agujas no distingue las 3 de la tarde de hoy de las 3 de la tarde de ayer: solo muestra la hora dentro de un ciclo de 12. Si son las 9 y pasan 5 horas, el reloj marca las 2, porque 9 + 5 = 14 y 14 deja resto 2 al dividir por 12. La aritmética modular es la aritmética de ese reloj, con un ciclo de cualquier largo.

**Definición 13.1** (congruencia). Sea $n \ge 1$. Dos enteros $a$ y $b$ son **congruentes módulo $n$** (*congruent modulo n*), y se escribe $a \equiv b \pmod n$, si $n \mid a - b$. El número $n$ es el **módulo** (*modulus*).

Carl Friedrich Gauss introdujo esta notación en 1801, en sus *Disquisitiones Arithmeticae*. Que $a \equiv b \pmod n$ equivale a que $a$ y $b$ dejan el mismo resto al dividir por $n$: si $a = qn + r$ y $b = q'n + r'$, entonces $a - b = (q - q')n + (r - r')$ con $|r - r'| < n$, que es múltiplo de $n$ solo si $r = r'$. Así, $2.026 \equiv 2 \pmod 8$, $-17 \equiv 3 \pmod 5$ y $14 \equiv 2 \pmod{12}$.

La congruencia es una **relación de equivalencia** (capítulo 6): es reflexiva ($n \mid 0$), simétrica (si $n \mid a - b$, entonces $n \mid b - a$) y transitiva (si $n \mid a - b$ y $n \mid b - c$, entonces $n$ divide a la suma, $a - c$). Sus clases son las **clases de restos** (*residue classes*) $[0], [1], \dots, [n-1]$, y el conjunto de las $n$ clases se escribe $\mathbb{Z}_n$ o $\mathbb{Z}/n\mathbb{Z}$. Lo que hace útil a esta partición es que respeta las operaciones.

**Proposición 13.2** (compatibilidad con las operaciones). Si $a \equiv a' \pmod n$ y $b \equiv b' \pmod n$, entonces $a + b \equiv a' + b' \pmod n$ y $ab \equiv a'b' \pmod n$. En particular, $a^k \equiv a'^k \pmod n$ para todo $k \ge 0$.

**Demostración · [Proposición 13.2](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#prop-compatible).** Sean $a' = a + sn$ y $b' = b + tn$. Entonces $a' + b' = (a + b) + (s + t)n$ y $a'b' = ab + (at + bs + stn)n$. La afirmación sobre potencias sale por inducción sobre $k$ aplicando la del producto.

∎

Esta proposición permite reemplazar cualquier número por su resto en mitad de una cuenta. ¿En qué cifra termina $7^{2.026}$? Se trabaja módulo 10: $7^2 = 49 \equiv 9$, $7^4 \equiv 81 \equiv 1$. Como $2.026 = 4 \cdot 506 + 2$, queda $7^{2.026} = (7^4)^{506} \cdot 7^2 \equiv 1 \cdot 49 \equiv 9 \pmod{10}$. El número tiene más de 1.700 cifras y nunca hizo falta escribirlo.

*Diagrama: **La Línea 1 como un reloj de ocho posiciones.** Las cinco estaciones quedan en un círculo de ocho tramos: 0 Puerto, 1 Centro, 2 Mirador, 3 San Rafael, 4 Bellavista, y de vuelta 5 San Rafael, 6 Mirador y 7 Centro. Después de $k$ tramos el tren está en la posición $k \bmod 8$. A la derecha, la cuenta para 2.026 tramos y la tabla de sumar módulo 8, donde cada fila es la anterior corrida un lugar.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#13-diagrama-1))

Las congruencias están en todas partes donde algo se repite: los días de la semana (módulo 7), las horas (módulo 24), los ángulos (módulo 360), los índices de un **búfer circular** (*ring buffer*) en un programa, que avanza con `i = (i + 1) % n`, y las tablas de dispersión, que guardan una clave en la posición `hash(clave) % n`. Los procesadores suman enteros de 64 bits módulo $2^{64}$: cuando una suma se pasa, el resultado da la vuelta, y eso es un **desbordamiento** (*overflow*).

## Inversos modulares y cuándo existen

En $\mathbb{Z}_n$ se suma, se resta y se multiplica. ¿Se puede dividir? Dividir por $a$ es multiplicar por un número $x$ con $ax \equiv 1 \pmod n$.

**Definición 13.3** (inverso modular). Un **inverso de $a$ módulo $n$** (*modular inverse*) es un entero $x$ con $ax \equiv 1 \pmod n$. Se escribe $a^{-1} \bmod n$.

Módulo 26, el número de letras del alfabeto de las placas, el inverso de 7 es 15, porque $7 \cdot 15 = 105 = 4 \cdot 26 + 1$. En cambio, 4 no tiene inverso módulo 26: $4x$ es siempre par y $4x - 1$ es impar, así que nunca es múltiplo de 26.

**Teorema 13.4** (existencia del inverso). $a$ tiene inverso módulo $n$ si y solo si $\gcd(a, n) = 1$. En ese caso el inverso es único módulo $n$ y se calcula con el algoritmo de Euclides extendido.

**Demostración · [Teorema 13.4](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#teo-inverso).** Si $ax \equiv 1 \pmod n$, existe $y$ con $ax + ny = 1$. Todo divisor común de $a$ y $n$ divide a 1, así que $\gcd(a, n) = 1$. Recíprocamente, si $\gcd(a, n) = 1$, Bézout (capítulo 12) da $x, y$ con $ax + ny = 1$, es decir $ax \equiv 1 \pmod n$; Euclides extendido calcula ese $x$. Si $x$ y $x'$ son inversos, $x \equiv x(ax') = (xa)x' \equiv x' \pmod n$.

∎

**Corolario 13.5** (módulo un primo). Si $p$ es primo, todo $a \not\equiv 0 \pmod p$ tiene inverso: en $\mathbb{Z}_p$ se puede dividir por cualquier clase distinta de cero.

Un conjunto con suma y producto donde se puede dividir por todo lo que no es cero se llama **cuerpo** (*field*). $\mathbb{Z}_p$ es un cuerpo finito, y sobre esos cuerpos se construyen los códigos que corrigen errores en un código QR, el cifrado AES y las curvas elípticas. $\mathbb{Z}_{n}$ con $n$ compuesto no lo es: tiene **divisores de cero** (*zero divisors*), como $2 \cdot 5 \equiv 0 \pmod{10}$.

*Diagrama: **Multiplicar por 3 y por 4 módulo 10.** Cada flecha lleva un resto $x$ (arriba) a $3x \bmod 10$ o a $4x \bmod 10$ (abajo). Multiplicar por 3, que es coprimo con 10, **permuta** los diez restos: ninguno se repite, y el 7 es el que va a parar al 1, así que $3^{-1} \equiv 7$. Multiplicar por 4 **aplasta**: solo llega a los pares, dos restos van a cada uno y nadie llega al 1, así que 4 no tiene inverso.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#13-diagrama-2))

La figura muestra la razón profunda. Si $\gcd(a, n) = 1$, multiplicar por $a$ es una biyección de $\mathbb{Z}_n$: si $ax \equiv ay$, entonces $n \mid a(x - y)$ y, por el lema de Euclides, $n \mid x - y$. Como es inyectiva en un conjunto finito, también es sobreyectiva (el palomar del capítulo 3), y alguien llega al 1.

Con inversos se resuelven **congruencias lineales** (*linear congruences*) $ax \equiv b \pmod n$. Si $\gcd(a, n) = 1$, la solución es única módulo $n$: $x \equiv a^{-1} b$. Si $d = \gcd(a, n) > 1$, hay solución solo si $d \mid b$, y entonces hay $d$ soluciones módulo $n$. Por ejemplo, $6x \equiv 4 \pmod{10}$: como $\gcd(6, 10) = 2$ divide a 4, se divide todo por 2, $3x \equiv 2 \pmod 5$, se multiplica por $3^{-1} \equiv 2$ y sale $x \equiv 4 \pmod 5$: módulo 10, $x \in \{4, 9\}$.

> **Laboratorio interactivo: El reloj modular: elige n y a, y mira la tabla de multiplicar y qué elementos tienen inverso**
>
> Elige $n$ y $a$. En el reloj, cada flecha lleva $x$ a $a \cdot x \bmod n$; en la tabla, la fila de $a$ queda resaltada y las celdas con un 1 marcan los pares de inversos. Prueba $n = 10$ con $a = 3$ y con $a = 4$. Después elige un primo, como 7 u 11, y cuenta cuántas filas tienen un 1. ¿Qué tienen en común las filas sin 1?
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#13-lab-1

## El pequeño teorema de Fermat y el teorema de Euler con la función φ

Si se calculan las potencias de 3 módulo 7, aparece un ciclo: 3, 2, 6, 4, 5, 1, y vuelta a empezar. La sexta potencia da 1. Con 2 módulo 7, el ciclo es 2, 4, 1, más corto, pero también $2^6 = (2^3)^2 \equiv 1$. Pierre de Fermat enunció el fenómeno en una carta de 1640, sin demostración; Leonhard Euler la demostró en 1736.

**Teorema 13.6** (pequeño teorema de Fermat). Si $p$ es primo y $p \nmid a$, entonces $a^{p-1} \equiv 1 \pmod p$. En consecuencia, $a^p \equiv a \pmod p$ para todo entero $a$.

La idea: multiplicar por $a$ solo cambia de lugar los restos no nulos, así que su producto no cambia.

**Demostración · [Teorema 13.6](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#teo-fermat).** Los números $a, 2a, \dots, (p-1)a$ son distintos módulo $p$: si $ia \equiv ja$, como $a$ tiene inverso módulo $p$, $i \equiv j$. Ninguno es $\equiv 0$, porque $p \nmid i$ y $p \nmid a$. Son entonces $p - 1$ restos distintos entre $1, \dots, p-1$: son esos mismos restos en otro orden. Multiplicando las dos listas,

$$
a^{p-1} \cdot (p-1)! \equiv (p-1)! \pmod p.
$$

Como $(p-1)!$ es producto de números invertibles módulo $p$, es invertible; cancelándolo, $a^{p-1} \equiv 1$. Multiplicando por $a$ sale $a^p \equiv a$, que vale también si $p \mid a$, porque entonces los dos lados son $\equiv 0$.

∎

*Diagrama: **La demostración de Fermat con $p = 7$ y $a = 3$.** Arriba, los restos 1 a 6; abajo, sus triples módulo 7: 3, 6, 2, 5, 1, 4. Las flechas muestran que es una permutación: cada resto aparece una vez. Multiplicando cada fila, $3^6 \cdot 6! \equiv 6!$, y cancelando $6! = 720$ queda $3^6 = 729 \equiv 1 \pmod 7$.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#13-diagrama-3))

Para un módulo compuesto, la potencia que da 1 depende de cuántos restos son invertibles.

**Definición 13.7** (función φ de Euler). La **función φ de Euler** (*Euler's totient function*) cuenta los enteros entre 1 y $n$ coprimos con $n$: $\varphi(n) = |\{1 \le k \le n : \gcd(k, n) = 1\}|$.

Así, $\varphi(10) = 4$ (son 1, 3, 7 y 9), $\varphi(26) = 12$ y $\varphi(p) = p - 1$ para $p$ primo. Para una potencia de primo, los no coprimos con $p^k$ son los múltiplos de $p$, que son $p^{k-1}$, así que $\varphi(p^k) = p^k - p^{k-1}$. En la sección siguiente se demuestra que $\varphi(mn) = \varphi(m)\varphi(n)$ cuando $\gcd(m, n) = 1$; con eso,

$$
\varphi(n) = n \prod_{p \mid n} \left(1 - \frac{1}{p}\right).\tag{13.1}
$$

Por ejemplo, $\varphi(17.576.000) = 17.576.000 \cdot \tfrac12 \cdot \tfrac45 \cdot \tfrac{12}{13} = 6.489.600$.

**Teorema 13.8** (teorema de Euler). Si $\gcd(a, n) = 1$, entonces $a^{\varphi(n)} \equiv 1 \pmod n$.

**Demostración · [Teorema 13.8](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#teo-euler).** Es la demostración de Fermat con los restos invertibles en lugar de todos los no nulos. Sean $r_1, \dots, r_{\varphi(n)}$ los restos entre 1 y $n$ coprimos con $n$. Los productos $ar_1, \dots, ar_{\varphi(n)}$ son coprimos con $n$ (un primo que divida a $n$ y a $ar_i$ dividiría a $a$ o a $r_i$) y distintos módulo $n$ (porque $a$ es invertible). Son, por lo tanto, los mismos $r_i$ en otro orden. Multiplicando, $a^{\varphi(n)} R \equiv R \pmod n$ con $R = r_1 \cdots r_{\varphi(n)}$ invertible; cancelando $R$, queda $a^{\varphi(n)} \equiv 1$.

∎

Euler publicó esta generalización en 1763. Una consecuencia práctica: si $\gcd(a, n) = 1$, entonces $a^{-1} \equiv a^{\varphi(n) - 1} \pmod n$, otra forma de calcular inversos.

Fermat sugiere una prueba de primalidad: si $a^{n-1} \not\equiv 1 \pmod n$ para algún $a$ coprimo con $n$, entonces $n$ es compuesto, sin haber encontrado ningún factor. La implicación contraria falla. El número $561 = 3 \cdot 11 \cdot 17$ cumple $a^{560} \equiv 1 \pmod{561}$ para todo $a$ coprimo con él, y no es primo. Los compuestos con esa propiedad se llaman **números de Carmichael** (*Carmichael numbers*), por Robert Carmichael, que publicó 561 en 1910. En 1994, William Alford, Andrew Granville y Carl Pomerance demostraron que hay infinitos. Por eso las bibliotecas usan pruebas más finas, como la de Miller-Rabin.

### Práctica (en la terminal): Inversos, Fermat y el número 561

Vas a calcular inversos con `pow`, comprobar Fermat y Euler y ver cómo 561 engaña a la prueba de Fermat. Entra a la carpeta `discretas` y activa el entorno (la creaste en el capítulo 12; si no, sigue sus pasos):

```
# Windows
cd $HOME\discretas
.venv\Scripts\activate

# macOS y Linux
cd ~/discretas
source .venv/bin/activate
```

1. Guarda este programa como `fermat.py`:

```
"""Inversos modulares, Fermat, Euler y los numeros de Carmichael."""
from math import gcd
from sympy import totient, isprime

print("7^-1 mod 26 =", pow(7, -1, 26))
try:
    pow(4, -1, 26)
except ValueError as e:
    print("4^-1 mod 26:", e)

print("Potencias de 3 mod 7:", [pow(3, k, 7) for k in range(1, 13)])
phi26 = int(totient(26))
print("phi(26) =", phi26, " 5^phi(26) mod 26 =", pow(5, phi26, 26))
print("phi(17576000) =", totient(17_576_000))

def pasa_fermat(n, bases=(2, 3, 5, 7)):
    return all(pow(a, n - 1, n) == 1 for a in bases if gcd(a, n) == 1)

solo_2 = [n for n in range(3, 10_000, 2) if pasa_fermat(n, (2,)) and not isprime(n)]
print(f"Compuestos impares < 10.000 que pasan Fermat con la base 2: {len(solo_2)}, el primero {solo_2[0]}")
falsos = [n for n in range(3, 10_000, 2) if pasa_fermat(n) and not isprime(n)]
print("Compuestos impares < 10.000 que pasan Fermat con 2, 3, 5 y 7:", falsos)
print("561: 2^560 mod 561 =", pow(2, 560, 561), " y 3 * 11 * 17 =", 3 * 11 * 17)
```

2. Córrelo:

```
# Windows
python fermat.py

# macOS y Linux
python3 fermat.py
```

**Qué observar:** `pow(7, -1, 26)` da 15, y con 4 Python avisa que el inverso no existe, como dice [Teorema 13.4](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#teo-inverso). Las potencias de 3 módulo 7 se repiten cada 6, como predice Fermat. $5^{12} \bmod 26 = 1$ (Euler) y $\varphi(17.576.000) = 6.489.600$, como en [(13.1)](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#eq:phi). Con la base 2 sola se cuelan 22 compuestos impares, el primero $341 = 11 \cdot 31$. Con las cuatro bases quedan siete, y son exactamente los números de Carmichael menores que 10.000: 561, 1.105, 1.729, 2.465, 2.821, 6.601 y 8.911. Ninguna cantidad de bases coprimas los delata.

## El teorema chino del resto: los buses de dos líneas que coinciden

Dos líneas de bus paran en la estación Centro. Desde las 6:00, el bus A pasa en los minutos 2, 11, 20, … (cada 9 minutos) y el bus B en los minutos 5, 19, 33, … (cada 14). ¿Cuándo coinciden por primera vez? Hay que encontrar un minuto $x$ con

$$
x \equiv 2 \pmod 9, \qquad x \equiv 5 \pmod{14}.
$$

Los minutos del bus A son $x = 2 + 9k$. Para que también sea del bus B, $2 + 9k \equiv 5 \pmod{14}$, es decir $9k \equiv 3 \pmod{14}$. El inverso de 9 módulo 14 es 11 ($9 \cdot 11 = 99 = 7 \cdot 14 + 1$), así que $k \equiv 33 \equiv 5 \pmod{14}$ y $x = 2 + 45 = 47$. Coinciden a las 6:47 y después cada $\operatorname{lcm}(9, 14) = 126$ minutos: a las 8:53, a las 10:59, y así.

El problema es antiguo. El *Sunzi Suanjing*, un manual chino escrito entre los siglos III y V, pregunta por un número que deja resto 2 al dividir por 3, resto 3 al dividir por 5 y resto 2 al dividir por 7. La respuesta, 23, da nombre al teorema.

**Teorema 13.9** (teorema chino del resto). Sean $n_1, \dots, n_k$ enteros positivos coprimos dos a dos y $N = n_1 \cdots n_k$. Para cualesquiera $a_1, \dots, a_k$, el sistema

$$
x \equiv a_1 \pmod{n_1}, \quad \dots, \quad x \equiv a_k \pmod{n_k}
$$

tiene solución, y dos soluciones cualesquiera son congruentes módulo $N$.

La demostración construye la solución con piezas que valen 1 en un módulo y 0 en los demás.

**Demostración · [Teorema 13.9](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#teo-chino).** *Existencia.* Sea $N_i = N / n_i$, el producto de los otros módulos. Como $n_i$ es coprimo con cada $n_j$, $j \ne i$, es coprimo con su producto $N_i$ (un primo que dividiera a $n_i$ y a $N_i$ dividiría a algún $n_j$). Entonces $N_i$ tiene un inverso $M_i$ módulo $n_i$. Sea

$$
x = \sum_{i=1}^{k} a_i N_i M_i.
$$

Módulo $n_j$, todos los términos con $i \ne j$ son $\equiv 0$, porque $n_j \mid N_i$; el término $j$ es $a_j N_j M_j \equiv a_j \cdot 1$. Así $x \equiv a_j \pmod{n_j}$ para cada $j$.

*Unicidad.* Si $x$ y $x'$ son soluciones, cada $n_i$ divide a $x - x'$. Como los $n_i$ son coprimos dos a dos, su producto $N$ divide a $x - x'$ (por el ejercicio 12.2 y una inducción sobre $k$).

∎

*Diagrama: **Los buses A y B en la estación Centro, de 6:00 a 9:00.** Cada marca es un paso del bus A (azul, cada 9 minutos desde el minuto 2) o del bus B (morado, cada 14 desde el minuto 5). Las dos franjas coinciden en el minuto 47 y otra vez en el 173: la distancia entre coincidencias es $\operatorname{lcm}(9, 14) = 126$. Abajo, la resolución del sistema con el inverso de 9 módulo 14.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#13-diagrama-4))

Si los módulos no son coprimos, puede no haber solución. Si el bus A pasa cada 10 minutos desde el minuto 1 y el bus B cada 15 desde el minuto 4, los minutos de A terminan en 1 (1, 11, 21, …) y los de B en 4 o en 9 (4, 19, 34, …): módulo 5, A deja siempre resto 1 y B resto 4. En general, el sistema $x \equiv a \pmod m$, $x \equiv b \pmod n$ tiene solución si y solo si $\gcd(m, n) \mid a - b$, y entonces es única módulo $\operatorname{lcm}(m, n)$. Aquí $\gcd(10, 15) = 5$ no divide a $1 - 4 = -3$: nunca coinciden.

> **Laboratorio interactivo: El teorema chino del resto: dos líneas de bus con frecuencias distintas y el próximo minuto en que coinciden**
>
> Mueve las frecuencias y los minutos de la primera salida. La franja muestra tres horas de pasos de cada bus y marca las coincidencias. Lee abajo el sistema de congruencias y su solución. Prueba frecuencias coprimas (9 y 14) y frecuencias con un factor común (10 y 15): ¿cuándo deja de haber coincidencias y por qué la diferencia de las salidas es la que decide?
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#13-lab-2

El teorema dice algo más fuerte que «el sistema tiene solución»: la función $x \bmod N \mapsto (x \bmod n_1, \dots, x \bmod n_k)$ es una **biyección** entre $\mathbb{Z}_N$ y el producto $\mathbb{Z}_{n_1} \times \cdots \times \mathbb{Z}_{n_k}$, y respeta sumas y productos. Un número módulo $N$ es lo mismo que su lista de restos. De ahí sale la fórmula de $\varphi$.

**Corolario 13.10** (φ es multiplicativa). Si $\gcd(m, n) = 1$, entonces $\varphi(mn) = \varphi(m)\varphi(n)$.

**Demostración · [Corolario 13.10](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#cor-phi-mult).** Por el teorema chino, $x \bmod mn$ corresponde a un par $(x \bmod m, x \bmod n)$ de manera biyectiva. Además $\gcd(x, mn) = 1$ si y solo si $\gcd(x, m) = 1$ y $\gcd(x, n) = 1$. Así, los restos invertibles módulo $mn$ corresponden a los pares de restos invertibles módulo $m$ y módulo $n$, que son $\varphi(m)\varphi(n)$. Aplicándolo a la factorización $n = \prod p_i^{a_i}$ y usando $\varphi(p^a) = p^a(1 - 1/p)$ se obtiene [(13.1)](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#eq:phi).

∎

La correspondencia también acelera cuentas. Para calcular con números enormes, se calcula por separado módulo varios primos chicos y se reconstruye al final; las bibliotecas de álgebra computacional lo hacen para multiplicar polinomios y matrices de enteros. RSA usa la misma idea para descifrar unas cuatro veces más rápido, trabajando módulo $p$ y módulo $q$ por separado.

## Exponenciación rápida por cuadrados

RSA y Fermat piden potencias como $a^e \bmod n$ con exponentes de cientos de cifras. Multiplicar $a$ por sí mismo $e - 1$ veces es imposible: con $e \approx 2^{2048}$ no alcanzaría la edad del universo. La salida es escribir el exponente en binario.

Para $3^{13} \bmod 100$: $13 = 8 + 4 + 1$, que en binario es $1101$. Elevando al cuadrado se obtienen $3^1 = 3$, $3^2 = 9$, $3^4 = 81$, $3^8 = 6.561 \equiv 61$. Entonces $3^{13} = 3^8 \cdot 3^4 \cdot 3^1 \equiv 61 \cdot 81 \cdot 3 \pmod{100}$; $61 \cdot 81 = 4.941 \equiv 41$, y $41 \cdot 3 = 123 \equiv 23$. Cinco multiplicaciones en lugar de doce, y ningún número intermedio mayor que $99^2$.

**Teorema 13.11** (exponenciación rápida). El siguiente algoritmo calcula $a^e \bmod n$ con a lo sumo $2\lfloor \log_2 e \rfloor + 2$ multiplicaciones módulo $n$:

```
def potencia(a, e, n):
    resultado, base = 1, a % n
    while e > 0:
        if e % 2 == 1:
            resultado = resultado * base % n
        base = base * base % n
        e //= 2
    return resultado
```

**Demostración · [Teorema 13.11](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#teo-potencia).** Sean $a_0, e_0$ los valores iniciales. El invariante del ciclo es $\text{resultado} \cdot \text{base}^e \equiv a_0^{e_0} \pmod n$. Al empezar vale, porque $\text{resultado} = 1$ y $\text{base} \equiv a_0$. Si $e$ es par, $e = 2m$, la vuelta deja $\text{base}' = \text{base}^2$ y $e' = m$, y $(\text{base}^2)^m = \text{base}^e$. Si $e = 2m + 1$, la vuelta deja $\text{resultado}' = \text{resultado} \cdot \text{base}$, $\text{base}' = \text{base}^2$ y $e' = m$, y $\text{resultado} \cdot \text{base} \cdot \text{base}^{2m} = \text{resultado} \cdot \text{base}^e$. En los dos casos el invariante se mantiene. Cuando $e = 0$, dice $\text{resultado} \equiv a_0^{e_0}$. El ciclo da una vuelta por cada cifra binaria de $e_0$, que son $\lfloor \log_2 e_0 \rfloor + 1$, con a lo sumo dos multiplicaciones por vuelta.

∎

*Diagrama: **Elevar al cuadrado y multiplicar, para $3^{13} \bmod 100$.** El exponente 13 se lee en binario de derecha a izquierda: 1, 0, 1, 1. En cada vuelta la base se eleva al cuadrado (3, 9, 81, 61) y, si la cifra es 1, se multiplica por el resultado (1, 3, 3, 43, 23). La cifra 0 de la segunda vuelta salta la multiplicación. A la derecha, la cuenta de operaciones: 5 multiplicaciones útiles frente a 12 del método ingenuo; para un exponente de 2.048 bits, unas 3.000 frente a $2^{2048}$.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#13-diagrama-5))

La función `pow(a, e, n)` de Python hace exactamente esto, con mejoras como procesar varios bits por vuelta. Las bibliotecas criptográficas usan una variante, la **escalera de Montgomery** (*Montgomery ladder*), que hace las mismas operaciones con cada bit, sea 0 o 1. Así el tiempo de cálculo no delata los bits del exponente secreto: un atacante que mide con precisión cuánto tarda el algoritmo de arriba puede deducir dónde hay unos y dónde ceros, un **ataque de canal lateral** (*side-channel attack*).

## Dígitos de control: cédulas, tarjetas y códigos de barras

Muchos números que se tipean a mano llevan al final un **dígito de control** (*check digit*): una cifra calculada con las demás, que permite detectar los errores de tipeo más comunes. Jacobus Verhoeff clasificó en 1969 miles de errores reales al copiar números: la gran mayoría eran de una sola cifra, y el segundo tipo más común, alrededor de uno de cada diez, era el intercambio de dos cifras vecinas. Un buen dígito de control detecta los dos tipos, y la aritmética modular dice cuáles lo logran.

**Definición 13.12** (código de control ponderado). Un **código de control ponderado módulo $m$** fija pesos $w_1, \dots, w_k$ y acepta la cadena de cifras $d_1 d_2 \cdots d_k$ si y solo si $\sum_{i} w_i d_i \equiv 0 \pmod m$. El dígito de control es la cifra que se elige para cumplir esa condición.

**Teorema 13.13** (qué errores se detectan). En un código de control ponderado módulo $m$ con cifras entre 0 y 9:

1. Si $m \ge 10$ y cada peso $w_i$ es coprimo con $m$, se detecta todo error en una sola cifra.
2. Se detecta todo intercambio de las cifras distintas de las posiciones $i$ y $j$ si y solo si $(w_i - w_j)(d_i - d_j) \not\equiv 0 \pmod m$ para todo par de cifras distintas. Si $m$ es primo mayor que 9 y $w_i \not\equiv w_j$, se detectan todos.

**Demostración · [Teorema 13.13](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#teo-control).** (1) Si la cifra $d_i$ cambia por $d_i' \ne d_i$, la suma cambia en $w_i(d_i' - d_i)$. Como $w_i$ es invertible módulo $m$, esto es $\equiv 0$ solo si $d_i' \equiv d_i \pmod m$; con $m \ge 10$ y cifras entre 0 y 9, eso obliga a $d_i' = d_i$. (2) Al intercambiar $d_i$ y $d_j$, la suma cambia en $w_i d_j + w_j d_i - w_i d_i - w_j d_j = -(w_i - w_j)(d_i - d_j)$, y el error pasa inadvertido exactamente cuando ese número es $\equiv 0$. Si $m$ es primo, $w_i - w_j \not\equiv 0$ y $0 < |d_i - d_j| \le 9 < m$, el producto de dos números no divisibles por $m$ no es divisible por $m$ (lema de Euclides).

∎

El teorema explica las decisiones de los sistemas reales:

- El **ISBN-10** (*International Standard Book Number*, número internacional normalizado del libro), usado hasta 2007, trabaja módulo 11 con pesos 10, 9, …, 1. Como 11 es primo y los pesos son distintos, detecta todos los errores de una cifra y **todos** los intercambios, vecinos o no. El precio: el dígito de control puede valer 10, y se escribe X. El libro 0-306-40615-2 es válido: $10 \cdot 0 + 9 \cdot 3 + 8 \cdot 0 + 7 \cdot 6 + 6 \cdot 4 + 5 \cdot 0 + 4 \cdot 6 + 3 \cdot 1 + 2 \cdot 5 + 1 \cdot 2 = 132 = 12 \cdot 11$.
- El **EAN-13** (*European Article Number*, el código de barras de los productos) trabaja módulo 10 con pesos 1, 3, 1, 3, … Los dos pesos son coprimos con 10, así que detecta todo error de una cifra, pero $w_i - w_j = \pm 2$ no es invertible módulo 10: un intercambio de vecinas que difieren en 5 (como 16 por 61) pasa inadvertido.
- El **algoritmo de Luhn**, que patentó Hans Peter Luhn, de IBM, en 1960, protege los números de las tarjetas de pago (norma ISO/IEC 7812) y muchos números de identificación. Duplica una cifra de cada dos, empezando por la penúltima, y si el doble pasa de 9 le resta 9. Esa función, $0, 1, \dots, 9 \mapsto 0, 2, 4, 6, 8, 1, 3, 5, 7, 9$, es una permutación, y por eso detecta todo error de una cifra. Detecta todos los intercambios de vecinas salvo el de 09 por 90.
- Las cédulas y los números de identificación tributaria de muchos países latinoamericanos usan variantes de módulo 10 o de módulo 11, y el **IBAN** (*International Bank Account Number*, número internacional de cuenta bancaria) usa módulo 97 (norma ISO 7064), que detecta casi todos los errores comunes.

*Diagrama: **El algoritmo de Luhn sobre 7992739871 y su dígito de control 3.** De derecha a izquierda, las cifras en posición par (contando el dígito de control como la primera) se duplican; si el doble pasa de 9 se le resta 9 (16 → 7, 18 → 9). Se suman todas: 70. Como 70 ≡ 0 (mód 10), el número 79927398713 es válido. Abajo, el mismo número con el 1 de la penúltima posición cambiado por un 7: ese 7 se duplica (14 → 5), la suma da 73 y el error se detecta.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#13-diagrama-6))

### Práctica (en la terminal): Valida dígitos de control y busca los errores que no se detectan

Vas a programar Luhn, EAN-13 e ISBN-10 y buscar por fuerza bruta los intercambios de vecinas que cada uno deja pasar. Usa la carpeta `discretas` con el entorno activado.

1. Guarda este programa como `control.py`:

```
"""Digitos de control: Luhn, EAN-13 e ISBN-10, y los intercambios que no detectan."""

def luhn(s):
    total = 0
    for i, c in enumerate(reversed(s)):
        d = int(c)
        if i % 2 == 1:
            d = 2 * d - 9 if d > 4 else 2 * d
        total += d
    return total % 10

def ean13(s):
    return sum(int(c) * (1 if i % 2 == 0 else 3) for i, c in enumerate(s)) % 10

def isbn10(s):
    valores = [10 if c == "X" else int(c) for c in s]
    return sum(w * v for w, v in zip(range(10, 0, -1), valores)) % 11

casos = [("Luhn", luhn, "79927398713"), ("EAN-13", ean13, "4006381333931"), ("ISBN-10", isbn10, "0306406152")]
for nombre, resto, numero in casos:
    print(f"{nombre}: {numero} valido? {resto(numero) == 0}")
    pasan = set()
    for i in range(len(numero) - 1):
        for x in "0123456789":
            for y in "0123456789":
                if x != y:
                    s = numero[:i] + x + y + numero[i + 2:]
                    t = numero[:i] + y + x + numero[i + 2:]
                    if resto(s) == resto(t):
                        pasan.add("".join(sorted(x + y)))
    print(f"   pares vecinos cuyo intercambio no detecta: {sorted(pasan) or 'ninguno'}")
```

2. Córrelo:

```
# Windows
python control.py

# macOS y Linux
python3 control.py
```

**Qué observar:** los tres números de ejemplo son válidos. El programa prueba, en cada par de posiciones vecinas, todos los pares de cifras distintas y anota los que dejan igual el resto de la suma de control: si una de las dos cadenas es válida, la otra también. Luhn deja pasar solo el par 09, como dice el texto. EAN-13 deja pasar los pares que difieren en 5 (05, 16, 27, 38, 49), porque $(w_i - w_j)(d_i - d_j) = \pm 2 \cdot \pm 5 \equiv 0 \pmod{10}$. ISBN-10 no deja pasar ninguno, porque 11 es primo.

## Un adelanto de RSA; la criptografía completa está en Criptografía

Todo lo anterior se junta en el sistema de **clave pública** (*public-key cryptography*) más conocido: **RSA**, por Ron Rivest, Adi Shamir y Leonard Adleman, que lo presentaron en 1977. Clifford Cocks había llegado a la misma idea en 1973 en el GCHQ británico, pero su trabajo fue secreto hasta 1997. En un sistema de clave pública, cualquiera puede cifrar con una clave que se publica, y solo el dueño de la clave privada puede descifrar.

> **Imagínalo así.** Piensa en un candado abierto que cualquiera puede cerrar apretándolo, pero que solo abre la llave de su dueño. El dueño reparte copias del candado abierto por toda la ciudad (la clave pública) y guarda la llave (la clave privada). Quien quiera mandarle algo lo mete en una caja, la cierra con uno de esos candados y la envía. Nadie en el camino puede abrirla, ni siquiera el que la cerró.

Las tres operaciones son:

1. **Generar las claves.** Se eligen dos primos grandes $p \ne q$, se calcula $n = pq$ y $\varphi(n) = (p-1)(q-1)$. Se elige $e$ coprimo con $\varphi(n)$ y se calcula $d = e^{-1} \bmod \varphi(n)$ con Euclides extendido. La clave pública es $(n, e)$; la privada, $d$.
2. **Cifrar** un mensaje $m$, con $0 \le m < n$: $c = m^e \bmod n$, con exponenciación rápida.
3. **Descifrar**: $m = c^d \bmod n$.

Con los primos de juguete $p = 61$ y $q = 53$: $n = 3.233$, $\varphi(n) = 60 \cdot 52 = 3.120$, $e = 17$ y $d = 2.753$, porque $17 \cdot 2.753 = 46.801 = 15 \cdot 3.120 + 1$. El mensaje $m = 65$ se cifra como $65^{17} \bmod 3.233 = 2.790$, y $2.790^{2.753} \bmod 3.233 = 65$. Que esto funcione siempre es un teorema de este capítulo.

**Teorema 13.14** (corrección de RSA). Sean $p \ne q$ primos, $n = pq$ y $ed \equiv 1 \pmod{(p-1)(q-1)}$. Entonces $m^{ed} \equiv m \pmod n$ para todo entero $m$.

**Demostración · [Teorema 13.14](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#teo-rsa).** Escribimos $ed = 1 + k(p-1)(q-1)$ con $k \ge 0$. Veamos primero que $m^{ed} \equiv m \pmod p$. Si $p \mid m$, los dos lados son $\equiv 0$. Si no, por Fermat $m^{p-1} \equiv 1 \pmod p$, y

$$
m^{ed} = m \cdot \left(m^{p-1}\right)^{k(q-1)} \equiv m \cdot 1 = m \pmod p.
$$

Del mismo modo, $m^{ed} \equiv m \pmod q$. Entonces $p$ y $q$ dividen a $m^{ed} - m$, y como son primos distintos, $pq = n$ lo divide (por la unicidad del teorema chino).

∎

La demostración vale también para los $m$ que comparten un factor con $n$, que el teorema de Euler solo no cubriría. La seguridad descansa en que, conociendo $n$ y $e$, calcular $d$ parece exigir $\varphi(n)$, y calcular $\varphi(n)$ equivale a factorizar $n$: si se conocen $n$ y $\varphi(n)$, entonces $p + q = n - \varphi(n) + 1$, y $p$ y $q$ son las raíces de $x^2 - (p+q)x + n$. Con primos de más de 1.000 bits, nadie sabe factorizar $n$ en un tiempo razonable.

*Diagrama: **RSA en tres momentos, con los números de juguete.** Tres líneas de vida: el receptor (izquierda), el canal público (centro) y el emisor (derecha). ① El receptor genera las claves: elige $p = 61$ y $q = 53$, calcula $n = 3.233$ y $ arphi(n) = 3.120$, elige $e = 17$ y obtiene $d = 2.753$ con Euclides extendido. ② Publica $(n, e)$ (flecha verde) y guarda $d$ en secreto. ③ El emisor cifra $m = 65$ con exponenciación rápida y ④ envía $c = 2.790$ por el canal, que cualquiera puede leer. ⑤ El receptor descifra con $d$ y recupera 65. Abajo, qué resultado usa cada paso.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#13-diagrama-7))

> **Laboratorio interactivo: RSA de juguete: elige dos primos pequeños, cifra un mensaje y descífralo**
>
> Elige dos primos y un exponente $e$ (la lista solo ofrece los coprimos con $\varphi(n)$). Escribe una palabra en mayúsculas: cada letra se cifra por separado con su código ASCII. Mira la tabla de cifrado y descifrado, y prueba «Atacar»: con números tan chicos, factorizar $n$ por tanteo toma pocos pasos y revela $d$. ¿Qué pasa con dos letras iguales?
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/13-congruencias.html#13-lab-3

Lo que el laboratorio muestra con las letras repetidas es una de las razones por las que este «RSA de libro de texto» no se usa tal cual. El RSA real cifra con relleno aleatorio (el esquema OAEP), elige primos de más de 1.000 bits con pruebas de primalidad y suele cifrar solo una clave simétrica, que luego protege el mensaje. Todo eso, las firmas digitales y por qué RSA va cediendo terreno a las curvas elípticas están en [Criptografía](https://aaramirez.github.io/criptografia/temario.html).

> **En la práctica.** **La aritmética modular en una conexión HTTPS.** Al abrir un sitio seguro, el navegador y el servidor acuerdan claves con aritmética modular: el intercambio de Diffie-Hellman eleva números a exponentes secretos módulo un primo o sobre una curva elíptica, y las firmas del certificado del sitio usan RSA o curvas elípticas. Bibliotecas como OpenSSL, BoringSSL y la de Go implementan la exponenciación con la escalera de Montgomery y la multiplicación modular con la **reducción de Montgomery**, que evita las divisiones lentas. Los dígitos de control trabajan en otro rincón: cada vez que una tienda en línea marca en rojo un número de tarjeta mal escrito antes de enviarlo, corrió Luhn en el navegador.

## Ejercicios

**Ejercicio 13.1** ★☆☆. Calcula $2^{100} \bmod 7$ y la última cifra de $3^{2.026}$.

**Pista.** Busca el ciclo de las potencias: $2^3 \equiv 1 \pmod 7$ y $3^4 \equiv 1 \pmod{10}$.

**Solución.** $100 = 3 \cdot 33 + 1$, así que $2^{100} = (2^3)^{33} \cdot 2 \equiv 2 \pmod 7$. $2.026 = 4 \cdot 506 + 2$, así que $3^{2.026} \equiv 3^2 = 9 \pmod{10}$: termina en 9.

**Ejercicio 13.2** ★★☆. Resuelve $x \equiv 2 \pmod 3$, $x \equiv 3 \pmod 5$, $x \equiv 2 \pmod 7$ (el problema del *Sunzi Suanjing*) con la fórmula de la demostración del teorema chino.

**Pista.** $N = 105$, $N_1 = 35$, $N_2 = 21$, $N_3 = 15$. Calcula el inverso de cada $N_i$ módulo $n_i$.

**Solución.** $35 \equiv 2 \pmod 3$, con inverso 2; $21 \equiv 1 \pmod 5$, con inverso 1; $15 \equiv 1 \pmod 7$, con inverso 1. Entonces $x = 2 \cdot 35 \cdot 2 + 3 \cdot 21 \cdot 1 + 2 \cdot 15 \cdot 1 = 140 + 63 + 30 = 233 \equiv 23 \pmod{105}$.

**Ejercicio 13.3** ★★☆. Demuestra que si $p$ es primo, las únicas soluciones de $x^2 \equiv 1 \pmod p$ son $x \equiv \pm 1$. Muestra que módulo 8 hay cuatro.

**Pista.** $x^2 - 1 = (x - 1)(x + 1)$ y el lema de Euclides.

**Solución.** Si $p \mid (x-1)(x+1)$, por el lema de Euclides $p \mid x - 1$ o $p \mid x + 1$. Módulo 8, $1^2, 3^2, 5^2, 7^2$ son todos $\equiv 1$, porque $9, 25, 49 \equiv 1 \pmod 8$. Este hecho es la base de la prueba de Miller-Rabin.

**Ejercicio 13.4** ★★★. En RSA con $n = 3.233$ y $e = 17$, alguien descubre que $\varphi(n) = 3.120$. Recupera $p$ y $q$ sin probar divisores.

**Pista.** $p + q = n - \varphi(n) + 1$ y $pq = n$.

**Solución.** $p + q = 3.233 - 3.120 + 1 = 114$. Las raíces de $x^2 - 114x + 3.233 = 0$ son $x = (114 \pm \sqrt{114^2 - 4 \cdot 3.233})/2 = (114 \pm \sqrt{64})/2$, es decir 61 y 53.

## La idea clave

Una congruencia $a \equiv b \pmod n$ dice que $a$ y $b$ dejan el mismo resto, y como la suma y el producto la respetan, se puede reemplazar cada número por su resto en mitad de la cuenta. Un número tiene inverso módulo $n$ exactamente cuando es coprimo con $n$, y Euclides extendido lo calcula. Fermat y Euler dicen cuándo una potencia vuelve a 1; el teorema chino del resto dice que un número módulo $N$ es lo mismo que su lista de restos módulo factores coprimos; la exponenciación por cuadrados calcula potencias gigantes en pocos pasos; los dígitos de control detectan errores gracias a los inversos, y RSA junta todo en una demostración de media página. Trabajar módulo n mantiene los números pequeños y conserva las operaciones.

## Pruébate

### Pruébate

- **¿En qué estación está un tren de la Línea 1 que salió de Puerto después de 1.003 tramos?**
  Respuesta: 1.003 = 125 · 8 + 3: en la posición 3, San Rafael (de ida).
- **¿Cuál es el inverso de 3 módulo 10 y por qué 5 no tiene inverso módulo 10?**
  Respuesta: 7, porque 3 · 7 = 21 ≡ 1. El 5 no tiene inverso porque gcd(5, 10) = 5 ≠ 1: 5x módulo 10 solo vale 0 o 5.
- **¿Cuánto vale $\varphi(26)$ y qué dice el teorema de Euler para $a = 3$?**
  Respuesta: $\varphi(26) = 26 \cdot \tfrac12 \cdot \tfrac{12}{13} = 12$, y $3^{12} \equiv 1 \pmod{26}$.
- **¿Por qué el sistema $x \equiv 1 \pmod{10}$, $x \equiv 4 \pmod{15}$ no tiene solución?**
  Respuesta: Porque gcd(10, 15) = 5 no divide a 1 − 4 = −3: módulo 5, la primera dice x ≡ 1 y la segunda x ≡ 4.
- **¿Cuántas multiplicaciones hace la exponenciación rápida para $a^{1.000}$?**
  Respuesta: 1.000 en binario es 1111101000: diez cifras, seis de ellas unos. A lo sumo diez cuadrados y seis productos, 16 multiplicaciones, frente a 999.
- **¿Por qué el ISBN-10 detecta todos los intercambios y el EAN-13 no?**
  Respuesta: Porque el ISBN-10 trabaja módulo 11, que es primo, con pesos distintos; el EAN-13 trabaja módulo 10 con pesos 1 y 3, cuya diferencia 2 no es invertible módulo 10.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la prueba de Miller-Rabin y por qué ningún número de Carmichael la engaña para todas las bases?
   Pista: busca «Miller-Rabin strong pseudoprime witnesses».
2. ¿Qué es la reducción de Montgomery y cómo evita la división en la multiplicación modular?
   Pista: busca «Montgomery modular multiplication REDC».
3. ¿Qué es el relleno OAEP y qué ataques evita en RSA?
   Pista: busca «RSA-OAEP Bellare Rogaway 1994».
4. ¿Qué es el algoritmo de Verhoeff y por qué detecta todos los intercambios de vecinas con solo cifras del 0 al 9?
   Pista: busca «Verhoeff check digit dihedral group D5».
5. ¿Qué es el logaritmo discreto y por qué Diffie-Hellman depende de que sea difícil?
   Pista: busca «discrete logarithm problem Diffie-Hellman 1976».

## Para saber más

### Para saber más

- [A Method for Obtaining Digital Signatures and Public-Key Cryptosystems](https://people.csail.mit.edu/rivest/Rsapaper.pdf) · el artículo original de RSA (1978), en inglés
- [Binary Exponentiation](https://cp-algorithms.com/algebra/binary-exp.html) · la exponenciación rápida con código y aplicaciones, en inglés
- [Chinese Remainder Theorem](https://cp-algorithms.com/algebra/chinese-remainder-theorem.html) · el teorema chino del resto con su algoritmo, en inglés
- [Función pow de Python](https://docs.python.org/3/library/functions.html#pow) · la documentación de pow(a, e, n) y del inverso con exponente −1, en inglés

---

# Probabilidad discreta

*Si la oficina de tránsito sortea placas al azar, ¿cuántos vehículos hacen falta para que dos reciban la misma? Menos de cinco mil, entre 17.576.000 placas posibles. Este capítulo arma la probabilidad sobre conjuntos finitos con lo que ya sabes contar, demuestra la linealidad de la esperanza y la usa para algo sorprendente: probar que un objeto existe sin construirlo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html.

El material de Computación está en proceso de curado: puede tener errores.

## Espacios muestrales finitos: probabilidad como conteo

La oficina de tránsito de Ciudad Ejemplo decide asignar las placas nuevas al azar, para que nadie pueda pedir una combinación especial. ¿Qué probabilidad hay de que una placa tenga las tres letras iguales? El capítulo 2 contó las placas: 26³ · 10³ = 17.576.000. Las que tienen las tres letras iguales son 26 · 10³ = 26.000. Si todas las placas tienen la misma oportunidad, la probabilidad es el cociente: 26.000 / 17.576.000 = 1/676, algo menos de una en seiscientas.

> **Imagínalo así.** Imagina una urna con 17.576.000 bolitas, una por placa, bien mezcladas. Sacar una placa al azar es meter la mano y sacar una bolita. La probabilidad de un tipo de placa es la fracción de bolitas de ese tipo: si una de cada 676 tiene las tres letras iguales, la mano la encuentra una vez de cada 676, en promedio.

**Definición 14.1** (espacio de probabilidad finito). Un **espacio de probabilidad finito** (*finite probability space*) es un conjunto finito no vacío $\Omega$, el **espacio muestral** (*sample space*), con una función $p: \Omega \to [0, 1]$ tal que $\sum_{\omega \in \Omega} p(\omega) = 1$. Cada $\omega$ es un **resultado** (*outcome*); cada subconjunto $A \subseteq \Omega$ es un **evento** (*event*), y su probabilidad es $P(A) = \sum_{\omega \in A} p(\omega)$.

Si todos los resultados tienen la misma probabilidad, $p(\omega) = 1/|\Omega|$, el espacio es **uniforme** (*uniform*) y

$$
P(A) = \frac{|A|}{|\Omega|}.\tag{14.1}
$$

Es la definición clásica de Pierre-Simon Laplace: casos favorables sobre casos posibles. Con ella, la probabilidad sobre un conjunto finito es combinatoria: todo lo que el capítulo 2 enseñó a contar se vuelve una probabilidad. Con una placa al azar, la probabilidad de que sus tres cifras sean distintas es $10 \cdot 9 \cdot 8 / 10^3 = 0{,}72$; la de que tenga al menos una letra A es $1 - (25/26)^3 \approx 0{,}111$, contando por el complemento.

**Proposición 14.2** (reglas básicas). En un espacio de probabilidad finito, para eventos $A$ y $B$:

1. $P(\varnothing) = 0$, $P(\Omega) = 1$ y $P(\Omega \setminus A) = 1 - P(A)$.
2. Si $A \subseteq B$, entonces $P(A) \le P(B)$.
3. $P(A \cup B) = P(A) + P(B) - P(A \cap B)$; en particular, $P(A \cup B) \le P(A) + P(B)$.

**Demostración · [Proposición 14.2](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html#prop-reglas).** Todas salen de que $P$ es una suma de pesos no negativos. (1) La suma vacía es 0; la de todo $\Omega$ es 1; y $A$ y su complemento reparten $\Omega$, así que sus probabilidades suman 1. (2) $P(B) = P(A) + P(B \setminus A)$ y el segundo término es $\ge 0$. (3) En $P(A) + P(B)$, cada resultado de $A \cap B$ se cuenta dos veces y los demás de $A \cup B$ una vez; restando $P(A \cap B)$ queda cada uno una vez. Es la inclusión-exclusión del capítulo 3 con pesos.

∎

La desigualdad $P(A \cup B) \le P(A) + P(B)$, extendida a muchos eventos, se llama **cota de la unión** (*union bound*) y es la herramienta más usada de la sección 5. En 1933, Andréi Kolmogorov dio los axiomas de la probabilidad para espacios cualesquiera, incluidos los infinitos; en lo finito, todo se reduce a esta suma de pesos.

*Diagrama: **Las dos últimas cifras de una placa como espacio muestral.** Cada casilla de la cuadrícula de 10 × 10 es un resultado, todos igual de probables. El evento $A$, «las dos cifras son iguales», es la diagonal (10 casillas, rosa); el evento $B$, «la última cifra es par», son cinco columnas (50 casillas, azul). Su intersección tiene 5 casillas. Contar da $P(A) = 0{,}1$, $P(B) = 0{,}5$ y $P(A \cap B) = 0{,}05$. A la derecha, la probabilidad condicional: mirar solo dentro de $B$.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html#14-diagrama-1))

## Probabilidad condicional, independencia y el teorema de Bayes

Si ya se sabe que la última cifra de la placa es par, ¿cambia la probabilidad de que las dos últimas cifras sean iguales? Saber algo reduce el espacio: ahora solo cuentan las 50 casillas de $B$, y de ellas 5 están en la diagonal. La probabilidad sigue siendo $5/50 = 0{,}1$. Saber que la última es par no dijo nada sobre si las dos son iguales.

**Definición 14.3** (probabilidad condicional e independencia). Si $P(B) > 0$, la **probabilidad condicional** (*conditional probability*) de $A$ dado $B$ es

$$
P(A \mid B) = \frac{P(A \cap B)}{P(B)}.
$$

Dos eventos son **independientes** (*independent*) si $P(A \cap B) = P(A)\,P(B)$; con $P(B) > 0$, eso equivale a $P(A \mid B) = P(A)$.

La independencia no siempre es intuitiva. Lanza dos monedas y llama $A$ a «la primera sale cara», $B$ a «la segunda sale cara» y $C$ a «las dos salen igual». Cada par es independiente: por ejemplo, $P(A \cap C) = P(\text{cara, cara}) = 1/4 = P(A)\,P(C)$. Pero los tres juntos no lo son: si $A$ y $B$ ocurren, $C$ ocurre seguro, así que $P(A \cap B \cap C) = 1/4 \ne 1/8$. **Independencia de a pares** (*pairwise independence*) no implica **independencia mutua** (*mutual independence*), que exige la regla del producto para cada subfamilia. La distinción importa en el análisis de funciones de dispersión, donde muchas familias solo garantizan independencia de a pares.

Multiplicando la definición, $P(A \cap B) = P(A \mid B)\,P(B)$. Si $B_1, \dots, B_k$ parten $\Omega$ en eventos de probabilidad positiva, sumando sobre los pedazos se obtiene la **ley de la probabilidad total** (*law of total probability*):

$$
P(A) = \sum_{i=1}^{k} P(A \mid B_i)\, P(B_i).\tag{14.2}
$$

**Teorema 14.4** (teorema de Bayes). Si $B_1, \dots, B_k$ parten $\Omega$ con $P(B_i) > 0$ y $P(A) > 0$, entonces

$$
P(B_j \mid A) = \frac{P(A \mid B_j)\,P(B_j)}{\sum_{i=1}^{k} P(A \mid B_i)\,P(B_i)}.
$$

**Demostración · [Teorema 14.4](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html#teo-bayes).** Por la definición, $P(B_j \mid A) = P(A \cap B_j)/P(A)$. El numerador es $P(A \mid B_j)\,P(B_j)$, otra vez por la definición, y el denominador es [(14.2)](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html#eq:total).

∎

El resultado lleva el nombre de Thomas Bayes, cuyo ensayo publicó Richard Price en 1763, dos años después de la muerte de Bayes; Laplace lo formuló en general. Su uso típico es invertir una condicional: se conoce qué tan seguido un síntoma aparece con una causa, y se quiere saber qué tan probable es la causa dado el síntoma.

Un ejemplo con la ciudad. Los semáforos tienen un sensor que avisa cuando creen que la lámpara falló. En un día cualquiera, el 2 % de los semáforos está averiado. Si un semáforo está averiado, el sensor avisa con probabilidad 0,95; si está sano, da una falsa alarma con probabilidad 0,10. Llega una alarma. ¿Qué probabilidad hay de que el semáforo esté averiado? Con Bayes:

$$
P(\text{averiado} \mid \text{alarma}) = \frac{0{,}95 \cdot 0{,}02}{0{,}95 \cdot 0{,}02 + 0{,}10 \cdot 0{,}98} = \frac{0{,}019}{0{,}117} \approx 0{,}162.
$$

Solo el 16 %. La mayoría de las alarmas son falsas, aunque el sensor «acierte el 95 %», porque hay muchos más semáforos sanos que averiados. Olvidar la proporción de partida, la **probabilidad previa** (*prior probability*), es un error tan común que tiene nombre: la **falacia de la tasa base** (*base rate fallacy*).

*Diagrama: **Bayes con frecuencias: 1.000 semáforos.** El árbol parte primero por el estado real (20 averiados, 980 sanos) y después por lo que dice el sensor: de los 20 averiados, 19 dan alarma; de los 980 sanos, 98 dan falsa alarma. A la derecha se juntan todas las alarmas, 19 + 98 = 117, y solo 19 vienen de semáforos averiados: 19/117 ≈ 16 %. Contar personas o casos en lugar de porcentajes hace evidente el resultado.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html#14-diagrama-2))

Los filtros de correo no deseado usaron esta cuenta a gran escala desde que Paul Graham publicó en 2002 «A Plan for Spam»: cada palabra de un mensaje mueve la probabilidad de que sea basura, y el filtro combina las palabras con Bayes suponiendo que son independientes dado el tipo de mensaje. Esa suposición, casi nunca cierta del todo, da nombre a los clasificadores **bayesianos ingenuos** (*naive Bayes*). La estadística bayesiana completa está en [Estadística bayesiana](https://aaramirez.github.io/mate-estadistica-bayesiana/temario.html).

## Variables aleatorias y la linealidad de la esperanza

El vagón de la Línea 1 tiene $n$ asientos numerados, y cada uno de los $n$ pasajeros tiene un boleto con su número. Un día los pasajeros se sientan donde caen, al azar: cada una de las $n!$ formas de repartirlos es igual de probable. ¿Cuántos pasajeros terminan, en promedio, en su propio asiento? Parece que la respuesta debería depender de $n$. No depende: es 1, con 4 asientos o con 400.

**Definición 14.5** (variable aleatoria y esperanza). Una **variable aleatoria** (*random variable*) sobre un espacio finito $\Omega$ es una función $X: \Omega \to \mathbb{R}$. Su **esperanza** (*expected value*) es el promedio ponderado

$$
\mathbb{E}[X] = \sum_{\omega \in \Omega} X(\omega)\, p(\omega) = \sum_{x} x\, P(X = x).
$$

La **variable indicadora** (*indicator variable*) de un evento $A$ vale 1 en $A$ y 0 fuera; su esperanza es $\mathbb{E}[\mathbf{1}_A] = P(A)$.

Las dos fórmulas de la esperanza dan lo mismo: la segunda agrupa los resultados según el valor que toma $X$. La propiedad que hace a la esperanza tan útil es la siguiente.

**Teorema 14.6** (linealidad de la esperanza). Para variables aleatorias $X_1, \dots, X_n$ sobre el mismo espacio y constantes $c_1, \dots, c_n$,

$$
\mathbb{E}\Big[\sum_{i=1}^{n} c_i X_i\Big] = \sum_{i=1}^{n} c_i\, \mathbb{E}[X_i],
$$

**sean o no independientes**.

**Demostración · [Teorema 14.6](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html#teo-linealidad).** Por la definición, reordenando una suma finita:

$$
\mathbb{E}\Big[\sum_i c_i X_i\Big] = \sum_{\omega} \Big(\sum_i c_i X_i(\omega)\Big) p(\omega) = \sum_i c_i \sum_{\omega} X_i(\omega)\, p(\omega) = \sum_i c_i\, \mathbb{E}[X_i].
$$

En ningún paso se usó la independencia: solo que la suma de sumas se puede reordenar.

∎

Con eso, los pasajeros se resuelven en dos líneas. Sea $X$ el número de pasajeros en su asiento y $I_j$ la indicadora de «el pasajero $j$ quedó en el asiento $j$». Entonces $X = I_1 + \dots + I_n$. El pasajero $j$ cae en cada asiento con probabilidad $1/n$, así que $\mathbb{E}[I_j] = 1/n$, y

$$
\mathbb{E}[X] = \sum_{j=1}^{n} \mathbb{E}[I_j] = n \cdot \frac{1}{n} = 1.
$$

Las indicadoras no son independientes: si los primeros $n - 1$ pasajeros están en su asiento, el último también lo está. No importa. Calcular la distribución de $X$ es mucho más difícil: la probabilidad de que nadie quede en su asiento es la de un desarreglo, que el capítulo 3 calculó con inclusión-exclusión y que se acerca a $1/e \approx 0{,}368$.

*Diagrama: **Las 24 maneras de sentar a 4 pasajeros.** Cada fila es una permutación: el número de la casilla es el pasajero sentado en ese asiento, y las casillas verdes son los pasajeros que quedaron en el suyo. A la derecha, cuántas permutaciones tienen 0, 1, 2, 3 o 4 aciertos: 9, 8, 6, 0 y 1. En total hay 24 casillas verdes, una por permutación en promedio: $\mathbb{E}[X] = 24/24 = 1$. Cada columna tiene exactamente 6 verdes: es la cuenta $\mathbb{E}[I_j] = 6/24 = 1/4$.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html#14-diagrama-3))

> **Laboratorio interactivo: Linealidad de la esperanza: cuántos pasajeros se sientan en su puesto si todos eligen al azar**
>
> Mueve el número de asientos y pulsa «Una ronda» para ver una forma de sentarse, con los aciertos en verde. Después pulsa «1.000 rondas»: el histograma cuenta cuántas veces hubo 0, 1, 2, … aciertos, junto a la probabilidad exacta. Compara el promedio con 1 para 3 asientos y para 40. ¿Qué pasa con la barra del 0?
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html#14-lab-2

La linealidad responde muchas preguntas que parecen difíciles. Si se colorea cada barrio de la ciudad de rojo o azul al azar, cada avenida une barrios de distinto color con probabilidad $1/2$, así que el número esperado de avenidas «bicolores» es $14 \cdot 1/2 = 7$, sin mirar cómo están conectados los barrios. Ese cálculo reaparece en la sección 5. El valor esperado de un producto, en cambio, no es el producto de los valores esperados salvo que las variables sean independientes: con $X = Y$ igual a la indicadora de una moneda, $\mathbb{E}[XY] = 1/2$ y $\mathbb{E}[X]\,\mathbb{E}[Y] = 1/4$.

## La paradoja del cumpleaños y las colisiones de *hashing*

¿Cuántas personas tiene que haber en un salón para que sea más probable que no que dos cumplan años el mismo día? Con 365 días posibles, la intuición dice algo como 183. La respuesta es 23. No es una paradoja de verdad, pero sorprende tanto que se llama así.

La clave es contar parejas, no personas. Con 23 personas hay $\binom{23}{2} = 253$ parejas, y cada una coincide con probabilidad $1/365$. Por la linealidad, el número esperado de parejas que coinciden es $253/365 \approx 0{,}69$. Para la probabilidad exacta se cuenta el complemento.

**Teorema 14.7** (cumpleaños). Se eligen $k$ valores al azar, independientes y uniformes, entre $N$ posibles. La probabilidad de que todos sean distintos es

$$
q(k, N) = \prod_{i=0}^{k-1}\left(1 - \frac{i}{N}\right) \le e^{-k(k-1)/(2N)}.
$$

En consecuencia, si $k \ge \tfrac12 + \sqrt{2N \ln 2 + \tfrac14}$, la probabilidad de alguna coincidencia es al menos $1/2$.

**Demostración · [Teorema 14.7](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html#teo-cumple).** Los $k$ valores forman una sucesión de $\Omega = \{1, \dots, N\}^k$, con $N^k$ resultados igual de probables. Las sucesiones sin repetición son $N(N-1)\cdots(N-k+1)$ (capítulo 2), así que

$$
q(k, N) = \frac{N(N-1)\cdots(N-k+1)}{N^k} = \prod_{i=0}^{k-1} \frac{N - i}{N} = \prod_{i=0}^{k-1} \left(1 - \frac{i}{N}\right).
$$

La función $e^{-x}$ es convexa y su recta tangente en $x = 0$ es $1 - x$, así que $1 - x \le e^{-x}$ para todo $x$. Aplicándolo a cada factor,

$$
q(k, N) \le \prod_{i=0}^{k-1} e^{-i/N} = e^{-\sum_{i} i/N} = e^{-k(k-1)/(2N)}.
$$

Esa cota es $\le 1/2$ cuando $k(k-1) \ge 2N \ln 2$, y la desigualdad de segundo grado se cumple para $k \ge \tfrac12 + \sqrt{2N\ln 2 + \tfrac14}$.

∎

Con $N = 365$, la cota pide $k \ge 23{,}0$ y la cuenta exacta da $1 - q(23, 365) \approx 0{,}507$. Con 57 personas la probabilidad pasa del 99 %. La regla general es que las coincidencias aparecen alrededor de $\sqrt{N}$ elecciones, no de $N$: aproximadamente $1{,}18\sqrt{N}$ para la mitad. Para las placas de Ciudad Ejemplo, $N = 17.576.000$ y basta asignar al azar **4.937** placas para que la probabilidad de repetir una pase del 50 %. Por eso la oficina no asigna al azar sin más: lleva un registro de las emitidas.

*Diagrama: **La curva del cumpleaños.** Probabilidad de al menos una coincidencia entre $k$ personas con 365 días posibles, para $k$ de 1 a 60. La curva morada es la exacta, $1 - q(k, 365)$; la punteada ámbar es la aproximación $1 - e^{-k(k-1)/730}$, casi encima. La línea horizontal marca el 50 % y la vertical, $k = 23$. Abajo, la misma regla de la raíz cuadrada para las placas y para funciones de dispersión de 32 y de 128 bits.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html#14-diagrama-4))

> **Laboratorio interactivo: La paradoja del cumpleaños: mueve el número de personas y compara la fórmula con mil simulaciones**
>
> Elige el número de valores posibles (365 días, los 1.000 finales de una placa o un *hash* de 16 bits) y mueve $k$. La curva es la probabilidad exacta de alguna coincidencia; el punto, tu $k$. Pulsa «Simular 1.000 grupos» para sortear de verdad y ver la proporción con coincidencia sobre la curva. ¿Dónde cruza la curva el 50 %, y cuánto es eso comparado con $\sqrt{N}$?
>
> Se usa en la página: https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html#14-lab-1

La misma cuenta gobierna las **funciones de dispersión** (*hash functions*), que convierten un dato en un número de tamaño fijo. Una **tabla de dispersión** (*hash table*) con $m$ casillas y $n$ claves tiene, por la linealidad, $\binom{n}{2}/m$ pares en colisión esperados; los diccionarios de Python, los `HashMap` de Java y los índices de las bases de datos se dimensionan con esta cuenta y resuelven las colisiones que igual ocurren. En criptografía, el cumpleaños fija la seguridad: una función de dispersión de $b$ bits tiene colisiones tras unas $2^{b/2}$ pruebas, y por eso se usan salidas de 256 bits, que exigen unas $2^{128}$. Un identificador UUID versión 4 tiene 122 bits al azar: harían falta unos $2{,}7 \cdot 10^{18}$ para que la probabilidad de repetir uno llegara a la mitad.

### Práctica (en la terminal): El cumpleaños, las placas y una colisión de 32 bits

Vas a calcular la probabilidad exacta del cumpleaños, comprobarla con una simulación y encontrar una colisión real en una función de dispersión recortada a 32 bits. Solo usa la biblioteca estándar de Python. Entra a `discretas` y activa el entorno:

```
# Windows
cd $HOME\discretas
.venv\Scripts\activate

# macOS y Linux
cd ~/discretas
source .venv/bin/activate
```

1. Guarda este programa como `cumple.py`:

```
"""Paradoja del cumpleanos: formula exacta, simulacion y una colision de 32 bits con SHA-256."""
import hashlib
import math
import random

def p_coincidencia(k, N):
    return 1 - math.prod(1 - i / N for i in range(k))

def primer_k(N, objetivo=0.5):
    k = 1
    while p_coincidencia(k, N) < objetivo:
        k += 1
    return k

rng = random.Random(2026)
for k in (10, 23, 30, 57):
    sim = sum(len(set(rng.randrange(365) for _ in range(k))) < k for _ in range(10_000)) / 10_000
    print(f"k = {k:2d}: exacta {p_coincidencia(k, 365):.3f}  simulada {sim:.3f}")

placas = 26**3 * 10**3
print(f"Placas al azar para 50 % de repetir una: {primer_k(placas):,}  (1,18*raiz(N) = {1.1774 * math.sqrt(placas):,.0f})")

vistos = {}
for i in range(10**7):
    h = hashlib.sha256(f"placa-{i}".encode()).digest()[:4]
    if h in vistos:
        print(f"Colision de 32 bits tras {i + 1:,} entradas: {vistos[h]!r} y {'placa-' + str(i)!r} -> {h.hex()}")
        break
    vistos[h] = f"placa-{i}"
print(f"Prediccion: alrededor de {1.1774 * 2**16:,.0f} entradas para 50 %")
```

2. Córrelo (tarda unos segundos):

```
# Windows
python cumple.py

# macOS y Linux
python3 cumple.py
```

**Qué observar:** las columnas exacta y simulada difieren en menos de un centésimo; las exactas son 0,117, 0,507, 0,706 y 0,990. Para las placas sale 4.937, junto a la aproximación 4.936. Después, el programa calcula SHA-256 de «placa-0», «placa-1», … y se queda con los primeros 4 bytes (32 bits): encuentra dos entradas distintas con los mismos 32 bits tras unas decenas de miles de intentos, del orden de las 77.000 que predice el teorema, y no de los 4.300 millones de valores posibles. El número exacto depende de las entradas; con el SHA-256 completo, de 256 bits, no encontrarías ninguna aunque probaras durante siglos.

## El método probabilístico de Erdős: demostrar que algo existe sin construirlo

La linealidad tiene un corolario modesto con consecuencias enormes: una variable aleatoria no puede estar siempre por debajo de su promedio. Si $\mathbb{E}[X] \ge t$, algún resultado $\omega$ cumple $X(\omega) \ge t$; si todos fueran menores, el promedio también lo sería. Del mismo modo, si $\mathbb{E}[X] < 1$ y $X$ toma valores naturales, algún resultado cumple $X(\omega) = 0$. Eso permite demostrar que un objeto existe calculando un promedio, sin dar el objeto. La técnica se llama **método probabilístico** (*probabilistic method*), y Paul Erdős la convirtió en una herramienta central de la combinatoria.

> **Imagínalo así.** Si el promedio de notas de un curso es 15, alguien sacó 15 o más. No sabes quién, pero sabes que existe. El método probabilístico inventa un «curso» de objetos al azar, calcula el promedio de lo que te interesa y concluye que algún objeto llega a ese promedio.

El primer ejemplo es la ciudad. Se quiere dividir los ocho barrios en dos zonas de mantenimiento de modo que muchas avenidas crucen de una zona a la otra (por ejemplo, para que cada cuadrilla tenga trabajo en la frontera). Un **corte** (*cut*) de un grafo es una partición de sus vértices en dos lados, y su tamaño es el número de aristas entre los lados.

**Teorema 14.8** (corte grande). Todo grafo con $m$ aristas tiene un corte de tamaño al menos $m/2$.

**Demostración · [Teorema 14.8](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html#teo-corte).** Se asigna cada vértice a un lado al azar, con probabilidad $1/2$, independientemente. Para cada arista $uv$, la indicadora $I_{uv}$ de «$u$ y $v$ quedaron en lados distintos» tiene esperanza $1/2$: de las cuatro combinaciones de lados de $u$ y $v$, dos los separan. El tamaño del corte es $X = \sum_{uv} I_{uv}$, y por linealidad $\mathbb{E}[X] = m/2$. Por lo tanto, algún corte tiene $X \ge m/2$.

∎

Con las 14 avenidas, el teorema garantiza una partición que corta al menos 7. La mejor corta 10: por ejemplo, Puerto, El Prado y San Rafael de un lado y los otros cinco barrios del otro. Encontrar el corte máximo en general es NP-difícil, pero el argumento dice dónde buscar, y una versión sin azar del mismo razonamiento, que pone cada vértice del lado que corta más aristas con los ya colocados, siempre logra $m/2$.

*Diagrama: **Un corte de 10 avenidas en Ciudad Ejemplo.** Los ocho barrios con sus 14 avenidas. Puerto, El Prado y San Rafael (ámbar) forman una zona y los otros cinco (azul) la otra. Las 10 avenidas que cruzan de una zona a otra están en trazo grueso verde; las 4 que quedan dentro de una zona, en gris. Un reparto al azar corta 7 en promedio; el teorema asegura que existe uno con al menos 7, y este, que corta 10, es el mejor posible.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html#14-diagrama-5))

El segundo ejemplo es el que hizo famosa la técnica. El capítulo 3 mostró que entre seis personas siempre hay tres que se conocen todas o tres que no se conocen ninguna: el **número de Ramsey** $R(3, 3)$ es 6. En general, $R(k, k)$ es el menor $n$ tal que toda coloración de las aristas de $K_n$ con dos colores tiene un $K_k$ de un solo color. Para probar que $R(k, k) > n$ hay que mostrar una coloración de $K_n$ sin $K_k$ monocromático. Para $k$ grande nadie sabe construirlas, pero Erdős probó en 1947 que existen.

**Teorema 14.9** (Erdős, 1947). Para todo $k \ge 3$, $R(k, k) > \lfloor 2^{k/2} \rfloor$.

**Demostración · [Teorema 14.9](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html#teo-erdos).** Sea $n = \lfloor 2^{k/2} \rfloor$. Se colorea cada arista de $K_n$ de rojo o azul al azar, con probabilidad $1/2$ e independientemente. Para cada conjunto $S$ de $k$ vértices, sus $\binom{k}{2}$ aristas son todas rojas con probabilidad $2^{-\binom{k}{2}}$ y todas azules con la misma probabilidad, así que $P(S \text{ monocromático}) = 2^{1 - \binom{k}{2}}$. Sea $X$ el número de conjuntos monocromáticos; por linealidad,

$$
\mathbb{E}[X] = \binom{n}{k}\, 2^{1 - \binom{k}{2}}.
$$

Acotamos: $\binom{n}{k} \le \frac{n^k}{k!}$ y $n^k \le 2^{k^2/2}$, así que

$$
\mathbb{E}[X] \le \frac{2^{k^2/2}}{k!}\, 2^{1 - k(k-1)/2} = \frac{2^{1 + k/2}}{k!}.
$$

Para $k = 3$ esto vale $2^{2{,}5}/6 \approx 0{,}94 < 1$, y al pasar de $k$ a $k + 1$ el cociente se multiplica por $\sqrt 2/(k+1) < 1$; luego $\mathbb{E}[X] < 1$ para todo $k \ge 3$. Entonces alguna coloración tiene $X = 0$: es una coloración de $K_n$ sin $K_k$ monocromático, y $R(k, k) > n$.

∎

*Diagrama: **El argumento de Erdős en cuatro pasos.** ① Colorear al azar cada arista de $K_n$. ② Contar con indicadoras los conjuntos de $k$ vértices monocromáticos. ③ Calcular por linealidad su número esperado y mostrar que es menor que 1. ④ Concluir que alguna coloración no tiene ninguno. Abajo, lo que se sabe de $R(k, k)$: la cota de Erdős frente a los valores conocidos, $R(3,3) = 6$, $R(4,4) = 18$, y $R(5,5)$ entre 43 y 46.* ([ver el diagrama](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html#14-diagrama-6))

La cota de Erdős sigue siendo, salvo factores menores, la mejor cota inferior conocida, y nadie sabe construir explícitamente coloraciones tan buenas: es el ejemplo clásico de un objeto que se sabe que existe y no se sabe encontrar. Por el lado de arriba, en 2023 Marcelo Campos, Simon Griffiths, Robert Morris y Julian Sahasrabudhe probaron que $R(k, k) \le (4 - \varepsilon)^k$ para un $\varepsilon > 0$ fijo, la primera mejora exponencial en casi noventa años. Y el valor exacto de $R(5, 5)$ sigue abierto.

## Las distribuciones y la estadística a fondo están en Probabilidad y estadística

Este capítulo trabajó sobre espacios finitos y con la esperanza como herramienta de conteo. Muchas preguntas piden más: la **varianza** (*variance*), que mide cuánto se aleja una variable de su esperanza; las **distribuciones** (*distributions*) con nombre propio, como la binomial (cuántos aciertos en $n$ intentos independientes), la geométrica (cuántos intentos hasta el primer acierto) o la de Poisson, a la que se acerca el número de pasajeros en su asiento; las desigualdades de concentración, que dicen que una suma de muchas variables independientes rara vez se aleja de su esperanza, y los espacios infinitos y continuos. Todo eso está en [Probabilidad](https://aaramirez.github.io/mate-probabilidad/temario.html), y los algoritmos que usan el azar (el *quicksort* aleatorio, las pruebas de primalidad, las estructuras de datos probabilísticas) están en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html).

Una advertencia técnica cierra el capítulo. El azar de una computadora es casi siempre un **generador pseudoaleatorio** (*pseudorandom number generator*): una fórmula determinista que, a partir de una semilla, produce números que pasan las pruebas estadísticas. El módulo `random` de Python usa el algoritmo Mersenne Twister, excelente para simular y reproducible con la misma semilla, pero predecible: quien observe suficientes salidas puede reconstruir su estado y anticipar las siguientes. Para claves, contraseñas o sorteos que importan se usa el módulo `secrets`, que toma el azar del sistema operativo. Si la oficina de tránsito sorteara placas con `random`, un vecino con paciencia podría predecir la próxima.

> **En la práctica.** **La linealidad en las pruebas A/B y en los sistemas.** Cuando una tienda en línea prueba dos versiones de una página, mide la esperanza de una suma (compras por visita) y usa la linealidad para combinar días y segmentos sin preocuparse por las dependencias. Los sistemas distribuidos usan el cumpleaños para elegir el tamaño de los identificadores: los UUID, los identificadores de *commit* de Git y las claves de caché tienen tantos bits como para que una colisión sea astronómicamente improbable. Y el método probabilístico tiene versiones algorítmicas: si el promedio de una construcción al azar es bueno, sortear unas pocas veces suele bastar, y el **método de las esperanzas condicionales** (*method of conditional expectations*) convierte el sorteo en un algoritmo determinista, como el del corte de $m/2$ aristas.

## Ejercicios

**Ejercicio 14.1** ★☆☆. Una placa se elige al azar. ¿Qué probabilidad tiene de que sus tres cifras sumen 27? ¿Y de que la primera letra sea una vocal dado que las tres letras son iguales?

**Pista.** Solo 999 suma 27. En la segunda, condicionar a «tres letras iguales» deja 26 tipos de letras igual de probables.

**Solución.** Solo la terminación 999 suma 27: $1/1.000$. Dado que las tres letras son iguales, la letra es una de 26 con igual probabilidad, y 5 son vocales: $5/26$.

**Ejercicio 14.2** ★★☆. Se lanzan $n$ monedas. ¿Cuál es el número esperado de rachas, es decir, de bloques maximales de resultados iguales seguidos? (Por ejemplo, CCSCC tiene 3.)

**Pista.** El número de rachas es 1 más el número de posiciones $i$ con resultado distinto del de la posición $i + 1$.

**Solución.** Para $i = 1, \dots, n - 1$, sea $I_i$ la indicadora de que las monedas $i$ e $i + 1$ difieren, con esperanza $1/2$. Rachas $= 1 + \sum I_i$, y por linealidad la esperanza es $1 + (n - 1)/2 = (n + 1)/2$.

**Ejercicio 14.3** ★★☆. Demuestra que si $A$ y $B$ son independientes, también lo son $A$ y el complemento de $B$.

**Pista.** $P(A) = P(A \cap B) + P(A \cap B^c)$.

**Solución.** $P(A \cap B^c) = P(A) - P(A \cap B) = P(A) - P(A)P(B) = P(A)(1 - P(B)) = P(A)\,P(B^c)$.

**Ejercicio 14.4** ★★★. En un **torneo** de $n$ jugadores, cada par juega una vez y uno de los dos gana. Un **orden hamiltoniano** es un orden $v_1, \dots, v_n$ de los jugadores en el que cada $v_i$ le ganó a $v_{i+1}$. Demuestra que existe un torneo de $n$ jugadores con al menos $n!/2^{n-1}$ órdenes hamiltonianos.

**Pista.** Para cada una de las $n!$ permutaciones, la indicadora de «cada uno le ganó al siguiente» tiene esperanza $2^{-(n-1)}$.

**Solución.** En un torneo al azar, cada partido se decide con probabilidad $1/2$ independientemente. Un orden fijo exige $n - 1$ resultados concretos, con probabilidad $2^{-(n-1)}$. Por linealidad, el número esperado de órdenes que funcionan es $n!/2^{n-1}$, y por lo tanto algún torneo tiene al menos esa cantidad. (Szele lo probó en 1943, en uno de los primeros usos del método probabilístico.)

## La idea clave

Sobre un conjunto finito, la probabilidad es contar con pesos: casos favorables sobre casos posibles cuando todo es igual de probable. Saber algo restringe el espacio (probabilidad condicional), y Bayes invierte la condicional sin olvidar la proporción de partida. Una variable aleatoria es una función sobre los resultados y su esperanza, un promedio; la linealidad deja sumar esperanzas aunque las variables dependan entre sí, y con indicadoras resuelve los pasajeros, el cumpleaños y las colisiones de dispersión, que aparecen cerca de $\sqrt N$ y no de $N$. Como algún resultado alcanza el promedio, un promedio favorable demuestra que un objeto existe: es el método probabilístico de Erdős. La esperanza de una suma es la suma de las esperanzas, aunque las variables dependan entre sí.

## Pruébate

### Pruébate

- **¿Qué probabilidad tiene una placa al azar de terminar en un número par?**
  Respuesta: 1/2: la última cifra es una de 10 igual de probables, y 5 son pares.
- **¿Son independientes «la primera letra es A» y «la última cifra es 7» en una placa al azar?**
  Respuesta: Sí: cada combinación de primera letra y última cifra aparece en el mismo número de placas, así que P(ambos) = (1/26)(1/10).
- **Si el sensor de los semáforos diera falsas alarmas solo el 1 % de las veces, ¿qué probabilidad tendría una alarma de ser real?**
  Respuesta: 0,019 / (0,019 + 0,0098) ≈ 0,66: la tasa de falsas alarmas importa tanto como la de aciertos.
- **¿Por qué el número esperado de pasajeros en su asiento es 1 aunque las indicadoras no sean independientes?**
  Respuesta: Porque la linealidad de la esperanza no necesita independencia: es solo reordenar una suma finita.
- **¿Cuántos pares en colisión se esperan con 1.000 claves en una tabla de 1.000.000 de casillas?**
  Respuesta: C(1.000, 2)/10⁶ = 499.500/10⁶ ≈ 0,5.
- **¿Qué asegura el teorema del corte en un grafo con 14 aristas, y cuánto vale el mejor corte de Ciudad Ejemplo?**
  Respuesta: Que existe un corte con al menos 7 aristas; el mejor de la ciudad corta 10.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la desigualdad de Chebyshev y qué dice sobre cuánto se aleja una variable de su esperanza?
   Pista: busca «Chebyshev inequality variance».
2. ¿Qué es el lema local de Lovász y cómo mejora el método probabilístico cuando los eventos malos son casi independientes?
   Pista: busca «Lovász local lemma Erdős 1975».
3. ¿Qué es un filtro de Bloom y cómo usa varias funciones de dispersión para responder «quizás está» o «seguro que no»?
   Pista: busca «Bloom filter false positive rate».
4. ¿Cómo se reconstruye el estado del Mersenne Twister a partir de 624 salidas?
   Pista: busca «Mersenne Twister untemper state recovery 624».
5. ¿Qué es el problema del coleccionista de cupones y cuántas compras se esperan para completar un álbum?
   Pista: busca «coupon collector problem harmonic number».

## Para saber más

### Para saber más

- [Probabilistic method (Wikipedia)](https://en.wikipedia.org/wiki/Probabilistic_method) · el método probabilístico, con la cota de Erdős (1947) para los números de Ramsey y la referencia a su artículo, en inglés
- [A Plan for Spam](https://www.paulgraham.com/spam.html) · el ensayo de Paul Graham (2002) sobre el filtro bayesiano, en inglés
- [Mathematics for Computer Science](https://courses.csail.mit.edu/6.042/spring18/mcs.pdf) · el libro libre de Lehman, Leighton y Meyer (MIT), parte de probabilidad, en inglés
- [Módulo secrets de Python](https://docs.python.org/3/library/secrets.html) · por qué no usar random para claves y sorteos, en inglés
