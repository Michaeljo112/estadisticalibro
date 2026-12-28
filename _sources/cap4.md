---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.19.1
kernelspec:
  display_name: estadistica
  language: python
  name: python3
---

# Probabilidad

Recordemos el caso de análisis de los hogares del capítulo anterior, estos pueden conformarse por 1 hasta 34 miembros.

Como ejercicio intelectual, supongamos que usted hubiese podido observar la conformación de todos los hogares. Imagínese un observador omnipresente que puede viajar al pasado y presenciar la evolución de la formación de los hogares. Usted, sin embargo, no tiene el poder de saber el resultado, solo puede presenciar y tomar apuntes. También suponga que el viaje le borra la memoria y usted no sabe cuántos hogares de un tamaño determinado existirán en el 2022 de Ecuador. Entonces, antes de que se constituyan los hogares, usted hará un experimento.

## Experimento

En el contexto de la probabilidad, un **experimento** es un proceso, situación o acción cuyo resultado no conocemos con certeza antes de realizarlo. 

Usted debería esperar, como ese observador, a que se conformen los hogares y luego censar a los pobladores para conocer la distribución del tamaño de los hogares.

Como vimos en el capítulo anterior, las frecuencias relativas de los datos nos ayudan a estimar probabilidades. Profundicemos esa idea.

Los experimentos serían, en diversos contextos, los procesos que generan los resultados. En nuestro ejercicio, nosotros no emparejamos a las personas. Esperamos y observamos. El proceso es la demografía. También podemos pensar en el experimento como la situación: la conformación de hogares. Aquí no hay acción, pero en otras situaciones como lanzar una moneda sí.

El experimento es el proceso generador de resultados. En esa línea de sentido, si queremos contar los puntos de las caras de dos dados, hacemos un experimento al lanzarlos al aire. Si empezamos a mirar con atención el precio de un activo en el mercado de valores, también estamos haciendo un experimento. Si medimos la temperatura del ambiente, hacemos un experimento. Existen varias situaciones de interés en las que hacemos experimentos, ya sean mentales, como en nuestro ejemplo del observador omnipresente, o físicos: como al medir la temperatura. Eso sí, **cuando no podemos saber con certeza el resultado**.

Una moneda tiene dos resultados posibles por lanzamiento. Al lanzar dos dados distinguibles, un resultado es un par, por ejemplo $(3,5)$; la suma $8$ es una característica de ese par. El precio de un activo y la temperatura, en cambio, pueden tomar valores dentro de un rango. El conjunto de resultados posibles de cada experimento será nuestro espacio muestral.

## Espacio muestral

El **espacio muestral** es el conjunto de todos los resultados posibles de un experimento. Si lanzamos dos dados distinguibles, podemos tomar $S=\{(i,j):i,j\in\{1,\ldots,6\}\}$: contiene 36 pares. Si solo anotamos la suma, los valores que veremos serán $2,\ldots,12$, pero distintas parejas pueden producir la misma suma. Esta distinción importará cuando contemos casos favorables.

## Azar y procesos estocásticos

Un fenómeno **aleatorio** tiene resultados que no conocemos con certeza antes de observarlos. Si seguimos una sucesión de resultados a lo largo del tiempo, como el precio diario de un activo, hablamos de un **proceso estocástico**. Un solo lanzamiento de dados ya es un experimento aleatorio, aunque no necesitemos llamarlo proceso.

Cuando no podemos asegurar con certeza, pensamos en posibilidades. Como señalaron {cite:t}`grimmett_probability_2020`:

> Muchas afirmaciones cotidianas tienen la forma: “la posibilidad —o probabilidad— de que ocurra A es p”, donde A es algún evento, como “que mañana brille el sol” o “que Cambridge gane la regata Boat Race”, y p es un número o adjetivo que describe una cantidad, como “un octavo”, “baja”, etc.

La teoría de la probabilidad nos da un lenguaje preciso para cuantificar esas posibilidades.

## Evento

Un evento es un subconjunto del espacio muestral: reúne los resultados que cumplen una condición. Por ejemplo, al lanzar dos dados la suma puede ser de 2 a 12. Representemos los 36 pares posibles en una tabla: en las filas listemos los puntos de un dado y en las columnas los del otro. Cada celda muestra la suma correspondiente al par de esa fila y esa columna.

| + | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| **1** | 2 | 3 | 4 | 5 | 6 | 7 |
| **2** | 3 | 4 | 5 | 6 | 7 | 8 |
| **3** | 4 | 5 | 6 | 7 | 8 | 9 |
| **4** | 5 | 6 | 7 | 8 | 9 | 10 |
| **5** | 6 | 7 | 8 | 9 | 10 | 11 |
| **6** | 7 | 8 | 9 | 10 | 11 | 12 |

Un evento $A$, digamos, puede ser que la suma sea par: $A=\{(i,j)\in S:i+j\text{ es par}\}$. Los números $\{2,4,6,8,10,12\}$ son las sumas que lo satisfacen; el evento contiene los **pares de dados** que producen esas sumas.

Al lanzar los dados observamos un solo par, digamos $(3,5)$. Su suma es $8$ y el evento «suma par» ocurrió porque $(3,5)\in A$. Podríamos diseñar otro experimento que solo registre la suma; en ese caso, el espacio muestral sería $\{2,\ldots,12\}$, pero sus once valores **no** serían igualmente probables.

## Conjuntos y definiciones formales

Empecemos a expresar estos conceptos de forma económica, es decir, sin tener que repetir largas oraciones:

> **Espacio muestral**: conjunto $S$ de todos los resultados posibles generados con el experimento. <br>
> **Evento**: $A \subseteq S$. Note que escribimos $\subseteq$ ya que $A$ puede ser igual a $S$.

Construimos definiciones justamente, entre otros propósitos, para no repetir un párrafo completo cada vez que tengamos que trabajar sobre una situación en la que tengamos que estimar la posibilidad de ocurrencia de un evento. Es fácil emplear símbolos para comunicarnos con otros, además, sin los problemas del idioma, la mala comunicación de ambos, o otras minucias. Y también ser precisos. Las matemáticas son un lenguaje para la precisión.

Partiendo de estas definiciones, queremos cuantificar la posibilidad de ocurrencia de un evento. En el {ref}`capítulo 2 <la-frecuencia-como-probabilidad>` dividimos la cantidad de hogares de un tamaño para la cantidad total de hogares observados. Esa fracción es la probabilidad **si escogemos un hogar uniformemente entre los censados**; también es una frecuencia relativa que podemos usar como estimación para otra población, con las debidas precauciones. Los eventos pueden ser «el hogar escogido tiene *i* miembros», para $i\in\{1,2,\ldots,34\}$.

También podíamos escribir, deseando ocupar menos espacio ($:=$ es definir):

$A_i := \text{el hogar sea de } i \text{ miembros}, \forall i \in \{1, 2, 3, ..., 34\}$
o

$A_i := \text{el hogar sea de } i \text{ miembros}, \forall i = 1, 2, 3, ..., 34$.

Escribir $A_i$ nos permite definir un evento para cada cantidad de miembros, e identificar al evento.

Quiero que se dé cuenta de que el uso de símbolos matemáticos nos permite ser precisos y breves.

Continuemos.

Si el espacio muestral $S$ es el conjunto finito de hogares censados y **cada hogar tiene la misma probabilidad de ser elegido**, podemos calcular la probabilidad contando hogares. Para un evento $E$, contamos los hogares que cumplen la condición y dividimos para el total de hogares de $S$.

Ese conteo se puede expresar matemáticamente (con símbolos, precisión y brevedad) con una función $n(\cdot)$, donde $\cdot$ es cualquier evento. Así, con un conjunto $C$, $n(C)$ es la cantidad de elementos del conjunto $C$.

Sean $E$ el evento de interés y $S$ el espacio muestral de esta selección uniforme. Usaremos $P(E)$ para la probabilidad de $E$. Entonces:

$$
P(E) = \frac{n(E)}{n(S)}\qquad\text{si los resultados de }S\text{ son equiprobables}.
$$

La fórmula de conteo no define toda probabilidad posible. Si los resultados no tienen igual peso, necesitamos sumar sus probabilidades en vez de dividir dos conteos. Más adelante formalizaremos las reglas que debe cumplir $P$.

(Me reservo el derecho de ser redundante o poco ahorrativo de palabras en aras de que usted, estudiante, entienda sin duda razonable cada definición y objeto matemático).

