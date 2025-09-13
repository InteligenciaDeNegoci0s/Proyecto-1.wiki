En esta fase realizamos el análisis inicial del conjunto de datos de opiniones ciudadanas, verificando su calidad, entendiendo sus características básicas y aplicando transformaciones de limpieza y normalización necesarias para preparar los datos antes del modelado.

## Entendimiento de los datos

El dataset contiene 2.424 opiniones ciudadanas, con dos columnas principales:

- **texto:** el contenido de la opinión en lenguaje natural.

- **ods:** la etiqueta de clasificación (1 = Fin de la pobreza, 3 = Salud y bienestar, 4 = Educación de calidad).

## Perfilamiento

- **Valores nulos:** no se encontraron.

- **Duplicados:** no se detectaron registros duplicados.

- **Longitud promedio:** los textos tienen en promedio alrededor de XX caracteres y XX palabras.

- **Distribución de clases:**

  - **ODS 1 (Fin de la pobreza):** 505 opiniones

  - **ODS 3 (Salud y bienestar):** 894 opiniones

  - **ODS 4 (Educación de calidad):** 1.025 opiniones

Esto evidencia un desbalance de clases, ya que ODS 4 y ODS 3 tienen más ejemplos que ODS 1.

### Ejemplo de registros
**Texto original:** "Aprendizaje y educación se consideran sinónimos en este grupo de trabajo."

**Etiqueta:** 4

## Preparación y limpieza de los datos

Se aplicaron las siguientes transformaciones al texto:

- Conversión a minúsculas.

- Eliminación de URLs y correos electrónicos.

- Eliminación de números.

- Eliminación de signos de puntuación.

- Eliminación de tildes/acentos.

- Normalización de espacios en blanco.

- Eliminación de stopwords en español.

### Ejemplo de transformación
**Texto original:** "Los pacientes pueden elegir a cualquier médico (salud pública). Más info: https://salud.gov"

**Texto limpio:** "pacientes pueden elegir cualquier medico salud publica info"


El resultado de este proceso se almacenó en una nueva columna llamada texto_clean.

## División de los datos

Para poder entrenar y evaluar el modelo, el dataset limpio se dividió en tres conjuntos de manera estratificada (manteniendo la proporción de clases):

- **Train:** 1.696 registros

- **Validación:** 243 registros

- **Test:** 485 registros

Además, el conjunto de entrenamiento fue balanceado por undersampling, de modo que cada clase quedó con la misma cantidad de ejemplos.

## Resultado final

El resultado de esta etapa es:

- Un dataset limpio completo con la nueva columna texto_clean: dataset_limpio.csv

- Tres particiones listas para modelar:

  - train_balanceado.csv

  - val.csv

  - test.csv

Estos archivos se encuentran en la carpeta de resultados del repositorio.

## Referencias al código

El código detallado de esta fase se encuentra en el notebook:

[entendimiento_preparacion.ipynb](https://github.com/InteligenciaDeNegoci0s/Proyecto-1/blob/main/notebooks/entendimiento_preparacion.ipynb)


La carpeta resultados:

https://github.com/InteligenciaDeNegoci0s/Proyecto-1/tree/main/Resultados
