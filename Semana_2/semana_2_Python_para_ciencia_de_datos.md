# Semana 2. Python para Ciencia de Datos
**Curso:** Fundamentos para Inteligencia Artificial — Especialización en Inteligencia Artificial (UNIMINUTO)\
**Duración:** 90 minutos | **Modalidad:** virtual\
**Herramientas:** Google Colab / Jupyter Notebook\
**Docente:** Cesar Alfonso Bolado Silva

---

## Resultados de aprendizaje de la sesión

- Relaciona el lenguaje de programación Python con las librerías (cajas de herramientas ya hechas) que se usan en inteligencia artificial (RA1 del curso).
- **Qué haremos en esta sesión:** usar la librería **pandas** para cargar, explorar y limpiar un dataset real (una tabla de datos), y dejar anotado cada cambio que hagas.

---

## 0. Puente con la Semana 1

En la Semana 1 usamos tipos de datos simples (`int`: número entero, `float`: número con decimales, `str`: texto, `bool`: verdadero o falso) y estructuras de control (las que deciden qué se hace y cuántas veces). Antes de empezar con pandas, recordemos las estructuras de Python que guardan varios datos juntos, porque todo lo que viene se apoya en ellas. "Mutable" quiere decir que se puede cambiar después de crearla:

| Estructura | Mutable | Ejemplo | Uso típico |
|---|---|---|---|
| `list` | Sí | `[1, 2, 3]` | Colección ordenada y modificable |
| `tuple` | No | `(1, 2, 3)` | Colección ordenada e inmutable |
| `dict` | Sí | `{"nombre": "Ana"}` | Pares clave-valor |
| `set` | Sí | `{1, 2, 3}` | Colección sin duplicados ni orden |

Pandas arma sus dos estructuras principales (`Series` y `DataFrame`) sobre estas ideas y sobre los arrays de NumPy (listas de números pensadas para hacer cuentas rápido). Una `Series` es como una lista de valores del mismo tipo, donde cada valor lleva una etiqueta (el índice), igual que una lista de compras con cada ítem numerado. Un `DataFrame` es un grupo de `Series` que comparten el mismo índice y se ponen una al lado de otra como columnas. Es parecido a una hoja de cálculo o a una tabla de una base de datos.

---

## 1. ¿Por qué pandas y no solo NumPy?

NumPy (lo vimos de forma general en la Semana 1 y lo veremos a fondo en la Semana 4) trabaja muy bien con **matrices homogéneas**: tablas de números donde todos los elementos son del mismo tipo. Pero los datos reales casi nunca son así. Una tabla de estudiantes tiene a la vez columnas de texto (nombre), números enteros (edad), decimales (nota) y categorías (programa).

**Pandas** es la librería más usada en Python para trabajar con datos en forma de tabla. La creó Wes McKinney y su primera versión salió en 2008. Está construida sobre NumPy, así que es igual de rápida, y además agrega:

- Dos estructuras de datos especiales: `Series` (una sola columna) y `DataFrame` (una tabla completa).
- Funciones para leer y guardar datos desde archivos CSV (tablas en texto simple), Excel, JSON o bases de datos.
- Herramientas para filtrar, ordenar, agrupar y combinar datos sin escribir bucles (repeticiones) a mano.
- Funciones para tratar los valores faltantes (*missing values*), es decir, las casillas vacías de la tabla.

Costumbre al importar (la verás en todos los notebooks de pandas):

```python
import pandas as pd
import numpy as np
```

---

## 2. Estructuras de datos: `Series` y `DataFrame`

### 2.1 Series

Una `Series` es una fila de valores (un arreglo unidimensional, o sea, una sola línea de datos) donde cada valor lleva una etiqueta (el índice), como la lista de notas de un curso con el nombre de cada alumno al lado.

```python
notas = pd.Series([4.5, 3.8, 2.9, 5.0], index=["Ana", "Luis", "Marta", "Iván"])
```

Si no escribes `index`, pandas pone solo los números de posición (0, 1, 2, ...).

### 2.2 DataFrame

Un `DataFrame` es una tabla: varias `Series` (las columnas) que comparten el mismo índice (las filas).

```python
estudiantes = pd.DataFrame({
    "nombre": ["Ana", "Luis", "Marta", "Iván"],
    "programa": ["Ing. Software", "Ing. Industrial", "Ing. Software", "Ing. Sistemas"],
    "nota_final": [4.5, 3.8, 2.9, 5.0]
})
```

**Idea clave:** en una matriz de NumPy todos los elementos deben ser del mismo tipo. En un DataFrame, cada **columna** puede tener su propio tipo de dato (una de texto, otra de números), pero dentro de una misma columna todos los valores deben ser del mismo tipo.

---

