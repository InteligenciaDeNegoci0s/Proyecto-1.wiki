

## Integrantes del grupo

* **Camila Fajardo**
* **Thomas \[Apellido]**

---

## Roles asignados

### Camila Fajardo

* **Rol:** Líder de datos y líder de proyecto.
* **Tareas realizadas:**

  * Carga y limpieza inicial de los datos (Excel → DataFrame).
  * Diseño e implementación del pipeline de limpieza de texto.
  * División estratificada de los datos en entrenamiento, validación y prueba.
  * Balanceo del set de entrenamiento y exportación de los CSV.
  * Organización de los notebooks en carpetas y subida de la entrega al repositorio.
* **Tiempo dedicado:** \~22 horas.
* **Algoritmo trabajado:** **Naive Bayes Multinomial**.
* **Retos enfrentados:**

  * Encontrar un método de limpieza que eliminara ruido sin perder palabras relevantes.
  * Resolver el desbalance de clases sin perder demasiada información.
* **Formas de resolverlos:**

  * Iterar sobre varias funciones de limpieza hasta llegar a un pipeline óptimo.
  * Uso de undersampling estratificado para balancear de forma justa las clases.
* **Uso de ChatGPT:**

  * Generación de funciones de limpieza atómicas y su integración en un pipeline.
  * Sugerencias sobre cómo balancear los datos y dividir el dataset de forma correcta.
  * Redacción de títulos y descripciones claras para cada celda del notebook.


### Thomas \[Apellido]

* **Rol:** Líder de analítica y líder de negocio.
* **Tareas realizadas:**

  * Diseño y ejecución de los modelos de machine learning.
  * Entrenamiento y validación de **Regresión Logística** y **SVM Lineal**.
  * Generación de métricas de calidad y matrices de confusión.
  * Selección del mejor modelo basado en F1-macro y guardado de artefactos.
  * Análisis de los resultados y redacción de la interpretación orientada al negocio.
* **Tiempo dedicado:** \~20 horas.
* **Algoritmo trabajado:** **Regresión Logística y SVM Lineal**.
* **Retos enfrentados:**

  * Manejo de advertencias y parámetros en `LogisticRegression` y `LinearSVC`.
  * Selección del criterio de evaluación más adecuado para el problema (F1-macro).
* **Formas de resolverlos:**

  * Ajuste de hiperparámetros (`max_iter`, `class_weight`, `n_jobs`).
  * Uso de comparaciones tabulares y matrices de confusión para justificar la elección del modelo.
* **Uso de ChatGPT:**

  * Ayuda para estructurar funciones de evaluación y visualización de resultados.
  * Explicación detallada de cada métrica y su relevancia en clasificación de texto.
  * Asistencia en la escritura de la wiki y en la preparación del guion para el video.

---

## Distribución de puntos

Se acordó la siguiente distribución de los **100 puntos**:

* **Camila Fajardo:** 50 puntos.
* **Thomas \[Apellido]:** 50 puntos.

La distribución es equitativa ya que ambos realizaron tareas fundamentales y complementarias: Camila se enfocó en la preparación de datos y Thomas en la analítica y el modelado.



## Puntos a mejorar

* Mejor coordinación en los tiempos de integración para evitar repeticiones de trabajo.
* Incrementar la documentación directa en los notebooks para facilitar la revisión.
* Iniciar antes la generación de visualizaciones y análisis orientado al negocio, para no dejarlo al final.
* Usar GitHub de forma más activa para registrar avances parciales y no solo la entrega final.


