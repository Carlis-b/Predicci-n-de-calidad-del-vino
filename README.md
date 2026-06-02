Predicción de Calidad del Vino (Core)
Este proyecto tiene como objetivo predecir la calidad de los vinos tintos utilizando técnicas de clasificación supervisada basadas en características fisicoquímicas.
El conjunto de datos utilizado corresponde al Wine Quality Dataset, que contiene información sobre propiedades químicas del vino y una calificación de calidad otorgada por expertos.

Objetivos
-	Realizar análisis exploratorio de datos (EDA).
-	Identificar variables relevantes para la calidad del vino.
-	Aplicar técnicas de preprocesamiento.
-	Entrenar y comparar distintos modelos de clasificación.
-	Evaluar el desempeño mediante métricas de clasificación.

Dataset
Variables principales:
•	Fixed Acidity
•	Volatile Acidity
•	Citric Acid
•	Residual Sugar
•	Chlorides
•	Free Sulfur Dioxide
•	Total Sulfur Dioxide
•	Density
•	pH
•	Sulphatos
•	Alcohol
•	Quality (variable objetivo)



Técnicas utilizadas
Exploración de datos
-	Estadística descriptiva
-	Histogramas
-	Boxplots
-	Matriz de correlación
Preprocesamiento
-	Eliminación de la variable Id.
-	División entrenamiento/prueba.
-	Escalamiento mediante StandarScaler.
-	Selección de variables basadas en importancia de Random Forest.

Modelos
-	K-Nearest Neighbors (KNN)
-	Random Forest
-	Logistic Regression
Evaluación
-	Accuracy
-	Precision
-	Recall
-	F1 Score
-	Matriz de confusión
-	Curva ROC multiclase
-	AUC







Resultados
	Modelo	Accuracy	F1
1	Random Forest	0.698690	0.677687
0	KNN	0.628821	0.607669
2	Logistic Regression	0.624454	0.603652

El modelo Random Forest obtuvo el mejor desempeño global.

Como ejecutar
1.	Clonar repositorio
git clone https://github.com/Carlis-b/Prediccion-de-calidad-del-vino-core.git
2.	Instalar dependencias
pip install -r requirements.txt
3.	Ejecutar el notebook
jupyter notebook


Autora
Carla Bermúdez