## 3. Cargar datos reales: `read_csv`

En la vida real casi nunca escribimos los datos a mano: los traemos desde un archivo. La función más usada para esto es `pd.read_csv()`, que lee un archivo CSV (una tabla guardada como texto, con los valores separados por comas) y lo convierte en un DataFrame.

```python
df = pd.read_csv("datos/estudiantes.csv")
```

Parámetros (ajustes extra que le das a la función) que conviene conocer desde ya:

| Parámetro | Para qué sirve |
|---|---|
| `sep` | Dice con qué símbolo están separadas las columnas si no es una coma (por ejemplo `sep=";"`) |
| `header` | Dice en qué fila están los nombres de las columnas (`header=None` si el archivo no los trae) |
| `names` | Te deja poner los nombres de las columnas tú mismo |

Pandas también puede leer Excel (`read_excel`), JSON (`read_json`) y conectarse directamente a bases de datos. Hoy no los usaremos, pero es bueno saber que existen para cuando trabajes con datos reales de una institución.

Para guardar un DataFrame de vuelta en el disco:

```python
df.to_csv("datos/estudiantes_limpio.csv", index=False)
```

`index=False` evita que pandas guarde la columna de números de fila (el índice) como si fuera un dato más. Es un detalle pequeño, pero si se olvida, el archivo guardado queda con una columna que sobra.

---

## 4. Explorar un DataFrame antes de tocarlo

Antes de limpiar o cambiar cualquier dato, hay que **entender qué tenemos**, como mirar una caja por dentro antes de ordenarla. Estas son las funciones para mirar que se usan en casi cualquier notebook de ciencia de datos:

```python
df.head()        # primeras 5 filas
df.tail(3)       # últimas 3 filas
df.shape         # (número de filas, número de columnas)
df.columns       # nombres de las columnas
df.info()        # tipo de dato de cada columna y conteo de valores no nulos
df.describe()    # estadísticas básicas de las columnas numéricas (media, desviación, cuartiles, min, max)
```

`df.describe()` por defecto solo mira las columnas con números. Si tu dataset es sobre todo texto, no verás mucho ahí por ahora (eso lo resolveremos con `value_counts()` más abajo).

---

## 5. Selección e indexación

Seleccionar es sacar de la tabla solo la parte que te interesa, como subrayar una columna o una fila de una hoja.

### 5.1 Seleccionar una columna

```python
df["nota_final"]          # devuelve una Series
df[["nombre", "nota_final"]]   # devuelve un DataFrame con varias columnas
```

### 5.2 `loc` e `iloc`

- **`loc`**: elige por **etiqueta**, es decir, por el nombre de la fila o la columna (como buscar a alguien por su nombre).
- **`iloc`**: elige por **posición** numérica (como decir "el tercero de la fila"), igual que en una lista de Python.

```python
df.loc[0, "nombre"]        # valor en la fila con etiqueta 0, columna "nombre"
df.iloc[0, 0]               # valor en la primera fila, primera columna
df.loc[0:2, ["nombre", "nota_final"]]   # varias filas y columnas por etiqueta
```

### 5.3 Filtrado booleano (la herramienta más usada en la práctica)

En vez de decir posiciones, puedes decir una **condición** (una pregunta de sí o no, como "¿la nota es mayor o igual a 3?"). Pandas se queda con las filas donde la respuesta es sí.

```python
df[df["nota_final"] >= 3.0]                 # solo estudiantes que aprobaron
df[(df["nota_final"] >= 3.0) & (df["programa"] == "Ing. Software")]  # condición compuesta
```

Cuando hay varias condiciones se usa `&` (y) y `|` (o). No sirven las palabras `and`/`or` de Python puro, porque no saben comparar uno por uno los elementos de una Series.

---

## 6. Valores nulos (missing values)

Un dato que falta en pandas se escribe como `NaN` (*Not a Number*, "no es un número"). Es como una casilla vacía en una tabla. Antes de hacer cuentas o entrenar un modelo, hay que decidir qué hacer con esas casillas vacías.

### 6.1 Detectarlos

```python
df.isnull()          # True/False por cada celda
df.isnull().sum()     # cuántos nulos hay por columna — el primer chequeo que se hace siempre
```

### 6.2 Eliminarlos

```python
df.dropna()                      # elimina cualquier fila que tenga al menos un NaN
df.dropna(axis=1)                # elimina columnas con al menos un NaN
df.dropna(thresh=3)               # conserva filas con al menos 3 valores no nulos
```

### 6.3 Imputarlos (rellenarlos con un valor razonable)

```python
df.fillna(0)                                   # rellena todos los NaN con un valor fijo
df["nota_final"].fillna(df["nota_final"].mean())  # rellena con la media de la columna
df.fillna(method="ffill")                       # propaga el último valor válido hacia adelante
```

