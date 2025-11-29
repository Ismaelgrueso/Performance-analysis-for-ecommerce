# Shipping Delays Analysis for e-commerce

Análisis de los retrasos en envíos y su impacto en la satisfacción del cliente usando el dataset público de **Olist** (marketplace de e‑commerce en Brasil). El cuaderno conecta métricas logísticas (puntualidad de entrega) con las valoraciones que dejan los clientes.

## Dataset

Proyecto basado en el *Brazilian E-commerce Public Dataset by Olist*.  
Tablas principales utilizadas:

- `olist_orders_dataset.csv` – Fechas de pedido, envío y entrega.
- `olist_order_items_dataset.csv` – Detalle de ítems por pedido.
- `olist_order_reviews_dataset.csv` – Valoraciones (1–5 estrellas).
- `olist_products_dataset.csv` – Categoría de producto.

## Qué hace el cuaderno

En el cuaderno principal (`notebooks/shipping_delays_analysis.ipynb`):

1. Carga y limpieza de los datos (fechas, nulos, tipos).
2. Cálculo de indicadores de retraso (`delivery_delay_days`, `is_late`).
3. Agregación por categoría de producto: % de pedidos retrasados y review media.
4. Visualización tipo regresión lineal para detectar:
   - Categorías con buen rendimiento (pocos retrasos, buena nota).
   - Categorías críticas (muchos retrasos y baja valoración).


## Cómo reutilizarlo

Para usar este análisis con tus propios datos de e‑commerce:

- Sustituye los CSV de Olist por tus ficheros de pedidos, envíos y reviews.
- Ajusta en el cuaderno los nombres de columnas (fechas, categoría, rating).
- Vuelve a ejecutar para ver tus categorías críticas y su impacto en la valoración.

## Créditos

- Datos: **Brazilian E-commerce Public Dataset by Olist**.
- Análisis y cuaderno: Ismael Grueso.