Es importante subrayar que $n(\cdot)$ y $P(\cdot)$ son funciones: a cada evento le asignan, respectivamente, un conteo y una probabilidad. En el siguiente capítulo construiremos esa idea paso a paso.

Por ahora, usemos esta selección uniforme para practicar con divisiones y eventos.

Hagamos un par de cálculos. Ahora el experimento será escoger **una persona censada** al azar, con igual probabilidad para cada registro. Definamos $M := \text{la persona está registrada como mujer}$. El espacio muestral $S$ es el conjunto de personas de la tabla censal, no el de hogares que acabamos de usar.

Estimemos la probabilidad con Python.

```{code-cell} ipython3
:tags: [hide-input]
import pandas as pd
import pyarrow

url = "https://github.com/Michaeljo112/estadisticalibro/releases/download/popec22/popec22.parquet"

df = pd.read_parquet(url, engine='pyarrow')
```

```{code-cell}
# 1: Hombre
# 2: Mujer

df.groupby("P02").size().reset_index(name="n")
```
En estos registros hay 8.686.463 personas codificadas como mujeres; entonces, $n(M)=8.686.463$. Definamos $H := \text{la persona está registrada como hombre}$. Las dos categorías presentes en esta columna suman $n(S)=16.938.986=n(M)+n(H)=8.686.463+8.252.523$. De modo que

$$
P(M) = \frac{n(M)}{n(S)} = \frac{8.686.463}{16.938.986} \approx 0.512809 \approx 51.28\%
$$ 

## Eventos conjuntos

Ahora consideremos la distribución por edad de hombres y mujeres.

```{code-cell}
df["sexo"] = df["P02"].map({
    1: "Hombre",
    2: "Mujer"
})

tabla = pd.crosstab(df["P03"], df["sexo"], margins=True)
tabla
```

En la tabla de arriba podemos ver cuántas mujeres y hombres de determinada edad hay. Como puede ver, tenemos personas que alcanzan hasta los 120 años; cosa que es muy extraña, pero así constan los registros. Para poder resumir estos datos, usemos rangos de edad de 10 años, y asignemos cada rango en orden de edad de menor a mayor a los números 1, 2, 3, etc.

```{code-cell} ipython3
bins   = list(range(0, 111, 10)) + [121]
labels = [f'{i}-{i+9}' for i in range(0, 110, 10)] + ['110-120']

df['rango_edad'] = pd.cut(df['P03'], bins=bins, labels=labels, right=False)
cod_rango = {label: j+1 for j, label in enumerate(labels)}
df['cod_rango'] = df['rango_edad'].map(cod_rango)

tabla_rangos = pd.crosstab(df['rango_edad'], df['sexo'], margins=True)
tabla_rangos = tabla_rangos.assign(
    cod_rango=tabla_rangos.index.map(cod_rango)
)

tabla_rangos
```

La tabla anterior resume cuántas mujeres y hombres hay en cada rango de edad, y asigna a cada rango un código numérico. Definamos $Y_j := \text{la persona está en el rango de edad }j$. Por ejemplo, $Y_2$ reúne las edades de 10 a 19 años; incluye a quienes tienen 15, pero no significa «tener exactamente 15». Podemos combinarlo con $M$ para preguntar por las personas registradas como mujeres dentro de ese rango. Pensemos en ello de forma gráfica:

```{code-cell} ipython3
:tags: [hide-input]

import matplotlib.pyplot as plt
import matplotlib.patches as mpatches
import numpy as np

fig, ax = plt.subplots(figsize=(9, 8))
ax.axis('off')

col_w = 3.0
row_h = 0.45
x_h = 1.5
x_m = x_h + col_w
y0 = 0.5
total_h = 12 * row_h

palette = plt.cm.tab20(np.linspace(0, 1, 12))

for j in range(12):
    y = y0 + j * row_h
    color = palette[j]
    ax.add_patch(mpatches.Rectangle((x_h, y), 2 * col_w, row_h,
                                     color=color, alpha=0.45, zorder=1))
    ax.text(x_h - 0.15, y + row_h / 2, f'$Y_{{{j+1}}}$', ha='right', va='center', fontsize=9)

ax.add_patch(mpatches.Rectangle((x_h, y0), col_w, total_h, fill=False, ec='#013440', lw=2.5, zorder=3))
ax.add_patch(mpatches.Rectangle((x_m, y0), col_w, total_h, fill=False, ec='#593954', lw=2.5, zorder=3))

ax.text(x_h + col_w / 2, y0 + total_h + 0.25, 'Hombres ($H$)', ha='center', fontsize=13, fontweight='bold', color='#013440')
ax.text(x_m + col_w / 2, y0 + total_h + 0.25, 'Mujeres ($M$)', ha='center', fontsize=13, fontweight='bold', color='#593954')

ax.set_xlim(0, x_m + col_w + 1)
ax.set_ylim(0, y0 + total_h + 1)
ax.set_title('Cada rango $Y_j$ atraviesa $H$ y $M$', fontsize=13, pad=10)
plt.tight_layout()
plt.show()
```

