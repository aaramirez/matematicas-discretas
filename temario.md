---
titulo: "Tabla de contenido"
curso: "Matemáticas discretas"
url: https://aaramirez.github.io/matematicas-discretas/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
