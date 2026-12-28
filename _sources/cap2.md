---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.19.1
kernelspec:
  name: python3
  display_name: Python 3
---

# Mirar los datos. Distribuciones

Hagámonos una pregunta: ¿cuántas personas hay por hogar en el Ecuador? Para responderla, usemos los datos del censo de 2022, como antes.

Los datos del INEC se pueden descargar de su página web, pero son archivos *.csv* que son bastante pesados para procesar en su computadora. Por eso, preparé un archivo *parquet* con datos suficientes para que pueda usarlo sin problema. Este tipo de archivo sirve para almacenar grandes conjuntos de datos de forma eficiente; se usa en Big Data.

Leamos tales datos.

```{code-cell}
# Leemos los datos de población del censo de 2022 a nivel de hogar y sexo
import pandas as pd
import pyarrow

url = "https://github.com/Michaeljo112/estadisticalibro/releases/download/popec22/popec22.parquet"

df = pd.read_parquet(url, engine='pyarrow')

df.head()
```

Ahora, vamos a obtener un conteo de la cantidad de personas por hogar. En los datos del INEC se enumeró a cada persona del hogar, así que para obtener la cantidad de personas por hogar basta con obtener el número máximo de la columna *P00* por hogar de forma agrupada. 

```{code-cell}
# Diccionario de columnas
"""
I01 Provincia
I02 Identificador de Cantón
I03 Identificador de Parroquia
I04 Zona
I05 Sector
I10 Número de vivienda
INH Número de hogar
P00 Número de persona
P01 Parentesco o relación con el representante del hogar
P02 Sexo al nacer
P03 Años cumplidos
"""

excluir = ['P00','P01','P02','P03']

agrupacion = [c for c in df.columns if c not in excluir]

# Al obtener el número máximo del número de persona obtendremos la cantidad de personas del hogar
personasporhogar = (
    df.groupby(agrupacion)
      .agg(numpersonas=('P00','max'))
      .reset_index()
)

personasporhogar
```