Como puede mirar, la población está compuesta por 2 sexos que se representan por dos recuadros H y M, y rangos de edad que se intersectan con ellos.

El evento «estar registrada como mujer y tener entre 10 y 19 años» es la intersección de $M$ y $Y_2$. Llamémoslo $Z_2=M\cap Y_2$. En general, $Z_i=M\cap Y_i$ reúne a las mujeres del rango $i$.

Entonces, la probabilidad de seleccionar una mujer del rango 10–19 años es:

$$
P(Z_2) = n(Z_2)/n(S) = n(M \cap Y_2)/n(S)
$$

## Disjunciones

Cuando dos eventos no se intersectan se los considera disjuntos o mutuamente excluyentes.

Si quisiera calcular la probabilidad de que la misma persona esté registrada a la vez en ambas categorías, tendría que calcular:

$$
P(H \cap M) = P(\emptyset)=0
$$

ya que $H$ y $M$ no tienen elementos en común en esta codificación. Para una persona censada, «$H$ **o** $M$» es otro evento: su unión $H\cup M$, que aquí coincide con $S$.

Como no se repite ninguna persona entre ambas categorías, podemos sumar los casos favorables: $n(H\cup M)=n(H)+n(M)$. Al dividir para $n(S)$ obtenemos $P(H\cup M)=P(H)+P(M)=1$. En general, si dos eventos se superponen, esa suma contaría dos veces la intersección; por ello usamos

$$
P(A\cup B)=P(A)+P(B)-P(A\cap B).
$$

Cuando $A$ y $B$ son disjuntos, $P(A\cap B)=0$ y recuperamos la suma sencilla.

### $ \emptyset $

$\emptyset$ es el conjunto vacío y no tiene ningún elemento
($n( \emptyset ) $ = 0). Le parecerá intuitivo que la probabilidad de algo que no tiene elementos sea 0. Esa intuición puede ser una restricción que imponemos. Efectivamente, los matemáticos imponen restricciones a sus cuerpos teóricos. Restrinjamos, entonces, que $P(\emptyset) = 0$.

### $ S $

Por otra parte, pensemos en $P(S)$ (recuerde que $S$ es todo el espacio muestral). En la selección uniforme de $N$ registros, $P(S)=n(S)/n(S)=N/N=1$. Esto significa que **alguno** de los resultados posibles ocurrirá, no que ocurrirán todos a la vez. La regla $P(S)=1$ también vale fuera del caso uniforme.

## Filtros, condicionalidad

Por otra parte, segmentemos por rangos de edad a las mujeres. El evento $M := \text{ser mujer}$ está compuesto por grupos de edad. Con esta segmentación, dividamos la cantidad de mujeres en cada rango de edad $k = 1, 2, 3, .., 12$ para el total de mujeres.

```{code-cell}
n_mujeres = tabla_rangos.loc[tabla_rangos.index != "All", "Mujer"]

pd.DataFrame({
    "n_mujeres": n_mujeres,
    "porcentaje": n_mujeres / tabla_rangos.loc["All", "Mujer"] * 100
})
```
Si el evento es $A_k := \text{tener una edad dentro del rango } k \text{ y ser mujer}$, en la tabla anterior calculamos $n(A_k)/n(M)$. Ahora, consideremos esa división y reescribámosla:

$$
\frac{n(A_k)}{n(M)}
=\frac{n(A_k)/n(S)}{n(M)/n(S)}
=\frac{P(A_k)}{P(M)}.
$$

$A_k$ puede ser reescrito como $A_k := \text{tener una edad en el rango k } y \text{ ser mujer}:= Y_k \cap M$, de modo que, teniendo en cuenta la expresión de arriba:

