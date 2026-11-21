# Guía teórica — Estudio de caso: exploración y calidad de datos

*Apoyo para el notebook `EIARV011_A2_analisis_estudiante.ipynb` (dataset `StudentsPerformance.csv`) y para el informe final de la actividad. Léela antes de empezar y vuelve a ella cuando escribas las respuestas.*

---

## 1. Ruta de trabajo

La actividad sigue los pasos básicos de cualquier proyecto de ciencia de datos, como una receta de cocina: primero traes los ingredientes, los revisas, y solo después cocinas.

```
Cargar → Entender variables → Revisar calidad → Explorar (EDA) → Relacionar variables → Concluir
```

| Paso | Pregunta que responde | Sección del notebook |
|---|---|---|
| Cargar | ¿Pude leer el archivo correctamente? | 1 |
| Entender variables | ¿Qué hay en cada columna y de qué tipo es? | 2 |
| Calidad | ¿Puedo confiar en estos datos? | 3 |
| EDA | ¿Cómo se reparten los valores de cada variable? | 4 |
| Relaciones | ¿Qué variables se parecen o van juntas? | 5 |
| Concluir | ¿Qué diría en el informe? | 6 |

EDA significa análisis exploratorio de datos: mirar los datos con calma para ver qué cuentan, antes de sacar conclusiones.

**Regla de oro:** no se analiza ni se concluye nada sin revisar antes la calidad de los datos. Es como no cocinar con ingredientes que no has revisado.

## 2. Comprender las variables

Una variable es una columna de la tabla: una característica que se anota de cada persona o cosa (por ejemplo, el género o el puntaje). Lo primero es saber **cuántos datos hay y qué es cada columna**.

| Instrucción | Qué te dice |
|---|---|
| `df.shape` | Número de filas y de columnas |
| `df.columns` | Nombres de las columnas |
| `df.dtypes` | Tipo de dato de cada columna |
| `df.info()` | Resumen de todo lo anterior y conteo de datos no nulos (los que sí tienen valor) |

**Tipos de dato en pandas** (pandas es la librería de Python para trabajar con tablas)

- `object` → texto. Casi siempre es una variable **categórica**, o sea, una que guarda grupos.
- `int64` → número entero. `float64` → número con decimales. Son variables **numéricas**, o sea, cantidades que se pueden medir.

**Tipos de variable**

| | Qué representa | Ejemplo | Cómo se describe |
|---|---|---|---|
| **Categórica nominal** | Grupos sin orden | género, tipo de almuerzo | Frecuencias y porcentajes |
| **Categórica ordinal** | Grupos con un orden natural | nivel educativo (de menor a mayor) | Frecuencias; el orden importa |
| **Numérica** | Cantidades medibles | puntajes | Media, mediana, desviación, mínimo, máximo |

> Un puntaje de 0 a 100 es numérico aunque solo tome valores enteros (numérica discreta, es decir, que se puede contar uno por uno).

## 3. Calidad de datos

Los datos reales casi nunca llegan perfectos, igual que un cuaderno de apuntes con tachones. Se revisan tres problemas típicos:

### 3.1 Valores nulos
Son datos que faltan (`NaN`), casillas vacías. `df.isnull()` marca con `True` cada celda vacía y `.sum()` las cuenta por columna.

Posibles decisiones: eliminar las filas, imputar (rellenar con la media, la mediana o la moda) o dejarlos y explicar por qué. Depende de **cuántos** faltan y **por qué** faltan.

### 3.2 Duplicados
Son filas idénticas que aparecen repetidas. `df.duplicated().sum()` las cuenta. Estropean las frecuencias y los promedios porque un mismo caso se cuenta más de una vez, como contar dos veces al mismo alumno en una lista de asistencia.

### 3.3 Valores atípicos (*outliers*)
Son valores que se alejan mucho del resto, como un niño altísimo en un grupo de niños de 6 años. Una forma estándar de encontrarlos es el **rango intercuartílico (IQR)**:

1. **Q1** = percentil 25 y **Q3** = percentil 75. (El percentil 25 es el valor que deja a una cuarta parte de los datos por debajo; el 75 deja a tres cuartas partes por debajo.)
2. **IQR = Q3 − Q1** (el ancho del 50 % central de los datos).
3. Límite inferior = **Q1 − 1,5 × IQR**.
4. Límite superior = **Q3 + 1,5 × IQR**.
5. Es atípico todo valor **fuera** de esos límites.