En su [metodología](https://www.censoecuador.gob.ec/wp-content/uploads/2024/02/1.Ficha_Met_Promedio_de_personas_por_hogar.pdf), el INEC excluye a los hogares que están clasificados con el número 0 cuando cuenta a las personas. Probablemente se trate de viviendas que no están ocupadas por hogares, ya que es habitual clasificar este tipo de viviendas como 0, pero no pude encontrar esta aclaración ni en los diccionarios ni en los metadatos públicos. —Si el INEC lee esto, le agradecería que me lo hiciera saber—. En las líneas de código de abajo usamos el mismo filtro que el INEC y contamos cuántos hogares tienen 1, 2, 3, etc. personas. (Recordemos que en las líneas de código precedentes ya habíamos obtenido la cantidad de miembros por hogar, así que ahora contaremos cuántos hogares tienen una cantidad determinada de miembros).

```{code-cell}
# Excluye hogar que están clasificados con el número 0. Así que se respetó el filtro
pararesumen = personasporhogar[personasporhogar['INH']>0]

# Ver un conteo de la cantidad de personas en el hogar
resumen = pararesumen['numpersonas'].value_counts().sort_index().reset_index(name='numhogares')

resumen
```

## Distribución estadística

Como puede observar, en el año 2022, 314.250 hogares eran de 1 persona; 431.560 hogares eran de 2 personas; 536.947 hogares eran de 3 personas, etc. Muy pocos hogares tenían más de 11 miembros. Pero resumamos la tabla obtenida graficándola. Dibujemos en el eje horizontal número de personas en el hogar y en el eje vertical la frecuencia o cantidad de hogares con ese número de personas. 

```{code-cell}
import altair as alt

chart = alt.Chart(resumen).mark_bar(
  size=20 # controla el grosor de las barras
).encode(
  x=alt.X(
    'numpersonas:O',
    title='Número de personas en el hogar',
    axis=alt.Axis(
      labelAngle=0, # etiquetas horizontales
    )
  ),
  y=alt.Y(
    'numhogares:Q',
    title='Número de hogares',
    axis=alt.Axis(format='.0s')
  ),
  tooltip=['numpersonas','numhogares']
).properties(
  title="Distribución del tamaño del hogar",
  width=700, # longitud eje horizontal 
  height=400
)

chart
```

Este gráfico es una distribución estadística: la forma en la que se reparten los datos. En este caso, la mayoría de los hogares tienen entre 2 y 5 personas. Note que las barras del gráfico, vistas como un todo, parecen una campana deformada, como si la hubieran martillado.

Hay otra forma de presentar estos datos: como porcentajes. Si dividimos el número de hogares que hay en cada grupo según la cantidad de miembros por el número total de hogares (2.780.237), obtenemos la porción que representan. Llamamos a esta representación porcentual la **frecuencia relativa** comúnmente. 

```{code-cell}
hogarestotales = sum(resumen['numhogares'])
print(f'Hay {hogarestotales} hogares en total.')
resumen['porcentaje'] = resumen['numhogares']/hogarestotales

# configurar por defecto la visualización de decimales (5 dígitos)
pd.options.display.float_format = '{:.5f}'.format

resumen
```

El 11,30% de hogares es de 1 miembro; el 15,52%, de 2; 19,31%, de 3; 22,80%, de 4; etcétera. Podemos graficar estos porcentajes:

```{code-cell}
chart = alt.Chart(resumen).mark_bar(
    size=20   # controla el grosor de las barras
).encode(
  x=alt.X(
    'numpersonas:O',
    title='Número de personas en el hogar',
    axis=alt.Axis(labelAngle=0)
  ),
  y=alt.Y(
    'porcentaje:Q',
    title='Frecuencia relativa',
    axis=alt.Axis(format='.0s') # compacto K
  ),
  tooltip=['porcentaje','numhogares']
).properties(
  title="Distribución relativa del tamaño del hogar",
  width=700, 
  height=400
)

chart
```

Como nota, el gráfico conserva su forma; esto es porque solo es una forma diferente de presentar la misma información. Lo que mostramos en el gráfico de arriba es la frecuencia relativa, es decir, la porción de hogares que hay en cada grupo según la cantidad de miembros por el número total de hogares.

```{note}
La información es el significado que les damos a los datos. En nuestro análisis, cada fila de la tabla empleada es un dato y los volvimos información al analizar la distribución.
```

(la-frecuencia-como-probabilidad)=
## La frecuencia como probabilidad

Anteriormente dividimos el número de hogares según su tamaño por el número total de hogares para obtener la frecuencia relativa. Es decir, cuántos hogares de un miembro había para el total, cuántos de 2 para el total, cuántos de 3 para el total, etc. Dividimos la cantidad de hogares que cumplen una condición por el total de hogares observados. En este apartado veremos cómo esa frecuencia relativa puede convertirse en una probabilidad cuando planteamos una elección al azar.

La **frecuencia** es un conteo; la **frecuencia relativa** divide ese conteo para el total de observaciones. Si el experimento consiste en escoger uniformemente uno de los hogares censados, el **espacio muestral** es el conjunto de esos hogares. El evento «tiene tres miembros» reúne los hogares que cumplen esa condición, y su frecuencia relativa es exactamente la probabilidad de seleccionarlo en ese experimento.

Consideremos otro ejemplo: si lanzamos un dado justo, sus seis caras tienen la misma probabilidad. Por eso la probabilidad de obtener un 2 es $1/6$. Si lo lanzamos varias veces, la **frecuencia relativa observada** de los doses puede diferir de $1/6$; los datos nos sirven para examinar si el modelo del dado justo es razonable.

En el censo contamos 314.250 hogares de un miembro entre 2.780.237 hogares. Su frecuencia relativa es $314.250/2.780.237\approx11{,}30\%$: aproximadamente 113 de cada 1000. Si seleccionamos **uniformemente un hogar de ese censo**, la probabilidad de que tenga un miembro es también 11,30 %. Para hablar de un hogar de otro año o de una muestra diferente, usaríamos la frecuencia censal como referencia, no como garantía de que la probabilidad seguirá igual.

La distinción es importante: una frecuencia relativa describe lo observado; una probabilidad pertenece a un experimento o modelo definido. En la elección uniforme de un hogar censado, ambas coinciden.

La distribución de tamaños de los hogares nos muestra cómo se reparten los datos. Para convertirla en una afirmación sobre probabilidades, debemos precisar **qué hogar podríamos elegir** y **cómo lo elegiríamos**.

```{admonition} Resumen
:class: important

Hemos aprendido qué es una distribución de datos: la forma en la que estos datos están repartidos. También podríamos pensar en estas distribuciones como las ubicaciones que ocupan los datos de forma conceptual, que puede intuirse de forma gráfica.
Además, vimos que una frecuencia relativa coincide con una probabilidad cuando escogemos uniformemente un elemento del conjunto observado.
```

En los próximos capítulos profundizaremos en estos conceptos. Por ahora, quédese con la pregunta que conecta datos y probabilidad: ¿qué resultado se elige y con qué regla?

En el siguiente capítulo usaremos esta distribución para pensar en la inferencia. Después formalizaremos la probabilidad y construiremos funciones para describir distintos fenómenos aleatorios.