$$
\frac{P(A_k)}{P(M)} = \frac{P(Y_k \cap M)}{P(M)} 
$$

Lo que estamos calculando es el peso del rango de edad $k$ dentro del subconjunto de mujeres. Esto es calcular la probabilidad de estar en el rango de edad $k$ **dado que la persona es mujer**. A este ejercicio se lo denomina **probabilidad condicional**: la probabilidad de $Y_k$ dado $M$, y lo escribimos así:

$$
P(Y_k \mid M) = \frac{P(Y_k \cap M)}{P(M)}
$$

En general, dados dos eventos $A$ y $B$ del mismo espacio muestral:

$$
P(A \mid B) = \frac{P(A \cap B)}{P(B)}
$$

Claro, siempre $P(B) > 0$.

Este enfoque de segmentación es muy importante, estudiante, así que será mejor que lo repase hasta que quede claro. Tómese el tiempo que necesite, pero no avance hasta que esté claro.

## Composición de ocurrencias: combinación de espacios muestrales

### Ocurrencias temporales

Hasta aquí escogimos una persona de un censo. ¿Qué cambia si observamos varios resultados en orden? Pensemos en cuatro lanzamientos de una moneda. En cada lanzamiento anotamos cara ($C$) o sello ($S$): el primero tiene dos posibilidades y, desde cada una de ellas, el segundo abre otras dos. El árbol muestra las bifurcaciones.

![Árbol de bifurcación de cuatro lanzamientos de una moneda](imagenes/arbol_lanzamientos_moneda.svg)

Una rama completa es una **secuencia**, por ejemplo $(C,S,C,S)$. Si anotamos las cuatro posiciones, el espacio muestral conjunto es $\{C,S\}^4$ y tiene $2^4=16$ secuencias. El orden importa: $(C,S,C,S)$ y $(S,C,C,S)$ son resultados diferentes. Contar secuencias no nos dice todavía si todas tienen la misma probabilidad; para una moneda equilibrada lanzada de manera independiente, sí la tendrían.

Con un dado ocurre lo mismo, aunque cada bifurcación tiene seis caminos. Este árbol compacto ilustra tres lanzamientos; para el cálculo que sigue nos quedaremos con los dos primeros.

![Árbol compacto de tres lanzamientos de un dado](imagenes/arbol_lanzamientos_dado_3.svg)

Llamemos $S_1=S_2=\{1,2,3,4,5,6\}$ a los resultados posibles del primer y del segundo lanzamiento. Si nos interesan ambos, el espacio conjunto es $S_1\times S_2$: sus resultados son pares ordenados $(r_1,r_2)$. Hay $6\cdot6=36$ pares posibles.

Queremos que el primer dado muestre un número primo y que el segundo muestre uno mayor que uno. En el primer lanzamiento sirven $G=\{2,3,5\}$, con $g=3$ opciones; en el segundo, $I=\{2,3,4,5,6\}$, con $n(I)=5$. La siguiente ilustración reúne los pares favorables.

![Combinaciones de un número primo en el primer lanzamiento y un número mayor que 1 en el segundo](imagenes/diagrama_dado_primo_mayor_1.svg)

Por cada uno de los tres valores de $G$ hay cinco valores de $I$. El evento conjunto es $G\times I$ y contiene $3\cdot5=15$ pares. **Si** lanzamos dos dados justos e independientes, los 36 pares tienen la misma probabilidad, así que

$$
P(\text{primo primero y mayor que uno después})
=\frac{15}{36}=\frac{3}{6}\frac{5}{6}=\frac{5}{12}.
$$

El producto $3\cdot5$ cuenta pares favorables. El producto de probabilidades requiere además que los pares sean equiprobables, como ocurre bajo el supuesto de dados justos e independientes. Si el segundo resultado dependiera del primero, seguiríamos pudiendo escribir pares $(r_1,r_2)$, pero no necesariamente asignaríamos $1/36$ a cada uno.

### Ocurrencias simultáneas

La idea no depende del orden temporal. Imaginemos dos fábricas y una inspección: escogemos una pieza al azar del lote de la fábrica 1 y, por separado, una del lote de la fábrica 2. Denotemos por $S_1$ y $S_2$ los conjuntos de piezas de cada lote, con $n_1$ y $n_2$ piezas. Si $K\subseteq S_1$ contiene las piezas que cumplen la norma y $L\subseteq S_2$ las que la cumplen en el otro lote, escribamos $g=n(K)$ y $f=n(L)$.