**Cuidados al interpretarlo**
- **Atípico ≠ error.** Puede ser un caso real poco común (un estudiante que de verdad sacó muy mala nota) o un dato mal escrito.
- Antes de eliminarlo, **confirma con la fuente** y anota la decisión. Si eliminas sin pensar, puedes perder información importante.
- Revisa si los límites tienen sentido: si la escala es 0–100 y el límite superior sale mayor que 100, no puede haber atípicos hacia arriba.

### 3.4 Boxplot (diagrama de caja)

```
  bigote ├──────┤ caja │  mediana │ ├──────┤ bigote      ●  ← atípico
                Q1     Q2        Q3
```

- La **caja** va de Q1 a Q3 (el 50 % central).
- La **línea interna** es la mediana (el valor del medio).
- Los **bigotes** llegan hasta los datos que todavía están dentro de los límites del IQR.
- Los **puntos aislados** son los atípicos.

Es la versión en dibujo del cálculo con IQR: los dos deben dar lo mismo.

### 3.5 Otras revisiones de calidad
- **Valores fuera de rango:** por ejemplo, un puntaje de 120 en una escala de 0 a 100.
- **Formato desordenado:** nombres de columnas con espacios o símbolos especiales (`race/ethnicity`) que complican el código. Se pueden arreglar usando *snake_case* (todo en minúscula y con guiones bajos en vez de espacios).

## 4. Análisis exploratorio (EDA)

### 4.1 Variables categóricas
Se **cuentan**, no se promedian (no tiene sentido promediar "hombre" y "mujer").
- **Frecuencia absoluta** (cuántas veces aparece cada grupo): `value_counts()`.
- **Frecuencia relativa** (qué porcentaje es cada grupo): `value_counts(normalize=True) * 100`.
- Gráfico adecuado: **barras**.

**Balance:** una variable está *balanceada* si sus grupos tienen tamaños parecidos. Si un grupo es muy pequeño, las comparaciones con él son poco confiables, como sacar conclusiones de una encuesta a solo tres personas.

### 4.2 Variables numéricas
`describe()` muestra `count`, `mean`, `std`, `min`, `25%`, `50%`, `75%` y `max`.

- **Media:** el promedio; los valores extremos la mueven mucho.
- **Mediana (`50%`):** el valor que queda justo en el medio al ordenar los datos; casi no la afectan los extremos.
- **Desviación estándar:** qué tan lejos de la media están los datos, en promedio.
- **Cuartiles:** dividen los datos ordenados en cuatro partes iguales.

**Pista sobre la forma:** media ≈ mediana → los datos se reparten de forma aproximadamente simétrica (parecida a ambos lados); media > mediana → hay una cola hacia valores altos; media < mediana → hay una cola hacia valores bajos.

### 4.3 Histograma
Junta los valores en rangos (*bins*, como cajones) y dibuja una barra con la cantidad de casos que cae en cada rango. Qué mirar: dónde está el pico, si los dos lados se parecen o hay una cola, y si la figura parece una campana (distribución normal).

## 5. Relaciones entre variables

### 5.1 Correlación (numérica vs. numérica)
`df[[...]].corr()` mide **qué tanto van juntas** dos variables numéricas, con un valor entre **−1 y 1**:

| Valor de r | Interpretación aproximada |
|---|---|
| Cercano a **1** | Relación positiva fuerte: si una sube, la otra tiende a subir |
| Cercano a **0** | Casi sin relación en línea recta |
| Cercano a **−1** | Relación negativa fuerte: si una sube, la otra tiende a bajar |

- La diagonal siempre vale 1 (cada variable comparada consigo misma).
- Lo común es considerar |r| > 0,7 como fuerte y |r| < 0,3 como débil, aunque esos límites son solo una guía.

### 5.2 Comparar grupos (categórica vs. numérica)
`groupby` separa los datos en grupos según una categoría y calcula una medida en cada grupo, como sacar el promedio de cada salón por separado:

```python
df.groupby("categoría")["variable_numérica"].mean()
```

