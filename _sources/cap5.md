---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.19.1
kernelspec:
  display_name: Python 3
  language: python
  name: python3
---

# Funciones de probabilidad

Suponga que le piden responder una pregunta sencilla: si se escoge un hogar ecuatoriano al azar, ¿qué tamaños podría tener y qué tan probable es cada uno? En el capítulo 2 contamos los hogares de cada tamaño. En el anterior aprendimos a asignar probabilidades a eventos. Ahora necesitamos una **función que describa esa distribución**.

## Antes de seguir: ¿qué es una función?

Analicemos la relación entre progenitores e hijos. Imagine un pequeño árbol genealógico: Ana y Luis son los progenitores biológicos de Lucía y Mateo; Paula y José, los de Elena. Tenemos dos conjuntos: el de progenitores $P=\{\text{Ana},\text{Luis},\text{Paula},\text{José}\}$ y el de hijos $H=\{\text{Lucía},\text{Mateo},\text{Elena}\}$.

Podemos trazar flechas **desde $P$ hacia $H$**. $P$ es entonces el *conjunto de salida* —de donde parten las flechas— o **dominio**; $H$, el *conjunto de llegada* o **codominio**. Ana tiene una flecha hacia Lucía y otra hacia Mateo. Esta relación nos dice quién es progenitor de quién, pero a la entrada «Ana» le corresponden **dos elementos del conjunto de llegada**.

```{figure} imagenes/relacion_progenitores_hijos.svg
:alt: Ana apunta a Lucía y Mateo desde el conjunto de progenitores hacia el conjunto de hijos.
:width: 92%
:align: center

Detalle de la relación de progenitores a hijos: Ana tiene dos destinos.
```

¿Qué pasa si invertimos las flechas? Ahora el conjunto de salida es $H$ y el de llegada es $P$. Lucía tiene una flecha hacia Ana y otra hacia Luis: otra vez, una entrada tiene dos destinos. Cambiar la dirección por sí solo no resuelve el problema.

```{figure} imagenes/relacion_hijos_progenitores.svg
:alt: Lucía apunta a Ana y Luis desde el conjunto de hijos hacia el conjunto de progenitores.
:width: 92%
:align: center

Al invertir las flechas, Lucía también tiene dos destinos.
```

Probemos una pregunta distinta: «¿cuál es la **pareja** de progenitores biológicos de cada hijo?». Tomemos como conjunto de salida $H$ y como conjunto de llegada $B$, cuyos elementos son parejas de progenitores. En nuestro ejemplo, $B=\{(\text{Ana},\text{Luis}),(\text{Paula},\text{José})\}$. La pareja completa cuenta como **un solo elemento de $B$**:

| Entrada en $H$ | Salida en $B$ |
|---|---|
| Lucía | (Ana, Luis) |
| Mateo | (Ana, Luis) |
| Elena | (Paula, José) |

```{figure} imagenes/funcion_hijos_parejas.svg
:alt: Lucía y Mateo apuntan cada uno a la pareja Ana y Luis; Elena apunta a la pareja Paula y José.
:width: 92%
:align: center

Dos hijos pueden llegar a la misma pareja; cada uno tiene exactamente un destino.
```

Hemos supuesto que conocemos los dos progenitores biológicos de cada hijo incluido. Lucía y Mateo llegan a la misma pareja, y eso no causa ningún problema. Lo decisivo es que **a cada elemento del conjunto de salida le corresponda exactamente uno del conjunto de llegada**. Una relación solo indica qué elementos de dos conjuntos están conectados; una **función** es una relación que cumple esa regla.

Ahora sí, la definición matemática. Sean $A$ un conjunto de salida y $B$ un conjunto de llegada. Una **función** $f:A\to B$ asigna a cada elemento $a\in A$ **exactamente un** elemento $b\in B$. Escribimos $f(a)=b$. En símbolos:

$$
\forall a\in A,\quad \exists!\, b\in B\text{ tal que }f(a)=b.
$$

El signo $\forall$ significa «para cada»; $\exists!$ significa «existe uno y solo uno». En nuestro árbol, la función construida va de $H$ a $B$ y $f(\text{Lucía})=(\text{Ana},\text{Luis})$.

Volvamos a la estadística. Una primera función parte del **conjunto de hogares** y llega al conjunto de tamaños posibles: a cada hogar le asigna su número de personas. Una segunda función parte de los **tamaños** y llega a los números entre cero y uno: a cada tamaño, por ejemplo tres, le asigna la proporción de hogares de ese tamaño. Ya construimos esa respuesta con el censo; hoy vamos a escribirla con precisión. Luego veremos funciones para otros problemas: una respuesta de sí o no, varias respuestas de sí o no, llegadas a lo largo del tiempo, una elección dentro de un intervalo y una medición que oscila alrededor de un valor.

## Volver a los hogares: del conteo a una función

Elijamos **un hogar** entre los 2.780.237 hogares incluidos en nuestro análisis del censo de 2022. Llamemos $X$ al número de personas que viven en ese hogar. $X$ es una **variable aleatoria**: una regla que transforma el resultado de elegir un hogar en un número. Antes de elegirlo, no sabemos cuál será ese número. Después, sí.

En el censo encontramos 314.250 hogares de una persona, 431.560 de dos y 536.947 de tres. Los demás, 1.497.480, tienen cuatro o más personas. Guardé el conteo completo en un [CSV pequeño](datos/hogares_ecuador_2022_resumen.csv). Leámoslo y miremos primero **las cantidades**, antes de convertirlas en probabilidades.

```{code-cell} ipython3
:tags: [remove-input]

import altair as alt

@alt.theme.register("graficos_libro", enable=True)
def graficos_libro():
    return {
        "config": {
            "view": {"stroke": None},
            "axis": {"labelFont": "Arial", "titleFont": "Arial",
                     "labelFontSize": 12, "titleFontSize": 12,
                     "labelColor": "#334155", "titleColor": "#263238",
                     "gridColor": "#e5e7eb", "gridOpacity": 0.8,
                     "domainColor": "#94a3b8", "tickColor": "#94a3b8"},
            "title": {"font": "Arial", "fontSize": 15,
                      "fontWeight": "normal", "color": "#263238",
                      "anchor": "start", "offset": 14},
            "legend": {"labelFont": "Arial", "titleFont": "Arial",
                       "labelFontSize": 12, "orient": "bottom"}
        }
    }

```

```{code-cell} ipython3
import pandas as pd
import altair as alt

hogares = pd.read_csv("datos/hogares_ecuador_2022_resumen.csv")
alt.Chart(hogares).mark_bar(color="#013440").encode(
    x=alt.X("numpersonas:Q", title="Personas por hogar", axis=alt.Axis(tickMinStep=1)),
    y=alt.Y("numhogares:Q", title="Número de hogares"),
    tooltip=[alt.Tooltip("numpersonas:Q", title="Personas"),
             alt.Tooltip("numhogares:Q", title="Hogares", format=",d")]
).properties(title="Conteos del censo ecuatoriano de 2022", width=500, height=300).interactive()
```