El resultado de la inspección es un par de piezas. Hay $n_1n_2$ pares posibles y $gf$ pares en los que **ambas** cumplen la norma. Si las dos elecciones son uniformes e independientes,

$$
P(\text{ambas cumplen})=\frac{gf}{n_1n_2}
=\frac{g}{n_1}\frac{f}{n_2}.
$$

Si las piezas se seleccionaran de una misma caja mezclada, o si la segunda elección dependiera de la primera, habría que describir otro experimento antes de usar esa fracción.

```{note}
Saqué el ejemplo de las fábricas de *TEORÍA DE LAS PROBABILIDADES Y ESTADÍSTICA MATEMÁTICA* de V. E. Gmurman, que leí hace años cuando buscaba una explicación de por qué se multiplicaban probabilidades. Modifiqué el ejemplo para distinguir las dos elecciones y los supuestos que hacen válido el producto.
```

### Un espacio para preguntar por ambos resultados

Tanto los dados como las fábricas producen **un par** cuando consideramos los dos resultados juntos. Podemos llevar los eventos de cada elección al espacio producto $S_1\times S_2$. Allí, «ocurre $K$ en la primera» es $K\times S_2$ y «ocurre $L$ en la segunda» es $S_1\times L$. Su intersección es

$$
(K\times S_2)\cap(S_1\times L)=K\times L.
$$

Así, la probabilidad de «$K$ **y** $L$» sí es la probabilidad de una intersección **en el espacio conjunto**. A veces se abrevia como $P(K,L)$; para evitar dudas, escribiremos los eventos completos cuando cambiemos de espacio. En la selección de una sola persona censada, $H\cap M$ ya estaba definido en su espacio original y era vacío. Son experimentos distintos y por eso sus intersecciones cuentan historias distintas.

## Independencia

La independencia es una propiedad de las probabilidades asignadas a dos eventos del **mismo experimento conjunto**. Si $A$ y $B$ están definidos en ese espacio, decimos que son independientes cuando

$$
P(A\cap B)=P(A)P(B).
$$

Si $P(B)>0$, la misma condición se puede leer como $P(A\mid B)=P(A)$: enterarnos de que ocurrió $B$ no cambia la probabilidad de $A$. En los dados independientes y en las dos elecciones independientes de piezas, esta igualdad se cumple por cómo planteamos el experimento. Tener dos fechas o dos lugares de procedencia, por sí solo, **no garantiza independencia**; hay que justificarla o examinarla.

## Condicionalidad e independencia

Recordemos la regla que construimos al filtrar por un evento $B$ con $P(B)>0$:

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)}.
$$

**Caso 1: categorías excluyentes.** En el censo, $H$ y $M$ son categorías distintas para una misma persona. Como $H\cap M=\emptyset$ y $P(M)>0$, tenemos $P(H\mid M)=0$. Puesto que $P(H)>0$, estos eventos no son independientes.

**Caso 2: dos piezas elegidas por separado.** En el espacio de pares definamos $A=K\times S_2$ y $B=S_1\times L$. Bajo elecciones uniformes e independientes, $P(A\cap B)=P(A)P(B)$; por tanto, $P(A\mid B)=P(A)$, siempre que $P(B)>0$. Saber que la pieza de la segunda fábrica cumple la norma no cambia la probabilidad calculada para la primera.

**Caso 3: edad y sexo registrado.** Los eventos $Y_j$ y $M$ describen a una misma persona. Su intersección reúne a las mujeres del rango $j$, y

$$
P(Y_j\mid M)=\frac{P(Y_j\cap M)}{P(M)}.
$$

Podemos comparar ese valor con $P(Y_j)$. Que dos eventos tengan resultados en común no basta para decir si dependen: serían independientes si $P(Y_j\mid M)=P(Y_j)$; de otro modo, serían dependientes.

| Situación | Intersección | Lectura de $P(A\mid B)$ |
|---|---|---|
| Categorías excluyentes, con $P(A),P(B)>0$ | $P(A\cap B)=0$ | $0$, distinto de $P(A)$ |
| Eventos independientes, con $P(B)>0$ | $P(A\cap B)=P(A)P(B)$ | $P(A)$ |
| Eventos que se intersectan | $P(A\cap B)>0$ | Hay que calcularla y compararla con $P(A)$ |

