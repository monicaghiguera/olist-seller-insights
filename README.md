# Olist Seller Insights

Análisis exploratorio del marketplace Olist (Brasil) para entender el perfil de los vendedores: de dónde vienen, qué segmentos predominan, cómo se distribuyen geográficamente y cómo se relacionan con sus ventas.

## Objetivo

Responder 4 preguntas de negocio sobre los sellers de Olist:

1. ¿De qué canales llegan los sellers?
2. ¿Qué segmentos de negocio predominan?
3. ¿Cómo se distribuyen geográficamente?
4. ¿Qué relación hay entre el tipo de seller y sus ventas?

## Datos

- **Fuente**: [Kaggle — Olist Brazilian E-Commerce](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **Tablas**: `marketing_qualified_leads`, `closed_deals`, `sellers`, `orders`, `order_items`
- **Periodo**: 2016-2018
- **Filas**: 99.441 pedidos, 112.650 ítems, 3.095 sellers, 842 deals cerrados, 8.000 leads

## Estructura del repo

```
├── data/
│   └── sellers_con_deal.csv       # tabla base del dashboard (380 sellers)
├── notebooks/
│   └── notebook-olist.ipynb       # análisis completo
├── plantillas/
│   ├── proceso_eda.md             # proceso de EDA reutilizable
│   └── snippets.md                # chuleta de sintaxis pandas
└── README.md
```

## Metodología

1. Carga y validación de relaciones entre tablas (`issubset`, `indicator`, cardinalidad).
2. Calidad de datos (nulos, duplicados, tipos, valores imposibles, outliers).
3. Limpieza (8 fechas a datetime, 4 columnas casi vacías descartadas, `origin` imputado como "unknown").
4. Merges: `sellers` + `closed_deals` + `marketing_qualified_leads` → `sellers_full`; filtrado a los 380 sellers con deal → `sellers_con_deal`; merge con `order_items` para ventas totales → `sellers_con_ventas`.
5. Análisis de las 4 preguntas de negocio.

## Hallazgos

### ¿De qué canales llegan los sellers?
La mayoría llegan por búsqueda: organic_search (113) y paid_search (101) suman el 56% de los sellers. Hay un 22% que quedó como "unknown" (los 60 nulos que imputamos). Social y direct_traffic aportan un 8% cada uno, y el resto (referral, email, other, display) son residuales. Vamos, que la búsqueda es claramente el canal principal.

### ¿Qué segmentos predominan?
No hay un segmento que destaque por encima del resto. Los 6 primeros (health_beauty, home_decor, household_utilities, construction_tools, audio_video_electronics y car_accessories) concentran casi el 60% de los sellers, pero van muy igualados entre ellos (entre 30 y 45 sellers cada uno). Después hay una cola larga de segmentos pequeños.

### ¿Cómo se distribuyen geográficamente?
Muy concentrados en São Paulo: SP tiene 232 de los 380 sellers (61%). Si sumamos los 5 estados top (SP, PR, MG, RJ, SC) llegamos al 88%. El resto de Brasil está poco representado, con estados que tienen 1 o 2 sellers. La distribución geográfica es muy desigual.

### ¿Qué relación hay entre el tipo de seller y sus ventas?
Los reseller (287 sellers) venden más en conjunto que los manufacturer (90): media de 2.084 vs 860, y un máximo de 113.629 vs 8.599. Pero si miramos la mediana, la cosa cambia: 587 vs 410, mucho más cerca. Eso significa que la diferencia está en unos pocos reseller que venden muchísimo, no en el seller típico. En ambos casos la media es muy superior a la mediana, así que la distribución está muy sesgada hacia arriba. Para comparar de forma justa hay que usar la mediana, no la media.

## Dashboard

[Ver dashboard interactivo en Tableau Public](https://public.tableau.com/app/profile/m.nica.garc.a.higuera/viz/OlistSellerInsights/OilistSellerInsights?publish=yes)

## Limitaciones

- Solo 380 de los 3.095 sellers tienen deal cerrado (los datos de marketing y segmento solo están para esos).
- 462 deals cerrados tienen un `seller_id` que no está en `sellers` (probablemente sellers que no se activaron).
- La distribución de ventas está muy sesgada; la media no es representativa.
- Los datos de `declared_monthly_revenue` son declarados por los propios sellers y la mayoría declara 0.


## Herramientas

Python (pandas), Jupyter Notebook, Tableau Public.
