---
titulo: "Aritmética modular y congruencias"
curso: "Matemáticas discretas"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/matematicas-discretas/13-congruencias.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
