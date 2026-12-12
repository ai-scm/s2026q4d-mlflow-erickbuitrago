# Apuntes sobre el ciclo de vida de los datos y del modelo

Al revisar este ejemplo, se pueden diferenciar dos caminos que ocurren casi al mismo tiempo: el ciclo de vida de los datos y el ciclo de vida del modelo.

## Ciclo de vida de los datos

Los datos aparecen organizados en una tabla. Cada fila representa un caso de tumor y las columnas describen las mediciones realizadas sobre ese caso.

Hay una columna llamada **ID**, que identifica cada registro, una columna llamada **Target** o **Diagnosis**, que indica si el resultado es benigno o maligno, y treinta mediciones que sirven para estudiar el tumor.

El reto consiste en usar esas treinta mediciones para encontrar una relación con la columna Diagnosis.

Se asigna a `features` todas las columnas que no son el objetivo, es decir, todas las columnas excepto Diagnosis. De esta forma:

- `features` contiene las treinta mediciones que el modelo debe estudiar.
- `x_raw` contiene esas mediciones para todos los casos.
- `y_raw` contiene el Diagnosis de todos los casos.

Después se dividen los datos en dos partes:

- Una parte se utiliza para **entrenar** el modelo.
- Otra parte se utiliza para **probar** si el modelo aprendió correctamente.

Esta división crea cuatro grupos:

- `x_train`: las mediciones que el modelo estudia durante el entrenamiento.
- `y_train`: los diagnósticos reales que corresponden a esas mediciones.
- `x_test`: las mediciones que se usan para probar el modelo.
- `y_test`: los diagnósticos reales de las mediciones de prueba.

## Ciclo de vida del modelo

### Entrenamiento

Durante el entrenamiento, el modelo recibe `x_train` y `y_train`. Estudia las mediciones de `x_train` para encontrar patrones que justifiquen los resultados que aparecen en `y_train`.

Por ejemplo, observa cómo se relacionan las treinta mediciones con el diagnóstico benigno o maligno. Así aprende qué combinación de mediciones suele corresponder a cada resultado.

### Prueba

Después se usa `x_test` para comprobar el modelo. El modelo analiza esas mediciones y hace predicciones sin mirar los resultados reales.

Luego se comparan las respuestas predichas con `y_test`, que contiene los diagnósticos reales. Esta comparación permite observar si el modelo encontró patrones útiles o si sus respuestas no corresponden con los casos.

### Despliegue

Finalmente, el modelo se despliega o se sirve para hacer predicciones con datos nuevos.

En este tutorial, las mediciones de prueba se guardan en un archivo llamado `test.csv`. Este archivo contiene 114 registros. Al enviar estos datos al modelo ya desplegado, puede estimar si cada caso es benigno o maligno.

Es decir, el modelo estudió los patrones con `x_train` y `y_train`, los comprobó con `x_test` y `y_test`, y finalmente quedó listo para usar nuevas mediciones y predecir su diagnóstico.
