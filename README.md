# 📊 Insights de ventas y pronóstico de ventas futuras

> Análisis de **122,002 registros de ventas** con Python, SQL y Power BI: segmentación de 349 productos con K-Means y pronóstico a 12 semanas con intervalo de 95 % para dos marcas.

Proyecto de empresa aliada de la Profesión Científico de Datos (EBAC), con una compañía de productos de limpieza y cuidado de la ropa.
Autor: **Osvaldo Adrián Desales García**

![Dashboard en Power BI](images/dashboard_resumen.png)

## 🎯 Objetivo
Entender qué se vende, dónde y cómo evoluciona; segmentar el portafolio de productos y pronosticar las ventas de **Vanish** y **Lysol** para priorizar la inversión comercial, depurar el portafolio y planear inventario.

## 🗂️ Datos
- 122,002 registros de ventas semanales por producto y región (ene 2022 – jul 2023).
- 5 tablas en modelo estrella: `FACT_SALES` y las dimensiones `DIM_PRODUCT`, `DIM_SEGMENT`, `DIM_CATEGORY` y `DIM_CALENDAR`.
- ⚠️ Los datos pertenecen a una empresa aliada y **no se publican** (ver `data/README.md`).

## 🛠️ Herramientas
Python (pandas, NumPy, Matplotlib, Seaborn, scikit-learn, statsmodels) | SQL (SQL Server; el notebook replica las consultas en SQLite) | Power BI | Jupyter

## 🔍 Proceso
1. **Limpieza y transformación:** 2 productos sin código eliminados, nulos de atributos marcados como "NO ESPECIFICADO", revisión de duplicados (0 encontrados) y estandarización de textos, fechas y ventas.
2. **Consolidación sin perder ni duplicar ventas:** uniones con `validate="m:1"` y verificación con `assert` de que se mantienen las 122,002 filas, sin ventas huérfanas.
3. **Análisis exploratorio (EDA):** distribución de ventas, marcas, segmentos, regiones y tendencia mensual.
4. **Segmentación con K-Means:** 4 grupos de producto sobre 349 productos (ventas, unidades, precio, promedio y semanas con venta).
5. **SQL:** consultas de negocio sobre el modelo estrella; los resultados coinciden con el análisis en Python.
6. **Dashboard en Power BI:** modelo estrella, KPIs, filtros, tooltips, drill through y simulador de escenarios.
7. **Pronóstico:** validación con las últimas 12 semanas como prueba y validación cruzada temporal para elegir el modelo.

## 📊 Resultados

**Dónde están las ventas**
- 9.7 % de los registros concentra 62.7 % de las ventas (mediana 53 vs. media 263 por registro).
- **Cloralex** concentra 48.8 % de las ventas y **Vanish** es la 2.ª marca (19.6 %). El segmento Bleach pesa 68.7 %.
- El Área 4 es la mayor oportunidad: la región que más vende vende aprox. 1.75 veces lo que la más baja.
- El promedio semanal de ventas **creció 6.9 %** en 2023 frente a 2022.

![Ventas por marca y segmento](images/02_ventas_marca_segmento.png)

**Segmentación de productos (K-Means, k = 4)**

| Segmento | Productos | % de las ventas |
|---|---|---|
| Estrellas | 135 | 74.5 % |
| Sólidos | 106 | 25.3 % |
| Secundarios | 46 | 0.2 % |
| Cola larga | 62 | ≈ 0 % |

El 39 % de los productos genera el 74.5 % de las ventas.

![Clusters de productos](images/07_clusters.png)

**Pronóstico a 12 semanas** (MAPE; el modelo se eligió por menor error en validación cruzada)

| Marca | Modelo elegido | MAPE prueba | MAPE validación cruzada |
|---|---|---|---|
| Vanish | ARIMA(3,1,0) con log | 12.0 % | 6.0 % |
| Lysol | Promedio móvil de 4 semanas | 11.6 % | 7.3 % |

- **Vanish:** ≈ 15,400 por semana (intervalo 95 % en la semana 12: 11.6 mil – 20.7 mil).
- **Lysol:** nivel estable de aprox. 337 por semana (intervalo 264 – 409).
- En Lysol, tras el pico inicial de 2022, los modelos simples superaron a ARIMA.

![Pronóstico a 12 semanas](images/08_pronostico_12_semanas.png)

## 💡 Recomendaciones
1. **Proteger las Estrellas:** disponibilidad, exhibición y precio de los productos que sostienen 74.5 % de la venta.
2. **Depurar la cola del portafolio:** revisar los 108 productos Secundarios y de Cola larga (relanzar con apoyo o descontinuar).
3. **Crecer Vanish Sólidos:** precio alto y presencia constante, con espacio para ganar volumen.
4. **Plan para el Área 4:** replicar las prácticas de las Áreas 2 y 5.
5. **Planear inventario con el pronóstico** y reentrenarlo cada semana.

## ⚠️ Límites
- Solo 80 semanas de historia y sin variables explicativas (promociones, precio, festividades).
- El modelo acierta el nivel, no los picos puntuales.
- La ventana de prueba de 12 semanas es corta y ruidosa.

## 🚀 Siguientes pasos
Ampliar la historia a más de 3 años y probar SARIMA con ciclo anual, incorporar promociones y precio (ARIMAX o gradient boosting) y pronosticar por región y segmento.

## 📁 Estructura del repositorio
- `Proyecto_empresa_aliada_Entrega_Final.ipynb`: notebook completo del proyecto.
- `presentaciones/`: presentación final (PPTX).
- `images/`: capturas del dashboard y gráficos del análisis.
- `data/`: ver nota sobre los datos.

## ▶️ Cómo ejecutarlo
```bash
pip install -r requirements.txt
jupyter notebook
```
Coloca los archivos de datos en `data/` y ejecuta el notebook completo.

## 👤 Autor
Osvaldo Adrián Desales García · [LinkedIn](https://www.linkedin.com/in/osvaldo-desales-data-science) · [GitHub](https://github.com/OsvaldoDesales) · [Kaggle](https://www.kaggle.com/osvaldodesales)