En este y los siguientes gráficos puede pasar el cursor sobre barras, puntos o curvas para consultar sus valores, y explorar la escala con el ratón.

El gráfico nos dice cuántos hogares hay de cada tamaño; todavía no responde por la probabilidad de un hogar **elegido al azar**. Construyámosla. Llamemos $N=2.780.237$ al número total de hogares y $n_x$ al número de hogares con $x$ personas. Si nuestra regla de selección da la **misma probabilidad a cada hogar**, cada hogar individual recibe $1/N$. El evento $X=x$ reúne $n_x$ hogares distintos. Como esos resultados no se superponen, sumamos $1/N$ exactamente $n_x$ veces:

$$
\widehat p_X(x)=P(X=x)
=\underbrace{\frac1N+\cdots+\frac1N}_{n_x\text{ hogares}}
=\frac{n_x}{N},\qquad x=1,2,\ldots,34.
$$

Hemos deducido la **función de probabilidad empírica** desde la regla de selección y los conteos. Por ejemplo, $\widehat p_X(3)=536.947/2.780.237\approx0,1931$. Para los tamaños que no aparecen en el censo, $n_x=0$ y la función vale cero. El sombrero recuerda que la construimos con registros observados: bajo la selección uniforme describe exactamente este conjunto de hogares; para hogares futuros sería una estimación.

Como cada hogar tiene **un solo** tamaño, los grupos no se superponen. Además, entre todos contienen a los $N$ hogares. Por eso,

$$
\widehat p_X(x)\geq 0
\quad\text{y}\quad
\sum_{x=1}^{34}\widehat p_X(x)=1.
$$

Estas son las condiciones de una **función de probabilidad** para una variable discreta: asigna una probabilidad a cada valor posible y la suma de todas es uno. Si alguien nos pregunta por la probabilidad de que el hogar tenga entre dos y cuatro personas, sumamos las salidas correspondientes: $P(2\leq X\leq4)=p_X(2)+p_X(3)+p_X(4)$. En una población censada y una elección uniforme, usamos $\widehat p_X$ en lugar de $p_X$.

En el capítulo anterior escribimos $P(A)=n(A)/n(S)$. Aquí vemos exactamente cuándo funciona ese cociente: cuando $S$ es un conjunto **finito de resultados que elegimos con igual probabilidad**, como los hogares del censo bajo esta regla de selección. Si los resultados no son equiprobables, contar casos no basta. Necesitamos asignarles pesos mediante una función de probabilidad.

Podemos hacer otra pregunta con la misma función: ¿qué proporción de hogares tiene **como máximo** $x$ personas? El evento $X\leq x$ reúne los eventos disjuntos $X=1, X=2,\ldots,X=x$. Por eso sumamos desde el primer tamaño hasta $x$:

$$
F_X(x)=P(X\leq x)=\sum_{k\leq x}p_X(k).
$$

$F_X$ es la **función de distribución acumulada**. Por ejemplo, con los datos del censo, $\widehat F_X(2)=(314.250+431.560)/2.780.237\approx 0,2683$. Si recorremos los tamaños de menor a mayor, la función va subiendo por escalones hasta llegar a uno. La función $p_X$ responde «¿cuánto hay en este tamaño?»; $F_X$ responde «¿cuánto se ha acumulado hasta aquí?». Ahora dibujemos las dos funciones que acabamos de construir.

```{code-cell} ipython3
hogares["probabilidad"] = hogares["numhogares"] / hogares["numhogares"].sum()
hogares["acumulada"] = hogares["probabilidad"].cumsum()

grafico_p = alt.Chart(hogares).mark_bar(color="#013440").encode(
    x=alt.X("numpersonas:Q", title="Personas por hogar", axis=alt.Axis(tickMinStep=1)),
    y=alt.Y("probabilidad:Q", title="Probabilidad", axis=alt.Axis(format=".0%")),
    tooltip=["numpersonas:Q", alt.Tooltip("probabilidad:Q", format=".2%")]
).properties(title="Función de probabilidad", width=500, height=260).add_params(
    alt.selection_interval(bind="scales", name="explorar_probabilidad")
)

grafico_F = alt.Chart(hogares).mark_line(color="#593954", point=True, strokeWidth=2.5,
                                       interpolate="step-after").encode(
    x=alt.X("numpersonas:Q", title="Como máximo, personas por hogar"),
    y=alt.Y("acumulada:Q", title="Probabilidad acumulada",
            scale=alt.Scale(domain=[0, 1]), axis=alt.Axis(format=".0%")),
    tooltip=["numpersonas:Q", alt.Tooltip("acumulada:Q", format=".2%")]
).properties(title="Función acumulada", width=500, height=260).add_params(
    alt.selection_interval(bind="scales", name="explorar_acumulada")
)

alt.vconcat(grafico_p, grafico_F)
```

### Las reglas que acabamos de descubrir

La probabilidad $P$ es una función cuyo argumento es un **evento**, es decir, un conjunto de resultados. Para cualquier evento $A$, $P(A)\geq0$; para el espacio completo, $P(S)=1$; y, si $A$ y $B$ no se superponen, $P(A\cup B)=P(A)+P(B)$. La regla también vale para una lista infinita numerable de eventos que no se superponen:

$$
P\!\left(\bigcup_{i=1}^{\infty}A_i\right)
=\sum_{i=1}^{\infty}P(A_i)
\quad\text{si }A_i\cap A_j=\emptyset\text{ para }i\neq j.
$$

Estas propiedades explican por qué sumamos las probabilidades de tamaños distintos y, más adelante, de todos los posibles conteos de viajes. También implican $P(\emptyset)=0$ y $P(A^c)=1-P(A)$.

Hay una diferencia útil: $P$ recibe eventos; $p_X$ recibe valores de una variable; $F_X$ recibe un límite hasta el cual acumulamos. Las tres están relacionadas, pero contestan preguntas distintas.

## Una respuesta de sí o no: Bernoulli

Una tienda en línea necesita decidir cuántos pedidos podrá atender durante un período de visitas. Saber que hubo muchos visitantes no basta: algunos compran y otros se van. ¿Qué podemos aprender de las sesiones pasadas para responder «¿cuántas de las próximas veinte terminarán en compra?»?

