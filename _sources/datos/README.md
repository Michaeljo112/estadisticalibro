---
orphan: true
---

# Resumen de hogares del censo ecuatoriano de 2022

`hogares_ecuador_2022_resumen.csv` reproduce la tabla de tamaños de hogar construida en [el capítulo 2](../cap2.md) a partir del [archivo de población del libro](https://github.com/Michaeljo112/estadisticalibro/releases/download/popec22/popec22.parquet). El capítulo conserva los registros con `INH > 0`, agrupa los registros de personas por hogar y toma el máximo de `P00` como número de personas del hogar. Luego cuenta los hogares de cada tamaño. El total resultante es 2.780.237.

El CSV incluye tamaños de 1 a 34. Los tamaños no observados aparecen con un conteo de cero para facilitar el cálculo y el gráfico de la función discreta. Son conteos agregados; no contiene registros individuales.
