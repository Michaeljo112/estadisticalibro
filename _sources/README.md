---
orphan: true
---

# Estadística

Libro de estadística de Michael Peñafiel, escrito con Jupyter Book. Los capítulos fuente están en los archivos `*.md` de la raíz y su orden está en `_toc.yml`.

## Ejecutar localmente

Desde la raíz del repositorio, con Python instalado:

```powershell
python -m pip install -r requirements.txt
jupyter-book build .
python -m http.server 8000 --directory _build/html
```

Abra `http://localhost:8000` para leer el libro. La construcción ejecuta celdas que consultan archivos públicos, por lo que necesita conexión a Internet.

## Datos del libro

| Datos | Dónde están | Uso |
|---|---|---|
| Resumen de tamaños de hogar de Ecuador 2022 | [`datos/hogares_ecuador_2022_resumen.csv`](datos/hogares_ecuador_2022_resumen.csv) | Tabla pequeña derivada para el capítulo de funciones de probabilidad; su procedimiento está en [`datos/README.md`](datos/README.md). |
| Microdatos censales usados en los primeros capítulos | [Archivo Parquet en un Release del proyecto](https://github.com/Michaeljo112/estadisticalibro/releases/download/popec22/popec22.parquet) | Se descargan al ejecutar los capítulos; el archivo pesa aproximadamente 115 MB. |
| Indicadores de pobreza parroquial | [Archivo Excel del proyecto original](https://github.com/Michaeljo112/Estimando-la-pobreza-parroquial) | Introducción a los datos y las gráficas. |
| Sesiones de compra | [UCI Online Shoppers Purchasing Intention](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset) | Bernoulli y binomial. |
| Viajes en taxi de enero de 2024 | [NYC TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) | Poisson, exponencial y uniforme. |
| Estaturas medidas en 2017–2018 | [NHANES Body Measures](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/BMX_J.htm) y [Demographics](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/DEMO_J.htm) | Aproximación normal. |

El libro lee los conjuntos externos desde sus fuentes indicadas; no redistribuye copias de esos archivos.
