---
titulo: "Probabilidad discreta"
curso: "Matemáticas discretas"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