Si los promedios de los grupos son muy distintos, hay una **asociación** (van de la mano) entre la categoría y la variable numérica.

### 5.3 Variables derivadas
Puedes crear columnas nuevas a partir de otras. Por ejemplo, un promedio por fila:

```python
df["promedio"] = df[["col1", "col2", "col3"]].mean(axis=1)
```

`axis=1` significa "calcula por fila" (por estudiante); `axis=0` sería por columna.

### 5.4 ⚠️ Correlación y asociación no son causalidad
Que dos cosas aparezcan juntas **no prueba que una cause la otra**. Por ejemplo, los helados y las quemaduras de sol suben juntos en verano, pero el helado no quema a nadie: el sol causa ambas. Pueden influir factores que no están en la tabla (motivación, recursos, contexto familiar). Por eso en el informe se escriben frases como "se asocia con" o "tiende a", y no "causa" o "produce".

## 6. Cómo escribir el informe

Cada afirmación del informe debe cumplir tres cosas:

1. **Tener un dato que la respalde** del notebook (un número, una tabla o un gráfico).
2. **Interpretar**, no solo copiar el número: explicar qué significa y por qué importa.
3. **Cuidar las palabras**: asociación, no causalidad; hallazgo, no certeza.

Guía por pregunta:

| # | Pregunta | Cómo abordarla |
|---|---|---|
| 1 | Fenómeno que representa el dataset | Cuenta quién, qué se mide y en qué contexto, en dos o tres frases |
| 2 | 5 variables más importantes | Elige y **explica con datos** por qué (relación con el resultado, utilidad práctica); no basta con hacer una lista |
| 3 | Distribución de variables | Una observación para las categóricas (balance) y otra para las numéricas (centro, dispersión, forma) |
| 4 | Al menos 2 relaciones | Cita el valor (r o diferencia de promedios) y di hacia dónde va la relación |
| 5 | Problemas de calidad | Qué encontraste, cuántos casos, y **qué harías** y por qué |
| 6 | Pregunta de IA a futuro | Define qué quieres predecir o descubrir y de qué tipo de problema se trata (ver abajo) |

### Tipos de problema de IA (para la pregunta 6)

| Tipo | Qué hace | Ejemplo genérico |
|---|---|---|
| **Regresión** | Predice un número | Estimar una nota a partir de otras variables |
| **Clasificación** | Predice una categoría | Aprobado / no aprobado |
| **Clustering** | Junta casos parecidos en grupos, sin que nadie le diga los grupos de antemano | Separar perfiles de estudiantes |

Pregunta clave: ¿lo que quiero predecir es un **número**, una **categoría**, o quiero **descubrir grupos**?

## 7. Errores comunes

- Escribir `df.math score`: los nombres con espacios van entre comillas, `df["math score"]`.
- `FileNotFoundError` (Python no encuentra el archivo): el CSV debe estar en la misma carpeta que el notebook.
- Calcular promedios de variables categóricas.
- Eliminar atípicos automáticamente, sin revisar si son errores.
- Confundir `50%` con "el 50 % de los estudiantes": es la **mediana**.
- Decir que una cosa causa otra a partir de una correlación o una diferencia de promedios.
- Poner números en el informe sin explicarlos, o explicaciones sin ningún número.
- Elegir variables "importantes" sin decir por qué.

## 8. Mini-glosario

| Término | Significado corto |
|---|---|
| Dataset / DataFrame | Tabla de datos / su versión en pandas |
| Variable categórica / numérica | Grupos / cantidades |
| Nulo (`NaN`) | Dato que falta |
| Duplicado | Fila repetida |
| Atípico (*outlier*) | Valor muy alejado del resto |
| Cuartil / IQR | Divide los datos en cuatro partes / ancho del 50 % central |
| Boxplot | Gráfico de caja: mediana, cuartiles y atípicos |
| Histograma | Barras por rangos de una variable numérica |
| Correlación (r) | Qué tan fuerte van juntas dos variables numéricas, de −1 a 1 |
| `groupby` | Separar por categoría y calcular una medida |
| Variable derivada | Columna nueva construida a partir de otras |
| Regresión / clasificación / clustering | Predecir un número / una categoría / descubrir grupos |
