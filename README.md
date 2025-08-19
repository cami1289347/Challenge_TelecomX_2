# Challenge_TelecomX_2
Este proyecto se centra en el análisis de datos de una compañía de telecomunicaciones para predecir la evasión de clientes (Churn) y desarrollar estrategias de retención basadas en hallazgos basados en datos.

El principal objetivo fue identificar los factores clave que influyen en la decisión de los clientes de cancelar su servicio y construir modelos de aprendizaje automático capaces de predecir la evasión con alta precisión.

Preparación de Datos: Se realizó una limpieza exhaustiva del conjunto de datos, incluyendo:

- Manejo de valores faltantes y conversión de tipos de datos.
- Codificación One-Hot para variables categóricas.
- Estandarización de datos para asegurar que las variables numéricas tengan la misma escala, un paso crucial para modelos como la Regresión Logística.

Manejo del Desbalance de Clases: Se aplicó la técnica SMOTE (Synthetic Minority Over-sampling Technique) en el conjunto de entrenamiento para balancear la clase minoritaria (Churn), evitando que los modelos ignoren a los clientes que evaden.

Modelos de Aprendizaje Automático: Se construyeron y evaluaron tres modelos de clasificación:
- Regresión Logística: Un modelo lineal que es sensible a la escala de los datos.
-Random Forest: Un modelo basado en árboles, conocido por su capacidad para capturar relaciones complejas.
-KNN (K-Nearest Neighbors): Un modelo basado en la distancia que requiere datos estandarizados.

Evaluación y Análisis: Se utilizaron métricas clave como la Exactitud (Accuracy), Precisión, Recall y el F1-score, además de la Matriz de Confusión, para evaluar el rendimiento de cada modelo

Cómo Usar este Repositorio:

Clona el repositorio: git clone [URL_DEL_REPOSITORIO]

Abre el archivo TelecomX_LATAM2.ipynb en tu entorno de desarrollo (Jupyter, VS Code, Google Colab).
Si en caso lo subas a Google Colab también tienes que subir en archivos el archivo df_estandarizado.csv
Ejecuta las celdas secuencialmente para replicar el análisis completo.

Lucia Moran.
