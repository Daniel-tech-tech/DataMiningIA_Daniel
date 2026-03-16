# DataMiningIA_Daniel
# Proyecto de Análisis de Datos: Ventas de Productos

## 1. Objetivo del proyecto

El objetivo de este proyecto es analizar un conjunto de datos de ventas para identificar patrones, relaciones entre variables y factores que influyen en el total de ingresos generados por los productos.

## 2. Pregunta central

¿Qué factores influyen más en el total de ventas de los productos?

## 3. Fuente de los datos

El dataset utilizado fue un conjunto de datos sintético de ventas con **500 registros**, creado para fines de análisis.
Las variables incluidas en el dataset son:

* ID_Venta
* Fecha
* Producto
* Categoría
* Cantidad
* Precio_Unitario
* Total
* Ciudad
* Método_Pago

## 4. Proceso de limpieza de datos

Antes de realizar el análisis, se llevó a cabo un proceso de preparación de los datos:

* Verificación de **valores faltantes**.
* Eliminación de **registros duplicados**.
* **Estandarización de formatos de fecha**.
* Revisión de **decimales y valores numéricos**.
* Normalización de **categorías y nombres de variables**.

El dataset limpio fue guardado para su análisis en formato **Excel**.

## 5. Técnicas de minería de datos aplicadas

Para el análisis se aplicaron técnicas de **regresión** para identificar la relación entre variables numéricas.

Variables analizadas:

* Variable dependiente: **Total de ventas**
* Variables independientes: **Cantidad y Precio_Unitario**

También se realizaron **visualizaciones exploratorias** para identificar patrones en los datos.

## 6. Visualizaciones realizadas

Se generaron diferentes tipos de gráficos para explorar los datos:

* **Gráfico de dispersión** para analizar la relación entre precio y total de ventas.
  <img width="538" height="417" alt="image" src="https://github.com/user-attachments/assets/e9d7c084-dab4-48e6-a565-15a33824951f" />
  
Interpretación:

•	Se observa una relación positiva clara entre el precio unitario y el total de la venta.
•	Cuando el precio aumenta, el total también aumenta.

Insight accionable:

•	Los productos de mayor precio generan mayores ingresos.
•	La empresa podría promocionar productos premium para aumentar las ventas.


* **Boxplot** para comparar la variabilidad de ventas entre categorías.
  <img width="593" height="449" alt="image" src="https://github.com/user-attachments/assets/fe149757-c604-49c9-9d91-732e0afb076a" />

Interpretación:

•	Las categorías Tecnología y Audio muestran ventas más altas en comparación con Accesorios.
•	También presentan mayor variabilidad en el total de ventas.

Insight accionable:

•	Se podría priorizar inventario y promoción de productos tecnológicos, ya que generan más ingresos.


* **Mapa de calor** para analizar la correlación entre variables.
  <img width="621" height="532" alt="image" src="https://github.com/user-attachments/assets/9485e0ae-f59d-4512-9ed4-43b7ed0d427f" />

Interpretación:

•	Precio_Unitario y Total tienen una correlación fuerte (~0.73).
•	Cantidad y Total también muestran una relación moderada (~0.63).
•	Cantidad y Precio casi no tienen relación.

Insight accionable:

•	Para aumentar ingresos se puede:
vender más unidades, vender productos con mayor precio promedio.



## 7. Resultados obtenidos

Los resultados muestran que:

* Existe una **relación positiva entre el precio unitario y el total de ventas**.
* La **cantidad de productos vendidos** también influye en el total de ingresos.
* Algunas categorías, especialmente **Tecnología**, generan mayores ingresos.

## 8. Conclusiones

El análisis permitió identificar que el **precio unitario y la cantidad vendida son los principales factores que influyen en el total de ventas**.
Los productos tecnológicos presentan mayores ingresos en comparación con otras categorías.

## 9. Limitaciones del análisis

Este análisis presenta algunas limitaciones:

* El dataset es **sintético**, por lo que no representa un mercado real.
* No se incluyeron variables adicionales como **descuentos, promociones o temporadas**.
* El análisis se basó en un número limitado de variables.

## 10. Recomendaciones futuras

Para mejorar el análisis se recomienda:

* Incluir **más variables de negocio**, como promociones o campañas de marketing.
* Analizar **tendencias temporales** de ventas.
* Aplicar otras técnicas de minería de datos como **clustering o clasificación**.
* Utilizar **datasets reales** para obtener conclusiones más precisas.