El [conjunto *Online Shoppers Purchasing Intention* de UCI](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset) contiene 12.330 sesiones de una tienda. La columna `Revenue` vale `True` cuando la sesión terminó con una transacción y `False` en caso contrario. Leamos el [CSV original](https://archive.ics.uci.edu/static/public/468/data.csv) con Python. El archivo pesa cerca de 1 MB.

```{code-cell} ipython3
import pandas as pd
import numpy as np
import altair as alt

url_tienda = "https://archive.ics.uci.edu/static/public/468/data.csv"
sesiones = pd.read_csv(url_tienda)
sesiones[["Revenue"]].value_counts().rename("sesiones").reset_index()
```

Hay 10.422 sesiones sin compra y 1.908 con compra. Antes de proponer una función matemática, transformemos esa respuesta en una variable numérica: $Y=1$ si hubo compra y $Y=0$ si no la hubo. Cada sesión ocupa exactamente una de las dos casillas.

```{code-cell} ipython3
sesiones["compra"] = sesiones["Revenue"].astype(int)
conteos_compra = sesiones["compra"].value_counts().reindex([0, 1])
frecuencias_compra = conteos_compra / conteos_compra.sum()
p_compra = frecuencias_compra.loc[1]

datos_compra = pd.DataFrame({
    "resultado": ["Sin compra (0)", "Con compra (1)"],
    "cantidad": conteos_compra.to_numpy(),
    "frecuencia": frecuencias_compra.to_numpy()
})
print(f"Sesiones sin compra: {conteos_compra.loc[0]:,}")
print(f"Sesiones con compra: {conteos_compra.loc[1]:,}")
print(f"Proporción con compra: {p_compra:.3f}")

alt.Chart(datos_compra).mark_bar().encode(
    x=alt.X("resultado:N", title="Resultado de la sesión", sort=None),
    y=alt.Y("frecuencia:Q", title="Frecuencia relativa", axis=alt.Axis(format=".0%")),
    color=alt.Color("resultado:N", legend=None,
                    scale=alt.Scale(domain=datos_compra["resultado"].tolist(),
                                    range=["#593954", "#013440"])),
    tooltip=["resultado:N", alt.Tooltip("cantidad:Q", format=",d"),
             alt.Tooltip("frecuencia:Q", format=".2%")]
).properties(title="Compras entre las sesiones observadas", width=500, height=300).interactive()
```

Elijamos una sesión al azar de estos registros. Si llamamos $n_1$ al número de sesiones con compra, $n_0$ al de sesiones sin compra y $N=n_0+n_1$ al total, la proporción observada de compras es $\widehat p=n_1/N=1908/12330\approx0{,}155$. ¿Qué probabilidad corresponde al otro valor?

Solo tenemos dos casillas y sus probabilidades deben sumar uno. Como $n_0=N-n_1$, la proporción de sesiones sin compra es

$$
\frac{n_0}{N}=\frac{N-n_1}{N}=1-\frac{n_1}{N}=1-\widehat p.
$$

Llamemos $p$ a la probabilidad de compra que queremos usar en un modelo. Entonces $P(Y=1)=p$ y $P(Y=0)=1-p$. Ya podemos escribir la **función de Bernoulli** completa:

$$
p_Y(y)=
\begin{cases}
1-p,&y=0,\\
p,&y=1,\\
0,&\text{en otro caso},
\end{cases}
\qquad 0\leq p\leq1.
$$

Incluso podemos condensar las dos líneas. Si $y=0$, queremos que desaparezca el factor $p$ y sobreviva $1-p$; si $y=1$, queremos lo contrario. Los exponentes $y$ y $1-y$ hacen justamente eso:

$$
p_Y(y)=p^y(1-p)^{1-y},\qquad y\in\{0,1\}.
$$

Sustituya $y=0$ y $y=1$ para comprobarlo. La función vale cero fuera de esos dos valores.

En este caso no inventamos $p$: lo estimamos como la proporción de sesiones con compra en los registros, $\widehat p=1908/12330$. Eso describe **estas sesiones**. Para predecir compras futuras, la tienda tendría que preguntarse si sus próximos visitantes se comportarán como los observados.

## Veinte visitas: binomial

La tienda puede preparar sus pedidos con una meta: conseguir **al menos cinco compras entre veinte visitas**. ¿Qué tan probable sería alcanzarla si cada visita se comportara como una sesión elegida al azar de los registros? Escojamos veinte sesiones de la lista, una tras otra. Después de cada elección devolvemos la sesión a la lista, de modo que puede volver a salir: así cada elección es independiente y mantiene el mismo $p$. El promedio $20p\approx3{,}09$ nos dirá cuántas compras esperaríamos, pero no responde a la pregunta sobre la meta.

Repitamos la selección de veinte sesiones 20.000 veces y grafiquemos cuántas compras encontramos en cada grupo. Estos grupos son **simulados a partir de sesiones reales**: el archivo no contiene grupos de veinte visitas independientes.

```{code-cell} ipython3
import math

rng = np.random.default_rng(2024)
grupos = rng.choice(sesiones["compra"].to_numpy(), size=(20_000, 20), replace=True)
conteos_grupos = grupos.sum(axis=1)
k = np.arange(21)
frecuencia_grupos = pd.Series(conteos_grupos).value_counts(normalize=True).reindex(k, fill_value=0)

datos_grupos = pd.DataFrame({"k": k, "frecuencia": frecuencia_grupos.to_numpy()})
datos_grupos["meta"] = np.where(datos_grupos["k"] >= 5, "Alcanza la meta", "No alcanza la meta")
alt.Chart(datos_grupos).mark_bar().encode(
    x=alt.X("k:O", title="Compras entre veinte visitas"),
    y=alt.Y("frecuencia:Q", title="Frecuencia relativa", axis=alt.Axis(format=".0%")),
    color=alt.Color("meta:N", title="Resultado", scale=alt.Scale(
        domain=["No alcanza la meta", "Alcanza la meta"],
        range=["#593954", "#013440"])),
    tooltip=["k:O", "meta:N", alt.Tooltip("frecuencia:Q", format=".2%")]
).properties(title="Compras en grupos simulados de veinte visitas", width=500, height=300).interactive()
```

El gráfico admite veintiún posiciones, de 0 a 20. ¿Por qué la probabilidad de encontrar exactamente $k$ compras tiene esa forma? Llamemos $Y_i$ al resultado de la sesión $i$, codificado como antes, y $K=Y_1+\cdots+Y_{20}$ al total de compras. Primero fijemos **una secuencia concreta**: compra en $k$ posiciones y ausencia de compra en las otras $n-k$. Por independencia, multiplicamos las probabilidades de los resultados de esa secuencia:

$$
P(\text{esa secuencia})=
\underbrace{p\cdots p}_{k\text{ compras}}
\underbrace{(1-p)\cdots(1-p)}_{n-k\text{ sesiones sin compra}}
=p^k(1-p)^{n-k}.
$$

Pero el evento $K=k$ incluye **todas** las secuencias con ese total. Si elegimos las posiciones de las $k$ compras **en orden**, tenemos $n(n-1)\cdots(n-k+1)$ posibilidades. El orden en que elegimos esas posiciones no cambia la secuencia final: cada conjunto de posiciones fue contado $k!$ veces. Dividimos por $k!$ y obtenemos

$$
\binom{n}{k}=\frac{n!}{k!(n-k)!}
$$

maneras. Aquí $n!=n(n-1)\cdots1$ y, por convenio, $0!=1$. Cada secuencia tiene la misma probabilidad y ninguna se superpone con otra. Por eso sumamos $\binom{n}{k}$ copias del producto anterior y obtenemos la **función binomial**:

$$
p_K(k)=\binom{n}{k}p^k(1-p)^{n-k},
\qquad k=0,1,\ldots,n.
$$

Podemos comprobar que no falta ninguna posibilidad: por el teorema del binomio,

$$
\sum_{k=0}^{n}\binom{n}{k}p^k(1-p)^{n-k}=[p+(1-p)]^n=1.
$$

También podemos justificar el promedio mencionado al inicio. Escribimos $E[Y_i]$ para el **valor esperado** de un resultado. Como $Y_i$ vale uno con probabilidad $p$ y cero con probabilidad $1-p$, $E[Y_i]=1p+0(1-p)=p$. Como $K$ suma los $n$ resultados, $E[K]=np$; para veinte visitas, $E[K]=20p$. Esto no nos dice cuál es la probabilidad de un valor concreto de $K$: para eso construimos $p_K(k)$.

Con $n=20$ y $p=\widehat p$ obtenido de las sesiones, comparemos la fórmula con la simulación. Las barras muestran las frecuencias de los grupos seleccionados; los puntos, las probabilidades binomiales:

```{code-cell} ipython3
binomial = np.array([math.comb(20, int(j)) * p_compra**j * (1-p_compra)**(20-j) for j in k])

comparacion_binomial = pd.DataFrame({
    "k": k,
    "Selecciones de los datos": frecuencia_grupos.to_numpy(),
    "Función binomial": binomial
}).melt("k", var_name="serie", value_name="probabilidad")
base_binomial = alt.Chart(comparacion_binomial).encode(
    x=alt.X("k:O", title="Compras entre veinte visitas"),
    y=alt.Y("probabilidad:Q", title="Probabilidad", axis=alt.Axis(format=".0%")),
    tooltip=[alt.Tooltip("k:O", title="Compras"),
             alt.Tooltip("serie:N", title="Serie"),
             alt.Tooltip("probabilidad:Q", title="Probabilidad", format=".2%")]
)
barras_binomial = base_binomial.transform_filter(
    alt.datum.serie == "Selecciones de los datos"
).mark_bar(color="#013440")
puntos_binomial = base_binomial.transform_filter(
    alt.datum.serie == "Función binomial"
).mark_point(color="#a35335", filled=True, size=85)
(barras_binomial + puntos_binomial).properties(
    title="Datos simulados y función binomial", width=500, height=300
).interactive()
```

La semejanza tiene una explicación: diseñamos la selección con reposición para que cumpla las condiciones binomiales. En veinte visitas futuras, la probabilidad de compra podría variar según la temporada, la promoción o el tipo de visitante; entonces su distribución podría diferir de esta.

Volvamos a la meta de la tienda. «Al menos cinco» reúne los resultados $K=5,6,\ldots,20$. Como son excluyentes, sumamos sus probabilidades. También podemos restar del total los resultados $K=0,1,2,3,4$:

$$
P(K\geq5)=\sum_{k=5}^{20}\binom{20}{k}p^k(1-p)^{20-k}
=1-\sum_{k=0}^{4}\binom{20}{k}p^k(1-p)^{20-k}.
$$

```{code-cell} ipython3
prob_meta_modelo = binomial[5:].sum()
prob_meta_simulada = (conteos_grupos >= 5).mean()
print(f"Probabilidad según la función binomial: {prob_meta_modelo:.2%}")
print(f"Frecuencia entre los grupos simulados: {prob_meta_simulada:.2%}")
```

La función da aproximadamente **18,7 %** para alcanzar cinco compras o más. Esa cifra responde a la decisión planteada bajo los supuestos del modelo; no es una promesa sobre las próximas veinte visitas.

## Viajes que comienzan en un minuto: Poisson

Pasemos a otro problema y otro conjunto de datos. La [Comisión de Taxis y Limusinas de Nueva York](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) publica los registros de los taxis amarillos. El [archivo de enero de 2024](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-01.parquet) pesa cerca de 50 MB y requiere `pyarrow` para leerse con `pandas`. Registra la fecha, la hora y la zona donde comenzó cada viaje. Nos concentraremos en [Upper East Side South, zona 237](https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv), el 17 de enero de 2024 entre las 12:00 y las 14:00. Si usted administrara taxis en esa zona, quizá preguntaría: «¿cuántos viajes empezarán en el próximo minuto?». Ya no hay una lista fija de veinte elecciones. El número de viajes puede ser 0, 1, 2 y así sucesivamente.

Contemos los viajes en **cada uno de los 120 minutos**, incluso los minutos sin viajes. La media de esos conteos nos dará una tasa en viajes por minuto.

```{code-cell} ipython3
url_taxis = "https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-01.parquet"
taxis = pd.read_parquet(url_taxis, columns=["tpep_pickup_datetime", "PULocationID"])

inicio = pd.Timestamp("2024-01-17 12:00:00")
fin = pd.Timestamp("2024-01-17 14:00:00")
ventana = taxis.loc[
    (taxis["PULocationID"] == 237)
    & (taxis["tpep_pickup_datetime"] >= inicio)
    & (taxis["tpep_pickup_datetime"] < fin)
].sort_values("tpep_pickup_datetime")

minutos = pd.date_range(inicio, periods=120, freq="min")
viajes_por_minuto = (
    ventana.set_index("tpep_pickup_datetime")
    .resample("1min").size()
    .reindex(minutos, fill_value=0)
)
lambda_min = viajes_por_minuto.mean()
print(f"Viajes en la ventana: {len(ventana)}")
print(f"Media de viajes por minuto: {lambda_min:.2f}")
print(f"Varianza de los conteos: {viajes_por_minuto.var():.2f}")
```

Miremos también cómo se reparten esos 120 conteos. Incluimos el cero aunque en esta ventana concreta no haya minutos sin viajes.

```{code-cell} ipython3
valores = np.arange(0, max(20, int(viajes_por_minuto.max()) + 3))
frecuencia_minutos = viajes_por_minuto.value_counts(normalize=True).reindex(valores, fill_value=0)
datos_minutos = pd.DataFrame({"viajes": valores, "frecuencia": frecuencia_minutos.to_numpy()})
alt.Chart(datos_minutos).mark_bar(color="#593954").encode(
    x=alt.X("viajes:O", title="Viajes que comenzaron en un minuto"),
    y=alt.Y("frecuencia:Q", title="Frecuencia relativa", axis=alt.Axis(format=".0%")),
    tooltip=["viajes:O", alt.Tooltip("frecuencia:Q", format=".2%")]
).properties(title="Conteos observados en 120 minutos", width=500, height=300).interactive()
```

¿Qué función podría explicar estos conteos? Necesitamos **supuestos sobre las llegadas**, porque el histograma por sí solo no determina una fórmula. Imaginemos que dividimos **un minuto** en $m$ intervalos muy pequeños. Supongamos que las llegadas en intervalos separados son independientes, que la tasa se mantiene constante y que, al estrechar los intervalos, la posibilidad de dos o más llegadas en uno de ellos se vuelve despreciable. Si esperamos $\lambda$ viajes en un minuto, la probabilidad aproximada de una llegada en cada intervalo es $\lambda/m$.

El número $N_m$ de intervalos con una llegada sigue entonces aproximadamente una binomial con $m$ intentos y probabilidad $\lambda/m$. Para encontrar exactamente $k$ viajes, escribamos primero la función que ya dedujimos:

$$
P(N_m=k)=\binom{m}{k}
\left(\frac{\lambda}{m}\right)^k
\left(1-\frac{\lambda}{m}\right)^{m-k}.
$$

Ahora separemos las tres partes cuya conducta podemos seguir cuando los intervalos se hacen cada vez más pequeños:

$$
P(N_m=k)=
\underbrace{\frac{m(m-1)\cdots(m-k+1)}{m^k}}_{\longrightarrow,1}
\frac{\lambda^k}{k!}
\underbrace{\left(1-\frac{\lambda}{m}\right)^{m-k}}_{\longrightarrow,e^{-\lambda}}.
$$

Para un $k$ fijo, la primera fracción tiende a uno: cada factor $m-j$ dividido para $m$ se acerca a uno. La última parte tiende a $e^{-\lambda}$, pues $(1-\lambda/m)^m\to e^{-\lambda}$ y quitar $k$ factores no cambia el límite. Por tanto, al hacer $m\to\infty$, obtenemos la **función de Poisson**:

$$
p_N(k)=e^{-\lambda}\frac{\lambda^k}{k!},
\qquad k=0,1,2,\ldots,\quad\lambda>0.
$$

La función asigna probabilidad a todos los enteros no negativos. Sus valores suman uno porque $\sum_{k=0}^{\infty}\lambda^k/k!=e^\lambda$, de modo que $e^{-\lambda}e^\lambda=1$. Su parámetro $\lambda$ es el número medio de llegadas **por minuto** en nuestro caso: antes del límite, la binomial tenía media $m(\lambda/m)=\lambda$. Lo estimamos con la media de los 120 conteos observados. La función predice, por ejemplo, $P(N=0)=e^{-\lambda}$ para un minuto sin viajes.

Comparemos la frecuencia de los conteos observados con esa función. Las barras son **datos**; los puntos son **probabilidades del modelo**.

```{code-cell} ipython3
poisson = np.array([np.exp(-lambda_min) * lambda_min**int(j) / math.factorial(int(j)) for j in valores])

comparacion_poisson = pd.DataFrame({
    "viajes": valores,
    "Minutos observados": frecuencia_minutos.to_numpy(),
    "Función de Poisson": poisson
}).melt("viajes", var_name="serie", value_name="probabilidad")
base_poisson = alt.Chart(comparacion_poisson).encode(
    x=alt.X("viajes:O", title="Viajes que comenzaron en un minuto"),
    y=alt.Y("probabilidad:Q", title="Probabilidad", axis=alt.Axis(format=".0%")),
    tooltip=[alt.Tooltip("viajes:O", title="Viajes"),
             alt.Tooltip("serie:N", title="Serie"),
             alt.Tooltip("probabilidad:Q", title="Probabilidad", format=".2%")]
)
barras_poisson = base_poisson.transform_filter(
    alt.datum.serie == "Minutos observados"
).mark_bar(color="#593954")
puntos_poisson = base_poisson.transform_filter(
    alt.datum.serie == "Función de Poisson"
).mark_point(color="#a35335", filled=True, size=85)
(barras_poisson + puntos_poisson).properties(
    title="Conteos observados y función de Poisson", width=500, height=300
).interactive()
```

En esta ventana, la media y la varianza de los conteos son parecidas, como esperaríamos bajo Poisson. Eso es una pista favorable, no una prueba de que las llegadas sean independientes. Si juntáramos horas de madrugada con horas de mayor actividad, la tasa cambiaría y la misma función podría describirlas mal.

### ¿Cuánto falta para el siguiente viaje?

Quien observa el movimiento de taxis tiene otra pregunta: ¿cuántos segundos pasarán hasta el siguiente viaje que comience en la zona? Llamemos $T$ a ese tiempo entre comienzos de viajes.

Primero calculemos las diferencias entre horas de inicio consecutivas y miremos su distribución. En los datos aparecen algunas esperas de cero segundos: las horas se registran con precisión de segundos y dos comienzos pueden compartir la misma marca temporal.

```{code-cell} ipython3
esperas_seg = ventana["tpep_pickup_datetime"].diff().dt.total_seconds().dropna()
densidad_esperas, bordes_esperas = np.histogram(esperas_seg, bins=np.arange(0, 68, 2), density=True)
tabla_esperas = pd.DataFrame({
    "desde": bordes_esperas[:-1], "hasta": bordes_esperas[1:],
    "densidad": densidad_esperas
})
print(f"Esperas registradas como cero segundos: {(esperas_seg == 0).sum()}")

alt.Chart(tabla_esperas).mark_bar(color="#593954").encode(
    x=alt.X("desde:Q", title="Segundos entre comienzos de viajes",
            scale=alt.Scale(domain=[0, 60])),
    x2="hasta:Q",
    y=alt.Y("densidad:Q", title="Densidad observada"),
    tooltip=["desde:Q", "hasta:Q", alt.Tooltip("densidad:Q", format=".4f")]
).properties(title="Esperas observadas", width=500, height=300).interactive()
```

Construyamos una función para un tiempo de espera **continuo**. Imaginemos que empezamos el reloj justo después del comienzo de un viaje. Bajo el supuesto de llegadas independientes con tasa constante, lo que ocurra después sigue la misma regla. Nuestra tasa anterior estaba en viajes por minuto; en segundos sería $\lambda_s=\lambda/60$. Durante $t$ segundos, el número medio de viajes sería $\lambda_s t$. Si aplicamos la función de Poisson recién deducida, la probabilidad de **cero** viajes en ese intervalo es

$$
P(N(t)=0)=e^{-\lambda_s t}\frac{(\lambda_s t)^0}{0!}=e^{-\lambda_s t}.
$$

La espera supera $t$ segundos **si y solo si** no comenzó ningún viaje en esos $t$ segundos. Por eso,

$$
P(T>t)=P(N(t)=0)=e^{-\lambda_s t},\qquad t\geq0.
$$

Para obtener la función acumulada, tomemos el complemento: «esperar como máximo $t$» es lo contrario de «esperar más de $t$». Después derivamos para obtener la densidad:

$$
F_T(t)=P(T\leq t)=1-e^{-\lambda_s t},
\qquad
f_T(t)=\frac{dF_T(t)}{dt}=\lambda_s e^{-\lambda_s t},\quad t\geq0.
$$

La densidad vale cero para $t<0$ y su área total es uno, porque $\int_0^{\infty}\lambda_s e^{-\lambda_s t}\,dt=1$. Esta es la **distribución exponencial**: la función no apareció por la forma del histograma, sino por contar los intervalos sin viajes bajo los supuestos de Poisson. Dibujémosla con la tasa estimada de los datos.

```{code-cell} ipython3
lambda_seg = lambda_min / 60
tiempos = np.linspace(0, 60, 400)

curva_exponencial = pd.DataFrame({
    "segundos": tiempos, "densidad": lambda_seg * np.exp(-lambda_seg * tiempos)
})
barras = alt.Chart(tabla_esperas).mark_bar(color="#593954", opacity=0.65).encode(
    x=alt.X("desde:Q", title="Segundos entre comienzos de viajes",
            scale=alt.Scale(domain=[0, 60])),
    x2="hasta:Q",
    y=alt.Y("densidad:Q", title="Densidad"),
    tooltip=["desde:Q", "hasta:Q", alt.Tooltip("densidad:Q", format=".4f")]
)
curva = alt.Chart(curva_exponencial).mark_line(color="#a35335", strokeWidth=3).encode(
    x="segundos:Q", y="densidad:Q",
    tooltip=[alt.Tooltip("segundos:Q", format=".1f"),
             alt.Tooltip("densidad:Q", format=".4f")]
)
(barras + curva).properties(title="Esperas observadas y densidad exponencial",
                            width=500, height=300).interactive()
```

Una variable continua exponencial no asigna probabilidad positiva a una espera de exactamente cero segundos. La precisión del registro explica parte de la diferencia en el primer bloque. Además, contar viajes que **comienzan** no equivale necesariamente al tiempo que una persona espera para conseguir taxi.

## Cuando cualquier punto de un intervalo es posible: uniforme

Volvamos a los 799 viajes de nuestra zona y ventana. Si escogemos **uno de esos viajes** al azar, ¿en qué momento de las dos horas comenzó? Si la tasa de comienzos fuera constante, intervalos de igual duración deberían recibir la misma proporción de viajes. En ese caso, el tiempo de un viaje escogido al azar se podría describir con una uniforme.

Llamemos $U$ al número de minutos transcurridos desde las 12:00. Grafiquemos primero las horas observadas, agrupadas en intervalos de diez minutos:

```{code-cell} ipython3
minutos_desde_inicio = (ventana["tpep_pickup_datetime"] - inicio).dt.total_seconds() / 60
densidad_horas, bordes_horas = np.histogram(minutos_desde_inicio,
                                           bins=np.arange(0, 121, 10), density=True)
tabla_horas = pd.DataFrame({
    "desde": bordes_horas[:-1], "hasta": bordes_horas[1:],
    "densidad": densidad_horas
})
alt.Chart(tabla_horas).mark_bar(color="#013440").encode(
    x=alt.X("desde:Q", title="Minutos desde las 12:00",
            scale=alt.Scale(domain=[0, 120])),
    x2="hasta:Q",
    y=alt.Y("densidad:Q", title="Densidad observada"),
    tooltip=["desde:Q", "hasta:Q", alt.Tooltip("densidad:Q", format=".4f")]
).properties(title="Comienzos observados", width=500, height=300).interactive()
```

Las barras varían, pero planteemos el modelo más sencillo para una tasa estable. Si dividimos la ventana en $m$ partes de igual duración y ninguna es favorecida, el viaje elegido tiene probabilidad $1/m$ de caer en cada parte. Cada parte mide $120/m$ minutos. La probabilidad **por minuto de longitud** sería entonces $(1/m)/(120/m)=1/120$, sin importar cuán pequeñas hagamos las partes.

En el modelo continuo, esto significa que la densidad tiene **la misma altura** $c$ en todo el intervalo de 0 a 120 minutos. También podemos obtener esa altura exigiendo que toda la probabilidad quepa en el rectángulo:

$$
1=\int_0^{120}c\,du=120c
\qquad\Longrightarrow\qquad c=\frac1{120}.
$$

Así deducimos la **densidad uniforme** candidata:

$$
f_U(u)=
\begin{cases}
1/120,&0\leq u\leq120,\\
0,&\text{en otro caso}.
\end{cases}
$$

Para cualquier intervalo dentro de la ventana, integramos la altura constante:

$$
P(a\leq U\leq b)=\int_a^b\frac1{120}\,du=\frac{b-a}{120},
\qquad 0\leq a\leq b\leq120.
$$

Según este modelo, la probabilidad de que el viaje seleccionado haya comenzado entre las 12:15 y las 12:25 es $(25-15)/120=1/12$. Si acumulamos desde cero hasta $u$, obtenemos $F_U(u)=u/120$ para $0\leq u\leq120$; antes de cero vale 0 y después de 120 vale 1. Dibujemos ahora la altura deducida junto a los datos.

```{code-cell} ipython3
linea_uniforme = pd.DataFrame({"minuto": [0, 120], "densidad": [1/120, 1/120]})
barras = alt.Chart(tabla_horas).mark_bar(color="#013440", opacity=0.65).encode(
    x=alt.X("desde:Q", title="Minutos desde las 12:00",
            scale=alt.Scale(domain=[0, 120])),
    x2="hasta:Q",
    y=alt.Y("densidad:Q", title="Densidad"),
    tooltip=["desde:Q", "hasta:Q", alt.Tooltip("densidad:Q", format=".4f")]
)
curva = alt.Chart(linea_uniforme).mark_line(color="#a35335", strokeWidth=3).encode(
    x="minuto:Q", y="densidad:Q",
    tooltip=["minuto:Q", alt.Tooltip("densidad:Q", format=".4f")]
)
(barras + curva).properties(title="Comienzos observados y densidad uniforme",
                            width=500, height=300).interactive()
```

El gráfico nos deja inspeccionar la idea de tasa estable en esta ventana: intervalos más concurridos elevan las barras sobre la línea y los menos concurridos las bajan. La línea no es una propiedad garantizada de los taxis; es el modelo que estamos contrastando con los datos.

La distinción con los hogares importa. Para un tamaño discreto, $p_X(3)$ **sí es una probabilidad**. Para un instante continuo, $f_U(17)$ es una **densidad**; la probabilidad se obtiene de un intervalo: $P(a\leq U\leq b)=\int_a^b f_U(u)\,du$. En particular, $P(U=17)=0$. Las horas del archivo tienen precisión de segundos; por eso el histograma es una aproximación de esta variable continua. Si en lugar de escoger un instante escogiéramos uno de los 120 minutos enteros, tendríamos una **uniforme discreta** y sumaríamos probabilidades en vez de integrar.

## Mediciones alrededor de un valor: normal

Una empresa que fabrica un equipo ajustable quiere saber qué rango de estaturas debería cubrir. Antes de elegirlo, miremos estaturas **medidas en personas**. La encuesta estadounidense [NHANES 2017–2018](https://wwwn.cdc.gov/nchs/nhanes/continuousnhanes/default.aspx?BeginYear=2017) publica tanto las [mediciones corporales](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/BMX_J.htm) como las [variables demográficas](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/DEMO_J.htm). En ellas, `BMXHT` es la estatura de pie en centímetros, `RIDAGEYR` es la edad y `RIAGENDR=1` identifica a los hombres.

Si mezcláramos a niños, adultos, hombres y mujeres, juntaríamos grupos con centros muy distintos. Tomemos a los hombres de 20 a 39 años que tienen estatura registrada. Leamos los dos archivos originales de NHANES con Python, unámoslos por `SEQN` —el identificador de la persona— y dibujemos sus mediciones.

```{code-cell} ipython3
url_medidas = "https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/BMX_J.XPT"
url_demografia = "https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/DEMO_J.XPT"
medidas = pd.read_sas(url_medidas, format="xport")[["SEQN", "BMXHT"]]
demografia = pd.read_sas(url_demografia, format="xport")[["SEQN", "RIDAGEYR", "RIAGENDR"]]
participantes = medidas.merge(demografia, on="SEQN", validate="one_to_one")

estaturas = participantes.loc[
    (participantes["RIAGENDR"] == 1) & participantes["RIDAGEYR"].between(20, 39),
    "BMXHT"
].dropna()

densidad_estaturas, bordes_estaturas = np.histogram(
    estaturas, bins=np.arange(150, 202, 2), density=True
)
tabla_estaturas = pd.DataFrame({
    "desde": bordes_estaturas[:-1], "hasta": bordes_estaturas[1:],
    "densidad": densidad_estaturas
})
print(f"Participantes con estatura medida: {len(estaturas)}")
print(f"Mínimo: {estaturas.min():.1f} cm; máximo: {estaturas.max():.1f} cm")
print(f"Media: {estaturas.mean():.1f} cm; desviación estándar: {estaturas.std():.1f} cm")

alt.Chart(tabla_estaturas).mark_bar(color="#013440").encode(
    x=alt.X("desde:Q", title="Estatura (cm)", scale=alt.Scale(domain=[145, 205])),
    x2="hasta:Q",
    y=alt.Y("densidad:Q", title="Densidad observada"),
    tooltip=["desde:Q", "hasta:Q", alt.Tooltip("densidad:Q", format=".4f")]
).properties(title="Estaturas medidas: hombres de 20 a 39 años", width=500, height=300).interactive()
```

Las 731 estaturas se concentran cerca de 175 cm y las mediciones alejadas del centro son menos frecuentes. El histograma sugiere probar una campana aproximadamente simétrica; **no determina una fórmula única**. Para construir una función concreta necesitamos una regla adicional sobre cómo baja su altura.

Llamemos $H$ a la estatura, $\mu$ al centro de la campana y $\sigma>0$ a una escala de dispersión. Denotemos con $f(h)>0$ la altura de la curva en una estatura $h$. En el centro esperamos que la pendiente sea cero. A la derecha debe ser negativa; a la izquierda, positiva. Supongamos que la **pendiente relativa**, $f'(h)/f(h)$, aumenta en magnitud de manera proporcional a la distancia al centro. La regla matemática más sencilla con esas propiedades es

$$
\frac{f'(h)}{f(h)}=-\frac{h-\mu}{\sigma^2}.
$$

El signo menos orienta la pendiente hacia el centro. El cuadrado de $\sigma$ ajusta cuánto se extiende la curva y mantiene las unidades correctas. Como $f'/f$ es la derivada de $\log f$, podemos integrar ambos lados desde $\mu$ hasta $h$:

$$
\log f(h)-\log f(\mu)
=-\int_{\mu}^{h}\frac{u-\mu}{\sigma^2}\,du
=-\frac{(h-\mu)^2}{2\sigma^2}.
$$

Al aplicar la exponencial, obtenemos una familia de campanas simétricas:

$$
f(h)=C\exp\!\left[-\frac{(h-\mu)^2}{2\sigma^2}\right],
$$

donde $C=f(\mu)$ es todavía desconocida. Para que la curva sea una densidad, su **área total** debe ser uno. Con el cambio de variable $z=(h-\mu)/\sigma$ y la integral gaussiana $\int_{-\infty}^{\infty}e^{-z^2/2}\,dz=\sqrt{2\pi}$, resulta

$$
1=\int_{-\infty}^{\infty}f(h)\,dh
=C\sigma\sqrt{2\pi}
\qquad\Longrightarrow\qquad C=\frac1{\sigma\sqrt{2\pi}}.
$$

Ya tenemos la **densidad normal**:

$$
f_H(h)=\frac{1}{\sigma\sqrt{2\pi}}
\exp\!\left[-\frac{(h-\mu)^2}{2\sigma^2}\right],
\qquad -\infty<h<\infty.
$$

El cuadrado hace que desvíos iguales a la izquierda y a la derecha reciban la misma altura. Bajo esta función, $\mu$ es la media por simetría. La varianza es el promedio de los desvíos cuadrados; escribimos ese promedio como $E[(H-\mu)^2]$. Con el mismo cambio $z=(h-\mu)/\sigma$ y una integración por partes,

$$
E[(H-\mu)^2]
=\frac{\sigma^2}{\sqrt{2\pi}}
\int_{-\infty}^{\infty}z^2e^{-z^2/2}\,dz
=\sigma^2.
$$

Por eso $\sigma$ es la desviación estándar. Podemos estimar ambos parámetros con las 731 estaturas y dibujar la curva resultante sobre el histograma. Nuestra regla para la pendiente fue una **decisión de modelado**, no un resultado obligatorio de los datos.

```{note}
La integral usada para encontrar $C$ también puede deducirse. Si $I=\int_{-\infty}^{\infty}e^{-z^2/2}\,dz$, entonces $I^2$ es la integral doble de $e^{-(x^2+y^2)/2}$ sobre el plano. En coordenadas polares, $I^2=\int_0^{2\pi}\int_0^{\infty}e^{-r^2/2}r\,dr\,d\theta=2\pi$. Como $I>0$, obtenemos $I=\sqrt{2\pi}$. Por integración por partes, $\int_{-\infty}^{\infty}z^2e^{-z^2/2}\,dz=[-ze^{-z^2/2}]_{-\infty}^{\infty}+I=I$; así se justifica también la varianza anterior.
```

```{code-cell} ipython3
mu = estaturas.mean()
sigma = estaturas.std()
valores_estatura = np.linspace(145, 205, 400)
densidad_normal = np.exp(-0.5 * ((valores_estatura - mu) / sigma)**2) / (sigma * np.sqrt(2 * np.pi))

curva_normal = pd.DataFrame({"estatura": valores_estatura, "densidad": densidad_normal})
barras = alt.Chart(tabla_estaturas).mark_bar(color="#013440", opacity=0.65).encode(
    x=alt.X("desde:Q", title="Estatura (cm)", scale=alt.Scale(domain=[145, 205])),
    x2="hasta:Q",
    y=alt.Y("densidad:Q", title="Densidad"),
    tooltip=["desde:Q", "hasta:Q", alt.Tooltip("densidad:Q", format=".4f")]
)
curva = alt.Chart(curva_normal).mark_line(color="#a35335", strokeWidth=3).encode(
    x=alt.X("estatura:Q", title="Estatura (cm)", scale=alt.Scale(domain=[145, 205])),
    y="densidad:Q",
    tooltip=[alt.Tooltip("estatura:Q", format=".1f"),
             alt.Tooltip("densidad:Q", format=".4f")]
)
(barras + curva).properties(title="Estaturas observadas y curva normal ajustada",
                            width=500, height=300).interactive()
```

La línea pasa cerca de las barras, pero una superposición visual no basta. Podemos comprobar otra consecuencia de la función que construimos: bajo una normal, cerca del 68,3 % de la probabilidad cae entre $\mu-\sigma$ y $\mu+\sigma$, y cerca del 95,4 % entre $\mu-2\sigma$ y $\mu+2\sigma$. ¿Qué proporciones encontramos en las estaturas medidas?

```{code-cell} ipython3
from statistics import NormalDist

modelo_normal = NormalDist(mu, sigma)
intervalos = [(mu - sigma, mu + sigma), (mu - 2*sigma, mu + 2*sigma)]
datos_cobertura = pd.DataFrame({
    "intervalo": ["Una desviación", "Dos desviaciones"],
    "Datos": [estaturas.between(a, b).mean() for a, b in intervalos],
    "Curva normal": [modelo_normal.cdf(b) - modelo_normal.cdf(a) for a, b in intervalos]
}).melt("intervalo", var_name="serie", value_name="proporción")

alt.Chart(datos_cobertura).mark_bar().encode(
    x=alt.X("intervalo:N", title="Distancia a la media", sort=["Una desviación", "Dos desviaciones"]),
    xOffset="serie:N",
    y=alt.Y("proporción:Q", title="Proporción", axis=alt.Axis(format=".0%")),
    color=alt.Color("serie:N", title="",
                    scale=alt.Scale(domain=["Datos", "Curva normal"],
                                    range=["#013440", "#a35335"])),
    tooltip=["intervalo:N", "serie:N", alt.Tooltip("proporción:Q", format=".2%")]
).properties(title="Cobertura observada frente a la normal", width=500, height=300).interactive()
```

Entre los participantes, el 68,7 % cae dentro de una desviación estándar y el 94,5 % dentro de dos: valores cercanos a los de la curva normal. Esa concordancia hace **razonable usarla como aproximación para este grupo**, aunque no demuestra que los datos sigan exactamente una normal.

Volvamos al equipo ajustable. Supongamos que admite estaturas entre 165 y 185 cm. Para los participantes medidos, contamos directamente cuántos caen en ese rango. Con la función normal, calculamos el área bajo la curva entre los mismos límites:

$$
P(165\leq H\leq185)=\int_{165}^{185}f_H(h)\,dh=F_H(185)-F_H(165).
$$

```{code-cell} ipython3
proporcion_observada = estaturas.between(165, 185).mean()
proporcion_normal = modelo_normal.cdf(185) - modelo_normal.cdf(165)
print(f"En las estaturas medidas: {proporcion_observada:.1%}")
print(f"Con la curva normal ajustada: {proporcion_normal:.1%}")
```

Los datos dan **80,8 %** y la curva normal **81,6 %**. El modelo resume bien esta pregunta concreta, pero elegir un equipo para otra población requeriría comprobar si sus estaturas se parecen a las de este grupo. Además, NHANES usa un diseño muestral complejo: aquí describimos **sin ponderaciones a estos 731 participantes**. Para estimar porcentajes de la población estadounidense habría que incorporar los pesos y el diseño de la encuesta. Como en las otras distribuciones continuas, la altura $f_H(h)$ es una **densidad**; la probabilidad corresponde a un intervalo, no a un punto.

## Una misma pregunta, varios modelos

Las funciones que hemos construido no compiten por el título de «la mejor». Cada una responde a una forma distinta de observar el mundo.

| Pregunta | Variable | Función candidata | Condición decisiva |
|---|---|---|---|
| ¿Terminó una sesión en compra? | $0$ o $1$ | Bernoulli | Una respuesta por sesión |
| ¿Cuántas de veinte visitas terminan en compra? | $0,\ldots,20$ | Binomial | Selecciones independientes con el mismo $p$ |
| ¿Cuántos viajes comienzan en un minuto? | $0,1,2,\ldots$ | Poisson | Llegadas independientes, tasa constante e intervalos pequeños con eventos raros |
| ¿Cuánto falta para el siguiente comienzo de viaje? | Segundos $\geq0$ | Exponencial | Mismo proceso de llegadas de Poisson |
| ¿Cuándo comenzó un viaje elegido en la ventana? | Un instante entre 12:00 y 14:00 | Uniforme | Igual posibilidad para intervalos de igual duración |
| ¿Qué estaturas caben en el rango de ajuste de un equipo? | Centímetros | Normal | Mediciones aproximadamente simétricas en un grupo definido |

En la práctica, primero definimos **qué unidad elegimos**, **qué variable medimos** y **qué pregunta queremos contestar**. Luego miramos los datos y el proceso que los produjo. Solo después elegimos una función y estimamos sus parámetros. Una fórmula conocida no convierte automáticamente un supuesto en un hecho.

```{admonition} Resumen
:class: important

1. Una variable aleatoria convierte cada resultado en un número. Para una variable discreta, $p_X(x)=P(X=x)$ asigna probabilidades a valores y $F_X(x)=P(X\leq x)$ las acumula.
2. Para una variable continua usamos una densidad $f_X$; las probabilidades de intervalos son áreas bajo ella. La función acumulada sigue siendo $F_X(x)=P(X\leq x)$.
3. Bernoulli describe un sí o no; binomial cuenta varios sí bajo condiciones precisas; Poisson cuenta llegadas y exponencial describe la espera en ese mismo modelo; uniforme reparte probabilidad por igual en un intervalo; normal modela mediciones aproximadamente simétricas alrededor de un centro.
4. Cada función es una propuesta sobre cómo se generan los datos. Hay que comprobar sus supuestos antes de usarla para decidir.
```

En el próximo capítulo podremos usar estas funciones para responder preguntas más ambiciosas: qué resultados son habituales, cuáles serían sorprendentes y cómo cambian nuestras conclusiones cuando solo tenemos una muestra.
