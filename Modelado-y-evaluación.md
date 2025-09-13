En esta etapa se implementaron y compararon diferentes algoritmos de clasificación para predecir automáticamente a qué Objetivo de Desarrollo Sostenible (ODS 1, 3 o 4) corresponde cada opinión ciudadana.  
El propósito fue aplicar técnicas de aprendizaje supervisado y evaluar su desempeño con las métricas definidas en la fase anterior.

### Algoritmos utilizados
- **Naive Bayes Multinomial**  
  Algoritmo probabilístico sencillo, basado en la frecuencia de palabras, útil como línea base para clasificación de texto.
  
  **Responsable:** *Camila Fajardo*
  
- **Regresión Logística**  
  Modelo lineal que estima la probabilidad de cada clase y permite un buen rendimiento en problemas de texto multicategoría.
  
  **Responsable:** *Thomas Bonnett*
  
- **Máquinas de Vectores de Soporte (SVM Lineal)**  
  Algoritmo robusto que busca maximizar los márgenes entre clases, ampliamente usado en tareas de clasificación de texto.
  
  **Responsable:** *Camila Fajardo y Thomas Bonnett*

### Artefactos generados
- Notebook con el proceso completo de modelado y evaluación.  
- Definición de funciones para cálculo de métricas y generación de matrices de confusión.  
- Modelos entrenados y vectorizador TF-IDF almacenados como artefactos reutilizables.

### Referencia al código
El código completo de esta etapa se encuentra en el notebook:  
[modelado_evaluacion.ipynb](https://github.com/InteligenciaDeNegoci0s/Proyecto-1/blob/main/notebooks/modelado_evaluacion.ipynb)
