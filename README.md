# Proyecto: Análisis y Predicción de Costos Médicos

## Descripción General
Este proyecto busca analizar y predecir los costos médicos de beneficiarios de seguros de salud utilizando técnicas de **Análisis Exploratorio de Datos (EDA)** y **Aprendizaje Automático (Machine Learning)**. A través de este análisis, se identifican los factores más críticos que influyen en el encarecimiento de los seguros médicos (como el tabaquismo, la edad y el índice de masa corporal).

## Motivo y Finalidad del Proyecto
* **Motivo:** En el sector de los seguros de salud, el riesgo no se distribuye equitativamente. Algunos pacientes incurren en costos extremadamente altos debido a factores de estilo de vida predecibles. El motivo de este análisis es descubrir cuáles son esos factores.
* **Finalidad:** La finalidad del modelo predictivo (Bosque Aleatorio) es poder estimar, con base en el perfil de un nuevo cliente (edad, número de hijos, si fuma o no, etc.), cuál será su facturación médica. Esta estimación es crucial para las compañías aseguradoras a la hora de calcular pólizas justas, equilibrar el riesgo y predecir los fondos necesarios para cubrir los siniestros anuales.

## Estructura de Carpetas

El proyecto está organizado bajo los estándares de ciencia de datos para garantizar limpieza y modularidad:

* **`dataset/`**: Contiene el archivo original de datos (`insurance.csv`).
* **`data_wrangling/`**: Contiene el código de limpieza, transformación y codificación de los datos categóricos. Es el primer paso para preparar los datos.
* **`EDA/`** *(Exploratory Data Analysis)*: Contiene el análisis exploratorio, donde se generan las métricas iniciales y las visualizaciones.
* **`graficas/`**: Carpeta donde se exportan y almacenan las visualizaciones generadas por el modelo en formato `.png` para fácil acceso y presentación.
* **`modelos/`**: Contiene el entrenamiento, predicción y evaluación del modelo de Machine Learning (`RandomForestRegressor`).

## Tecnologías Utilizadas
* **Lenguaje:** Python
* **Análisis y Manipulación de Datos:** Pandas, NumPy
* **Visualización:** Matplotlib, Seaborn
* **Aprendizaje Automático:** Scikit-Learn

## Modelo Predictivo
El algoritmo seleccionado es el **Bosque Aleatorio (Random Forest Regressor)**. 
Se eligió este modelo debido a la naturaleza segmentada de los datos (la enorme diferencia binaria entre fumadores y no fumadores) y la presencia de relaciones no lineales. Los algoritmos basados en árboles de decisión resultan excepcionalmente buenos para segmentar datos con umbrales tan marcados y lidiar con la distribución fuertemente asimétrica de los costos médicos.

### Rendimiento del Modelo:
* **R² (Coeficiente de Determinación):** ~0.88 (El modelo explica el 88% del comportamiento de los costos, un rendimiento sumamente alto).
* **RMSE (Error Cuadrático Medio Raíz):** ~4,700 dólares.