La exclusión mutua y la independencia son preguntas diferentes. Si dos eventos excluyentes tienen probabilidades positivas, no pueden ser independientes. Dos eventos que se intersectan pueden ser independientes o dependientes.

## Dependencia: cuando un evento cambia la probabilidad de otro

Veamos el contraste entre independencia y dependencia con una urna. Consideremos una urna con 5 bolillas blancas y 3 bolillas negras. En total hay 8 bolillas. Extraemos una bolilla al azar y definimos el evento:

$$
A := \text{extraer una bolilla blanca en la primera extracción}
$$

Como hay 5 bolillas blancas de 8 bolillas en total, la probabilidad de $A$ es:

$$
P(A) = \frac{5}{8}
$$

Ahora devolvemos la bolilla extraída a la urna y repetimos la prueba. Es decir, antes de la segunda extracción la urna vuelve a tener la misma composición inicial: 5 blancas y 3 negras. Definamos:

$$
B := \text{extraer una bolilla blanca en la segunda extracción}
$$

Como la bolilla de la primera extracción fue devuelta, el resultado de la primera extracción no cambia la composición de la urna para la segunda. Por lo tanto:

$$
P(B) = \frac{5}{8}
$$

Además, si sabemos que en la primera extracción ocurrió $A$, la probabilidad de $B$ sigue siendo la misma:

$$
P(B \mid A) = \frac{5}{8} = P(B)
$$

En este caso, $A$ y $B$ son eventos independientes. La ocurrencia del primer evento no modifica la probabilidad del segundo.

La dependencia aparece cuando no devolvemos la bolilla. Si en la primera extracción salió una bolilla blanca y no la regresamos a la urna, para la segunda extracción quedan 4 bolillas blancas y 3 negras; en total, 7 bolillas. Entonces:

$$
P(B \mid A) = \frac{4}{7}
$$

Pero:

$$
P(B) = \frac{5}{8}
$$

Este $5/8$ sigue siendo la probabilidad **antes** de conocer el primer resultado: cualquiera de las ocho bolillas tiene la misma posibilidad de ocupar la segunda posición. En cambio, $4/7$ es la probabilidad **después** de saber que la primera fue blanca. Como:

$$
P(B \mid A) \neq P(B)
$$

decimos que, sin reposición, los eventos son dependientes. El resultado de la primera extracción modifica las condiciones de la segunda extracción.

En el próximo capítulo, **Funciones de probabilidad**, pasaremos de estas preguntas sobre eventos a funciones que asignan probabilidades a los valores de una variable. Volveremos a los tamaños de hogar y después construiremos otras funciones a partir de problemas concretos.


```{admonition} Resumen
:class: important

1. **Experimento**: proceso, situación o acción que genera resultados que no conocemos con certeza antes de observarlos.

2. **Espacio muestral**: conjunto $S$ de todos los resultados posibles. Un **evento** es $A \subseteq S$.

3. **Conteo de probabilidades**: $P(A)=n(A)/n(S)$ cuando $S$ es finito y todos sus resultados son equiprobables. En otros casos, contar no basta.

4. **Resultados conjuntos**: dos experimentos se pueden describir en un espacio de pares $S_1\times S_2$. En ese espacio, «$A$ y $B$» es una intersección. $P(A,B)$ puede abreviar su probabilidad, siempre que quede claro qué significan $A$ y $B$ en el espacio conjunto.

5. **Eventos mutuamente excluyentes**: $A\cap B=\emptyset\Rightarrow P(A\cap B)=0$. Si ambos tienen probabilidad positiva, son dependientes.

6. **Probabilidad condicional** (con $P(B)>0$): $P(A\mid B)=P(A\cap B)/P(B)$, después de definir ambos eventos en un mismo espacio.

7. **Independencia**: $P(A\cap B)=P(A)P(B)$; si $P(B)>0$, equivale a $P(A\mid B)=P(A)$. Separar dos observaciones en tiempo o lugar no garantiza esta propiedad.

8. **Dependencia**: si $P(B)>0$ y $P(A\mid B)\neq P(A)$, conocer $B$ cambia la probabilidad de $A$. La urna sin reposición lo muestra.

```

## Referencias

```{bibliography}
:filter: docname in docnames
```
