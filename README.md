# Datos abiertos de arriendo y alquiler de vivienda en Portugal
*Open rent housing data for Portugal*

[Español](#español) · [English](#english)

## Español

Datos abiertos de Aptología (https://www.aptologia.com), con licencia **CC BY 4.0**. Datos abiertos de arriendo y alquiler de vivienda en Portugal. Hay 75 estudios de origen y **cada fila trae `estudio_url`**, el enlace al estudio exacto en aptologia.com. El archivo `ESTUDIOS.csv` lista todos los estudios del repositorio con su título y periodo.

| Archivo | Contenido | Filas | Columnas |
|---|---|---|---|
| `data/avisos_duplicados.csv` · `.parquet` | Avisos duplicados e inmuebles únicos | 2 | `lugar`, `operacion`, `avisos`, `inmuebles_unicos`, `copias`, `inmuebles_repetidos`, `inmuebles_multisitio`, `pais`, `estudio_url`, `periodo` |
| `data/barrios_mas_baratos_y_caros.csv` · `.parquet` | Barrios más baratos y más caros por ciudad | 13 | `ciudad`, `barrio`, `operacion`, `n`, `mediana_local`, `mediana_m2_local`, `moneda`, `pais`, `estudio_url`, `periodo` |
| `data/comparaciones_alquiler.csv` · `.parquet` | Comparaciones de alquiler entre lugares (una fila por lugar, sin repetir) | 4 | `lugar`, `pais`, `operacion`, `n`, `mediana_usd`, `mediana_m2_usd`, `mediana_ppa`, `estudio_url`, `periodo` |
| `data/dueno_directo.csv` · `.parquet` | Alquiler directo con el dueño frente a inmobiliaria | 4 | `lugar`, `operacion`, `grupo`, `n`, `mediana_local`, `moneda`, `pais`, `estudio_url`, `periodo` |
| `data/indice_precios.csv` · `.parquet` | Índice de precios: mediana, cuartiles y precio por m² por tipo de inmueble | 45 | `lugar`, `operacion`, `tipo`, `n`, `mediana_local`, `p25_local`, `p75_local`, `mediana_usd`, `mediana_m2_local`, `moneda`, `pais`, `estudio_url`, `periodo` |
| `data/precio_por_habitaciones.csv` · `.parquet` | Precio mediano según número de habitaciones | 12 | `lugar`, `operacion`, `habitaciones`, `n`, `mediana_local`, `mediana_usd`, `moneda`, `pais`, `estudio_url`, `periodo` |
| `data/precio_por_tamano.csv` · `.parquet` | Precio mediano y por m² según rango de área | 13 | `lugar`, `operacion`, `rango_m2`, `n`, `mediana_local`, `mediana_m2_local`, `mediana_usd`, `moneda`, `pais`, `estudio_url`, `periodo` |
| `data/prima_amoblado.csv` · `.parquet` | Prima de amoblado | 10 | `lugar`, `grupo`, `n`, `mediana_local`, `mediana_m2_local`, `moneda`, `pais`, `estudio_url`, `periodo` |
| `data/rentabilidad_bruta.csv` · `.parquet` | Rentabilidad bruta del alquiler (arriendo por m² frente a venta por m²) | 30 | `lugar`, `n_arriendo_m2`, `mediana_arriendo_m2_usd`, `n_venta_m2`, `mediana_venta_m2_usd`, `rentabilidad_bruta_pct`, `pais`, `estudio_url`, `periodo` |
| `data/tiempo_publicado.csv` · `.parquet` | Días que permanece publicado un aviso | 2 | `lugar`, `operacion`, `n_retirados`, `mediana_dias`, `p25_dias`, `p75_dias`, `pct_7d`, `pct_30d`, `pais`, `estudio_url`, `periodo` |

Cada tabla está en CSV (UTF-8) y en Parquet.

### Columnas
- `estudio_url`: URL del estudio exacto en aptologia.com / exact study URL on aptologia.com
- `periodo`: periodo de los datos / reference period
- `pais`: país / country
- `lugar`: lugar (barrio, ciudad o país) / place
- `n`: avisos únicos en la muestra / unique listings in the sample
- `mediana_local`: mediana del precio pedido en moneda local / median asking price, local currency
- `mediana_usd`: mediana en dólares / median in US dollars
- `mediana_m2_local`: mediana por m² en moneda local / median per m², local currency
- `mediana_ppa`: mediana ajustada por poder de compra (dólares internacionales) / PPP-adjusted median
- `moneda`: código de moneda / currency code
- `operacion`: alquiler o venta / rent or sale
- `rentabilidad_bruta_pct`: rentabilidad bruta anual en % / annual gross yield, %

### Metodología
Los precios salen de avisos públicos de arriendo y venta (precios pedidos, no de cierre). Se publican medianas, y una cifra solo aparece con al menos 30 avisos únicos (100 para ciudades y países en los indicadores generales). Detalle: https://www.aptologia.com/datos/metodologia

### Estudios de ejemplo
- https://www.aptologia.com/estudios/avisos-duplicados-alquiler-lisboa-portugal
- https://www.aptologia.com/estudios/avisos-duplicados-alquiler-portugal
- https://www.aptologia.com/estudios/barrios-mas-baratos-y-caros-alquiler-lisboa-portugal
- https://www.aptologia.com/estudios/comparar-alquiler-alcala-co-vs-lisboa-pt
- https://www.aptologia.com/estudios/comparar-alquiler-alemania-vs-portugal

### Cómo citar
Fuente: Aptología, https://www.aptologia.com/estudios (CC BY 4.0). Incluye el archivo `CITATION.cff`. Cuando uses una cifra, enlaza el `estudio_url` de su fila.

## English

Open data from Aptología (https://www.aptologia.com), licensed **CC BY 4.0**. Open rent housing data for Portugal. It draws on 75 source studies and **every row carries `estudio_url`**, the link to the exact study on aptologia.com. `ESTUDIOS.csv` lists every study in this repository with its title and period.

| File | Content | Rows |
|---|---|---|
| `data/avisos_duplicados.csv` · `.parquet` | Duplicate listings and unique properties | 2 |
| `data/barrios_mas_baratos_y_caros.csv` · `.parquet` | Cheapest and most expensive neighborhoods by city | 13 |
| `data/comparaciones_alquiler.csv` · `.parquet` | Rent comparison figures per place (one row per place, no repeats) | 4 |
| `data/dueno_directo.csv` · `.parquet` | Direct-from-owner rent versus agency | 4 |
| `data/indice_precios.csv` · `.parquet` | Price index: median, quartiles and price per m² by property type | 45 |
| `data/precio_por_habitaciones.csv` · `.parquet` | Median price by number of bedrooms | 12 |
| `data/precio_por_tamano.csv` · `.parquet` | Median price and price per m² by size range | 13 |
| `data/prima_amoblado.csv` · `.parquet` | Furnished premium | 10 |
| `data/rentabilidad_bruta.csv` · `.parquet` | Gross rental yield (rent per m² versus sale price per m²) | 30 |
| `data/tiempo_publicado.csv` · `.parquet` | Days a listing stays posted | 2 |

Each table ships as CSV (UTF-8) and Parquet.

### Methodology
Prices come from public rent and sale listings (asking prices, not closing prices). Medians are published, and a figure only appears with at least 30 unique listings (100 for cities and countries in the general indicators). Details: https://www.aptologia.com/datos/metodologia

### How to cite
Source: Aptología, https://www.aptologia.com/estudios (CC BY 4.0). See `CITATION.cff`. When you use a figure, link the `estudio_url` of its row.

Datos y estudios / Data and studies: https://www.aptologia.com/estudios
