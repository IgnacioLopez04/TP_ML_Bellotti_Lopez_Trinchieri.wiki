# Trabajo Práctico 1: Análisis Exploratorio de Datos, entrenamiento y evaluación de modelos

Este conjunto de datos es una versión avanzada del clásico conjunto de datos de enfermedades cardíacas de UCI Machine Learning, enriquecido con más características para soportar análisis más sofisticados.

1. Listado de variables y selección

**Variables iniciales:**
* age: Edad de los pacientes (int). No se usa
* sex: Genero del paciente; 1 para hombre, 0 para mujer. (int). No se usa
* cp: Tipo de dolor en el pecho (int); 1: Angina típica, 2: Angina atípica, 3: Dolor no anginoso, 4: Asintomatico. No se usa
* trestbps: Presión arterial en reposo (mm Hg) (int). No se usa
* chol:  Nivel de colesterol en suero (mg/dl) (int). No se usa
* fbs: Azúcar en sangre en ayunas > 120 mg/dl; 1: verdadero, 0: falso (int). No se usa
* restecg: Resultado electrocardiográfico en reposo (int); 0: Normal, 1: ST-T anomalía de las ondas, 2: Hipertrofia ventricular izquierda probable o definitiva. No se usa
* thalach: Frecuencia cardiaca máxima alcanzada (int). No se usa
* exang: Angina inducida por el ejercicio; 1: si, 0: no (int). No se usa
* oldpeak: Depresión inducida por el ejercicio en relación al reposo (float). No se usa
* slope: Pendiente del segmento ST en el pico del ejercicio (int); 1: Ascendente, 2: Plano, 3: Descendente. No se usa
* ca: Número de vasos principales coloreados por fluoroscopia (float). No se usa
* thal: Talasemia; 3: Normal, 6:Defecto fijo, 7: Defecto reversible (float). No se usa
* num: Diagnóstico de enfermedades cardiacas (int); 0: No se detecta enfermedad, 1-4: Enfermedad que se presenta con una gravedad creciente. 
**Variable salida**

**Variables derivadas:**
* age_group: Edad por categoría; '30s', '40s', '50s', '60s'. Variable entrada
* cholesterol_level: Nivel de colesterol por categoría; 'bajo', 'normal', 'alto'. Variable entrada
* bp_level: Presión arterial por categoría; 'bajo', 'normal', 'alto'. Variable entrada
* risk_score: Riesgo calculado utilizando la siguiente fórmula: ({edad} * {chol} / 1000 + \{trestbps} / 100). No se usa
* symptom_severity: Gravedad de los síntomas; calculado como ({cp} *{oldpeak}). Variable entrada
* log_chol: Logaritmo del nivel de colesterol. No se usa
* log_trestbps: Logaritmo de la presión arterial en reposo. No se usa
* age_squared: Cuadrado de la edad. No se usa
* chol_squared: Cuadrado del nivel de colesterol. No se usa
* age_thalach_ratio: Relación entre la frecuencia cardiaca máxima y la edad (más 1 para evitar la división por 0). No se usa
* risk_factor: Factor de riesgo calculado: ({cp} * {oldpeak} * {thal}). Variable entrada
* missing_values: Contador de valores faltantes en ‘ca’ y ‘thal’. No se usa
* chol_trestbps_ratio: Relación entre el nivel de colesterol y el nivel de presión arterial en reposo. No se usa
* log_thalach_chol: Logaritmo del producto de la frecuencia cardíaca máxima y el nivel de colesterol. No se usa
* symptom_zscore: Puntuación Z de la gravedad de los síntomas. No se usa
* avg_chol_by_age_group: Promedio del nivel de colesterol para el grupo etario. Variable entrada
* thalach_chol_diff: Diferencia entre la frecuencia cardíaca máxima y el nivel de colesterol. No se usa
* symptom_severity_diff: Diferencia en la gravedad de los síntomas en comparación con el promedio del grupo de edad. Variable entrada
* age_chol_effect: El producto de la edad y el nivel de colesterol. No se usa
* thalach_risk_effect: El producto de la frecuencia cardíaca máxima y la puntuación de riesgo. No se usa
* age_trestbps_effect: El producto de la edad y la presión arterial en reposo. No se usa
* chol_risk_ratio: Relación entre el nivel de colesterol y la puntuación de riesgo. No se usa


Las variables que no se utilizarán será porque corresponden a variables utilizadas para obtener alguna variable derivada (variables iniciales), porque su valor es una cálculo o una relación (como puede ser log_chol o log_trestbps), o porque no fueron consideradas como importantes para la realización de un diagnóstico
