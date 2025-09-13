## Sección 4: Resultados

En esta sección se presentan los resultados obtenidos a partir de los tres algoritmos aplicados (Naive Bayes Multinomial, Regresión Logística y SVM Lineal).  
El objetivo principal fue identificar qué modelo ofrece la mejor capacidad para clasificar correctamente las opiniones ciudadanas en los ODS seleccionados (1, 3 y 4).  

### Análisis de las métricas
Para cada modelo se evaluaron las siguientes métricas de calidad:
- **Accuracy (exactitud):** mide la proporción de predicciones correctas sobre el total.
- **Precision (precisión):** indica qué tan confiables son las predicciones positivas.
- **Recall (exhaustividad):** muestra la capacidad del modelo para identificar correctamente los ejemplos de cada clase.
- **F1-score:** combina precisión y recall en una sola métrica balanceada.

Estas métricas permiten comparar de manera justa los modelos y determinar cuál es el más adecuado para el problema de clasificación de ODS.

### Resultados por modelo
- **Naive Bayes Multinomial:** mostró un desempeño correcto y estable, aunque con métricas ligeramente inferiores a los otros algoritmos.  
<img width="562" height="553" alt="Imagen1" src="https://github.com/user-attachments/assets/b98848a6-a547-4856-a585-770b6234a06e" />
 
- **Regresión Logística:** alcanzó valores altos en precisión, recall y F1-score, confirmando su utilidad en tareas de clasificación de texto.  
<img width="577" height="548" alt="Imagen2" src="https://github.com/user-attachments/assets/b56c63bc-b88c-47e7-bade-1516228281c5" />

- **SVM Lineal (LinearSVC):** fue el modelo con mejor rendimiento general, superando levemente a la regresión logística en las métricas macro y weighted.  
<img width="589" height="547" alt="Imagen3" src="https://github.com/user-attachments/assets/eca43313-379b-47c2-a012-aef185a8c212" />


### Comparación global
Finalmente, se construyó una tabla comparativa que permite visualizar todas las métricas en conjunto y seleccionar el modelo más adecuado.  

<img width="589" height="92" alt="Imagen4" src="https://github.com/user-attachments/assets/e19a8988-561b-46af-b88f-86ed43b99d71" />

### Contribución a los objetivos del negocio
Los resultados demuestran que los modelos de aprendizaje automático son capaces de clasificar con alta precisión las opiniones ciudadanas según los ODS seleccionados.  
Esto significa que la organización puede:
- Analizar grandes volúmenes de texto automáticamente.  
- Detectar patrones sobre qué ODS preocupan más a la ciudadanía.  
- Priorizar políticas o campañas en función de la clasificación automática de comentarios.  

En conclusión, el modelo **SVM Lineal** se recomienda como la mejor alternativa para la implementación, dado su mayor equilibrio entre precisión y recall en todas las clases.
