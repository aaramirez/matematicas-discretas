---
titulo: "Órdenes parciales y retículos"
curso: "Matemáticas discretas"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
