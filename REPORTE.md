# Reporte — Agrupación (clustering): segmentación de clientes (cliente_tienda.csv)

Notebook: [`cliente_tienda.ipynb`](./cliente_tienda.ipynb)

## Justificación del algoritmo
Se eligió **K-Means** porque el dataset (Edad, Ingreso Anual, % de Gasto) tiene pocas dimensiones y la gráfica de dispersión inicial muestra agrupaciones visuales compactas y aproximadamente esféricas, condición ideal para K-Means. Además, K-Means es rápido, escalable y de fácil interpretación de negocio (segmentación de clientes por marketing).

## Diseño del modelo (paso a paso)
1. Carga de `cliente_tienda.csv` (200 clientes) y renombrado de columnas.
2. Gráfica de dispersión Ingreso Anual vs. % de Gasto (comportamiento de los datos).
3. Selección de variables (`Edad`, `IngresoAnual`, `PctGasto`) y escalado estándar (K-Means es sensible a escala).
4. Búsqueda del número óptimo de clusters (k) evaluando `k = 2..10` con método del codo (inercia) y coeficiente de silueta.
5. Selección de `k` final = 6 (máximo coeficiente de silueta).
6. Entrenamiento final de K-Means con `k=6` y asignación de cluster a cada cliente.

## Optimización del modelo
- **Métrica usada:** coeficiente de silueta (silhouette score).
- **Búsqueda de hiperparámetro:** barrido de `k` de 2 a 10.
- **Resultado:** `k = 6` con silhouette score = **0.4284**, el mejor balance entre cohesión intra-cluster y separación inter-cluster.

## Gráficas generadas e interpretación
- `clu_dispersion.png` — dispersión inicial (Ingreso vs. % Gasto), muestra agrupaciones visuales naturales.
- `clu_optimizacion_k.png` — curva de codo (inercia) y curva de silueta para determinar `k`.
- `clu_clusters_finales.png` — clientes coloreados por cluster final, con centroides marcados.
- `clu_silueta.png` — gráfica de silueta por muestra, valida la cohesión de cada cluster.

**Interpretación:** los 6 clusters representan segmentos de clientes claramente diferenciables por combinación de ingreso y gasto (p. ej. ingreso alto/gasto alto = objetivo prioritario de marketing; ingreso alto/gasto bajo = clientes ahorradores; ingreso bajo/gasto alto = clientes de riesgo o impulsivos), útiles para diseñar estrategias de marketing diferenciadas por segmento.

## Enlace al repositorio
`https://github.com/<TU-USUARIO>/evaluacion-remedial-ml` (actualizar tras subir el repo — ver README raíz).
