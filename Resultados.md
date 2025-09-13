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
- **Naive Bayes Multinomial:**
  En la matriz se observa que la mayoría de los valores se concentran en la diagonal principal (95, 165 y 199). Esto 
  significa que el modelo predice correctamente la mayoría de los casos. Sin embargo, también se ve que hay varios errores fuera de la diagonal, 
  en especial en la clase 3, donde algunos ejemplos se clasificaron como clase 1 o 4. Esto muestra que el modelo tiene más dificultad en 
  diferenciar entre clases intermedias.
 
  El modelo de Naive Bayes mostró un buen desempeño general, aunque se observa un nivel más alto de errores en la 
  clasificación de ciertas clases minoritarias. Esto puede deberse a la naturaleza probabilística del algoritmo, que tiende a simplificar las 
  distribuciones.

  <img width="562" height="553" alt="Imagen1" src="https://github.com/user-attachments/assets/b98848a6-a547-4856-a585-770b6234a06e" />
  
- **Regresión Logística:** 
  En la matriz del modelo Naive Bayes se observa que la mayoría de los valores se concentran en la diagonal principal (95, 165 y 199). Esto 
  significa que el modelo predice correctamente la mayoría de los casos. Sin embargo, también se ve que hay varios errores fuera de la diagonal, 
  en especial en la clase 3, donde algunos ejemplos se clasificaron como clase 1 o 4. Esto muestra que el modelo tiene más dificultad en 
  diferenciar entre clases intermedias.  

  La regresión logística logró una mejora notable en la precisión y el recall frente a Naive Bayes. El modelo clasifica 
  de manera más equilibrada las clases y reduce significativamente los errores de clasificación. Esto la convierte en una opción sólida cuando 
  se busca un balance entre interpretabilidad y rendimiento  

  <img width="577" height="548" alt="Imagen2" src="https://github.com/user-attachments/assets/b56c63bc-b88c-47e7-bade-1516228281c5" />

- **SVM Lineal (LinearSVC):** 
  En la matriz del modelo SVM lineal se observa casi una diagonal perfecta (97, 172 y 201). Hay muy pocos errores (apenas 2 o 3 en cada clase) y 
  la gran mayoría de ejemplos fueron clasificados correctamente. Esto refleja que el SVM es el modelo con mayor capacidad para separar las 
  clases y cometer la menor cantidad de equivocaciones en la predicción.  

  El modelo SVM lineal fue el que alcanzó los mejores resultados globales. Se observa una matriz de confusión con 
  muy pocas clasificaciones erróneas y métricas ligeramente superiores a la regresión logística. Esto indica que el modelo logró una mejor 
  separación de clases en el espacio de representación de datos.

  <img width="589" height="547" alt="Imagen3" src="https://github.com/user-attachments/assets/eca43313-379b-47c2-a012-aef185a8c212" />


### Comparación global
Finalmente, se construyó una tabla comparativa que permite visualizar todas las métricas en conjunto y seleccionar el modelo más adecuado. En la tabla se resumen las métricas de evaluación para los tres modelos. El SVM lineal se destaca como el modelo con mayor exactitud y equilibrio en las métricas de precisión, recall y F1, seguido muy de cerca por la regresión logística. Naive Bayes, aunque con un rendimiento ligeramente menor, sigue siendo competitivo y eficiente en términos de simplicidad computacional.

<img width="589" height="92" alt="Imagen4" src="https://github.com/user-attachments/assets/e19a8988-561b-46af-b88f-86ed43b99d71" />

### Contribución a los objetivos del negocio
Los resultados demuestran que los modelos de aprendizaje automático son capaces de clasificar con alta precisión las opiniones ciudadanas según los ODS seleccionados.  
Esto significa que la organización puede:
- Analizar grandes volúmenes de texto automáticamente.  
- Detectar patrones sobre qué ODS preocupan más a la ciudadanía.  
- Priorizar políticas o campañas en función de la clasificación automática de comentarios.  

En conclusión, el modelo **SVM Lineal** se recomienda como la mejor alternativa para la implementación, dado su mayor equilibrio entre precisión y recall en todas las clases.