**Ojo (es importante):** rellenar con la media (el promedio) solo tiene sentido en columnas de números. Si intentas sacar el promedio de una columna de texto, pandas no sabrá qué hacer, igual que tú no puedes promediar colores. Al limpiar datos, casi siempre hay que tratar cada columna según su tipo, y no aplicar una sola regla a toda la tabla.

---

## 7. Conocer las categorías: `value_counts`

Una columna categórica es una que guarda grupos o etiquetas (como el programa o el género) en vez de números. Para ver qué hay en una columna de texto o categórica, la función más usada es `value_counts()`:

```python
df["programa"].unique()          # lista de valores distintos, sin repetir
df["programa"].value_counts()     # cuántas veces aparece cada valor distinto
```

Es la forma más rápida de encontrar errores al escribir los datos. Por ejemplo, "Ing. Software" y "ing software" se cuentan como dos grupos distintos aunque sean lo mismo.

---

## 8. Aplicar funciones propias: `apply`

Cuando ninguna función de pandas hace justo lo que necesitas, puedes escribir tu propia función y pedirle a pandas que la use con cada elemento de una columna:

```python
def aprobo(nota):
    return "Aprobado" if nota >= 3.0 else "Reprobado"

df["estado"] = df["nota_final"].apply(aprobo)
```

`apply` usa la función con cada valor de la Series (o con cada fila o columna de un DataFrame) y devuelve los resultados como una Series nueva. Aquí la guardamos como una columna nueva.

---

## 9. Cierre y anticipo (no se cubre en profundidad hoy)

Dos ideas más, que solo mencionamos hoy para que no te suenen raras cuando las veamos a fondo: unir tablas distintas con `merge()` (como pegar dos listas por una columna que tienen en común; en SQL se llama `JOIN`) y resumir los datos por grupos con `groupby()` (como sacar el promedio de cada salón por separado):

```python
# Adelanto — se retoma con ejemplos completos en la Semana 3
pd.merge(tabla_1, tabla_2, on="columna_comun", how="left")
df.groupby("programa")["nota_final"].mean()
```

---

## Entregable de la sesión

**Dataset sugerido (proporcionado por el docente):** `StudentsPerformance.csv`, el mismo de la actividad calificada de esta semana (carpeta `Semana_2_Actividad`) — real, tabular y con tipos mixtos (numéricas y categóricas), ideal para practicar carga, exploración y diagnóstico de calidad.

```python
df = pd.read_csv("StudentsPerformance.csv")
```

1 000 filas × 8 columnas: tres notas numéricas de 0 a 100 (`math score`, `reading score`, `writing score`) y cinco categóricas (`gender`, `race/ethnicity`, `parental level of education`, `lunch`, `test preparation course`). Verificado: 0 nulos y 0 duplicados.

Si prefieres usar un dataset propio, puedes hacerlo, siempre que tenga mínimo 5 columnas y 30 filas.

Notebook individual en Google Colab que:
1. Cargue el dataset (el sugerido u otro real elegido por el estudiante, con al menos 5 columnas y 30 filas).
2. Explore el dataset con `head()`, `shape`, `info()` y `describe()`.
3. Revise la calidad de los datos (valores nulos, duplicados y valores atípicos o fuera de rango) y justifique en una celda de texto (Markdown) la decisión tomada para cada hallazgo (eliminar, imputar o conservar, y por qué). Si el dataset no tiene nulos, como el sugerido, documente cómo lo comprobó.
4. Cree al menos una columna nueva usando `apply()`.

**Criterios de evaluación:**
- Ejecuta sin error.
- Las decisiones de limpieza están documentadas y son razonables para el tipo de dato de cada columna.
- El código es legible (nombres de variables claros).

---

## Bibliografía y recursos audiovisuales

AfiEscuela. (2020, 10 de junio). *Curso Gratuito de Python para el tratamiento de datos - Clase 1/2* [video]. YouTube. https://www.youtube.com/watch?v=MyeCc-Xwi5g

AfiEscuela. (2020, 10 de junio). *Curso Gratuito de Python para el tratamiento de datos - Clase 2/2* [video]. YouTube. https://www.youtube.com/watch?v=vnBjUEKl4Vw

Industry S.F. (2021, 2 de julio). *Python para principiantes aplicado a Ciencia de Datos* [video]. YouTube. https://www.youtube.com/watch?v=5Vn2iKwDx6Q

McKinney, W. (2023). *Python para análisis de datos: Manipulación de datos con pandas, NumPy y Jupyter* (3.ª ed.). Anaya Multimedia.

pandas development team. (s. f.). *pandas documentation*. https://pandas.pydata.org/docs/
