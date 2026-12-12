---
titulo: "Relaciones de recurrencia"
curso: "Matemáticas discretas"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
