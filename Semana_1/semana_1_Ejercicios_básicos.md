# Semana 1 — Introducción a Python para IA
## Ejercicios de clase

**Hilo conductor:** todos los ejercicios de esta semana cuentan la misma historia. Estás armando, con Python solito (sin librerías todavía; una librería es una caja de herramientas ya hecha que alguien más preparó), las piezas de un sistema pequeño. Ese sistema sirve como un cuaderno donde anotas cada prueba que haces al entrenar un modelo de Machine Learning (un programa que aprende a partir de ejemplos). En cada prueba anotas: el nombre del modelo, la accuracy (el porcentaje de aciertos), el número de épocas (cuántas veces el modelo repasó los datos), el tamaño del dataset (la tabla de datos que usó) y si convergió o no (si logró estabilizarse y aprender). La idea es que aprendas bien las reglas de escritura de Python antes de usar NumPy y Pandas (librerías para trabajar con números y tablas) en las próximas semanas.

Cada ejercicio tiene: contexto (la situación), enunciado (lo que debes hacer), código de partida (completa donde veas `# TODO` o `____`) y el resultado esperado en consola (lo que debe aparecer en la pantalla al correr el código).

---

## Ejercicio 1 — Explorando el intérprete interactivo de Python
**Aprendizaje específico:** Experimenta con el intérprete de Python.

**Contexto:** Antes de escribir programas completos (scripts), en IA se usa mucho el intérprete interactivo (REPL). Es como una conversación con Python: tú escribes una línea y él te responde enseguida. Sirve para probar ideas rápido, como cuando haces un borrador antes de pasar en limpio en un notebook o script.

**Enunciado:** Abre una terminal (la ventana donde se escriben órdenes al computador) y ejecuta `python3` (o `python`) para entrar al intérprete. Escribe las líneas de abajo una por una y anota qué muestra cada una:

```python
>>> 3 + 4 * 2
>>> type(3.5)
>>> "IA" * 3
>>> nombre_modelo = "RandomForest"
>>> nombre_modelo
>>> dir(nombre_modelo)[-5:]
>>> help(str.upper)
>>> exit()
```

Responde por escrito: ¿qué diferencia notas entre escribir código en el intérprete y ejecutar un archivo `.py`? ¿Para qué sirve `dir()`? ¿Qué te mostró `help()`?

**Resultado esperado:** aquí no hay una sola respuesta correcta. Lo que importa es que hayas ejecutado cada línea y puedas explicar con tus palabras qué hace cada una.

---

## Ejercicio 2 — Variables y tipos de datos
**Aprendizaje específico:** Aplica lenguaje de programación Python.

**Contexto:** Vas a anotar los datos de una prueba (experimento) de entrenamiento. Una variable es como una caja con etiqueta donde guardas un dato. El tipo de dato dice qué clase de cosa hay en la caja: texto, número con decimales, número entero, sí/no, etc.

**Enunciado:** Crea variables para representar un experimento, usando el tipo de dato correcto para cada una:
- Nombre del modelo: `"RandomForest"`
- Accuracy obtenida: `0.87`
- Número de épocas: `20`
- ¿Convergió?: `True`
- Observaciones: sin observaciones (usa el valor que significa "nada" en Python)

Muestra cada variable junto con su tipo usando `type()` (la función que te dice qué clase de dato es).

**Código de partida:**
```python
nombre_modelo = ____
accuracy = ____
epocas = ____
convergio = ____
observaciones = ____

print(nombre_modelo, type(nombre_modelo))
print(accuracy, type(accuracy))
print(epocas, type(epocas))
print(convergio, type(convergio))
print(observaciones, type(observaciones))
```

**Resultado esperado:**
```
RandomForest <class 'str'>
0.87 <class 'float'>
20 <class 'int'>
True <class 'bool'>
None <class 'NoneType'>
```

---

## Ejercicio 3 — Operadores
**Aprendizaje específico:** Aplica lenguaje de programación Python.

**Contexto:** Quieres comparar dos experimentos y sacar números nuevos a partir de los que ya tienes. Los operadores son los símbolos que hacen cuentas (como `-`) o comparaciones (como `>`, que pregunta "¿es mayor?").

**Enunciado:** Con la accuracy de dos experimentos, calcula el error de cada uno (`1 - accuracy`, o sea, lo que le faltó para acertar todo), la diferencia de accuracy entre ambos, y usa un operador de comparación para decidir cuál modelo es mejor.

**Código de partida:**
```python
accuracy_modelo_a = 0.87
accuracy_modelo_b = 0.91

error_a = ____
error_b = ____
diferencia = ____
b_es_mejor = ____  # True si b tiene mayor accuracy que a

print(f"Error A: {error_a:.2f}")
print(f"Error B: {error_b:.2f}")
print(f"Diferencia de accuracy: {diferencia:.2f}")
print(f"¿B es mejor que A?: {b_es_mejor}")
```

**Resultado esperado:**
```
Error A: 0.13
Error B: 0.09
Diferencia de accuracy: 0.04
¿B es mejor que A?: True
```

---

## Ejercicio 4 — Listas
**Aprendizaje específico:** Aplica lenguaje de programación Python.

**Contexto:** Hiciste 5 experimentos y quieres guardar todas sus accuracy juntas. Una lista es como una fila de casillas donde guardas varios datos en orden, y puedes agregar, quitar u ordenar lo que hay adentro.

**Enunciado:** Crea una lista con las accuracy `[0.75, 0.82, 0.91, 0.68, 0.87]`. Agrega un sexto valor `0.95`, elimina el valor `0.68`, ordénala de mayor a menor, y muestra el mejor resultado (el primer elemento después de ordenar) y el total de experimentos.

**Código de partida:**
```python
accuracies = [0.75, 0.82, 0.91, 0.68, 0.87]

# TODO: agregar 0.95 al final


# TODO: eliminar 0.68


# TODO: ordenar de mayor a menor


print(accuracies)
print("Mejor accuracy:", ____)
print("Total de experimentos:", ____)
```

**Resultado esperado:**
```
[0.95, 0.91, 0.87, 0.82, 0.75]
Mejor accuracy: 0.95
Total de experimentos: 5
```

---

## Ejercicio 5 — Tuplas y conjuntos
**Aprendizaje específico:** Aplica lenguaje de programación Python.

**Contexto:** Los hiperparámetros (los ajustes que tú eliges antes de entrenar, como las perillas de una máquina) de un experimento ya terminado no deberían cambiar. Para eso sirve una tupla: es como una lista que queda sellada y no se puede modificar. Además, quieres saber cuántos modelos *distintos* has probado. Para eso sirve un conjunto: es como una bolsa que no guarda repetidos.

**Enunciado:**
1. Crea una tupla `hiperparametros` con `(0.01, 20, "adam")` (learning rate o velocidad de aprendizaje, épocas, optimizador o método que ajusta el modelo). Intenta cambiar el primer valor y anota en un comentario del código qué error muestra Python.
2. Crea un conjunto `modelos_probados` a partir de esta lista con nombres repetidos: `["RandomForest", "SVM", "RandomForest", "KNN", "SVM"]`. Muestra el conjunto resultante y cuántos elementos tiene.

**Código de partida:**
```python
hiperparametros = ____
# TODO: descomenta la siguiente línea, ejecútala para ver el error, y vuelve a comentarla
# hiperparametros[0] = 0.1

nombres_con_repetidos = ["RandomForest", "SVM", "RandomForest", "KNN", "SVM"]
modelos_probados = ____

print(hiperparametros)
print(modelos_probados)
print("Modelos distintos probados:", ____)
```

**Resultado esperado (el orden del set puede variar):**
```
(0.01, 20, 'adam')
{'RandomForest', 'SVM', 'KNN'}
Modelos distintos probados: 3
```
Y como comentario en tu código, el error que obtuviste al intentar modificar la tupla.

---

## Ejercicio 6 — Diccionarios
**Aprendizaje específico:** Aplica lenguaje de programación Python.

**Contexto:** Un experimento tiene varios datos que van juntos. Un diccionario los guarda mejor que muchas variables sueltas. Funciona como un directorio de teléfonos: buscas por el nombre (la llave) y encuentras el dato (el valor).

**Enunciado:** Representa el experimento del Ejercicio 2 como un diccionario con llaves `"modelo"`, `"accuracy"`, `"epocas"`, `"convergio"`. Agrega una nueva llave `"dataset_size"` con valor `5000`. Muestra el valor de accuracy usando su llave, y luego todas las llaves del diccionario.

**Código de partida:**
```python
experimento = {
    ____
}

# TODO: agregar la llave "dataset_size" con valor 5000


print("Accuracy:", ____)
print("Llaves:", ____)
```

**Resultado esperado:**
```
Accuracy: 0.87
Llaves: dict_keys(['modelo', 'accuracy', 'epocas', 'convergio', 'dataset_size'])
```

---

## Ejercicio 7 — Condicionales
**Aprendizaje específico:** Aplica lenguaje de programación Python.

**Contexto:** Quieres que el programa decida solo si un experimento es lo bastante bueno para usarse en la vida real (producción). Un condicional es una pregunta de "si pasa esto, haz aquello", como "si llueve, llevo paraguas".

**Enunciado:** Para cada valor de `accuracy` en la lista dada, muestra:
- `"Excelente"` si accuracy >= 0.9
- `"Aceptable"` si 0.75 <= accuracy < 0.9
- `"Insuficiente"` en cualquier otro caso

Además, usa `match` (que compara un valor con varias opciones, como un menú) para mostrar el nombre completo de un optimizador a partir de su abreviación (`"adam"`, `"sgd"`, `"rms"`; cualquier otro caso muestra `"Desconocido"`).

**Código de partida:**
```python
for accuracy in [0.95, 0.80, 0.60]:
    if ____:
        print("Excelente")
    elif ____:
        print("Aceptable")
    else:
        print(____)

optimizador = "sgd"
match optimizador:
    case "adam":
        print("Adaptive Moment Estimation")
    case ____:
        print(____)
    case ____:
        print(____)
    case _:
        print("Desconocido")
```

**Resultado esperado:**
```
Excelente
Aceptable
Insuficiente
Stochastic Gradient Descent
```

---

## Ejercicio 8 — Bucles
**Aprendizaje específico:** Aplica lenguaje de programación Python.

**Contexto:** Tienes una lista de experimentos (diccionarios) y necesitas recorrerla uno por uno para sacar cuentas. Un bucle repite una tarea muchas veces sin que la escribas cada vez, como revisar una pila de exámenes uno tras otro.

**Enunciado:** Usa un `for` (repite una vez por cada elemento de la lista) para calcular la suma total de accuracy y encontrar el modelo con mejor accuracy. Luego usa un `while` (repite mientras algo siga siendo cierto) para mostrar una cuenta regresiva de "épocas restantes" desde `3` hasta `0`.

**Código de partida:**
```python
experimentos = [
    {"modelo": "RandomForest", "accuracy": 0.87},
    {"modelo": "SVM", "accuracy": 0.91},
    {"modelo": "KNN", "accuracy": 0.78},
]

suma_accuracy = 0
mejor_modelo = None
mejor_accuracy = 0

for exp in experimentos:
    ____  # sumar exp["accuracy"] a suma_accuracy
    if ____:
        mejor_accuracy = exp["accuracy"]
        mejor_modelo = exp["modelo"]

promedio = suma_accuracy / len(experimentos)
print(f"Promedio de accuracy: {promedio:.3f}")
print(f"Mejor modelo: {mejor_modelo} ({mejor_accuracy})")

epocas_restantes = 3
while ____:
    print("Épocas restantes:", epocas_restantes)
    ____
```

**Resultado esperado:**
```
Promedio de accuracy: 0.853
Mejor modelo: SVM (0.91)
Épocas restantes: 3
Épocas restantes: 2
Épocas restantes: 1
```

---

## Ejercicio 9 — Funciones
**Aprendizaje específico:** Aplica lenguaje de programación Python.

**Contexto:** Clasificar accuracy (Ejercicio 7) y calcular promedios (Ejercicio 8) se repite mucho. Ya es hora de guardar cada tarea en una función, que es como una receta con nombre: la escribes una vez y la usas cuantas veces quieras.

**Enunciado:** Escribe `clasificar_experimento(accuracy)` que **retorne** (devuelva el resultado, no lo muestre en pantalla) `"Excelente"`, `"Aceptable"` o `"Insuficiente"`. Escribe `promedio_accuracy(lista_experimentos)` que retorne el promedio de accuracy de una lista de diccionarios. Usa una función `lambda` (una función muy corta, escrita en una sola línea y sin nombre) para ordenar la lista de experimentos por accuracy, de mayor a menor.

**Código de partida:**
```python
def clasificar_experimento(accuracy):
    ____

def promedio_accuracy(lista_experimentos):
    ____

experimentos = [
    {"modelo": "RandomForest", "accuracy": 0.87},
    {"modelo": "SVM", "accuracy": 0.91},
    {"modelo": "KNN", "accuracy": 0.78},
]

print(clasificar_experimento(0.91))
print(f"Promedio: {promedio_accuracy(experimentos):.3f}")

experimentos_ordenados = sorted(experimentos, key=____)
print([e["modelo"] for e in experimentos_ordenados])
```

**Resultado esperado:**
```
Excelente
Promedio: 0.853
['SVM', 'RandomForest', 'KNN']
```

---

## Ejercicio 10 — Manejo de errores
**Aprendizaje específico:** Aplica lenguaje de programación Python.

**Contexto:** A veces los datos de un experimento llegan mal escritos (la accuracy viene como texto, o con un número imposible). El programa no debería romperse por eso. Es como cuando alguien te da un dato mal y, en vez de enojarte, avisas "este dato no sirve" y sigues con el trabajo.

**Enunciado:** Escribe `validar_accuracy(valor)` que intente convertir `valor` a `float` (número con decimales) y revise que esté entre 0 y 1. Con `try/except` (intenta algo y, si falla, reacciona sin romperse) debe manejar el caso en que `valor` no se pueda convertir a número. Además debe lanzar (`raise`, que significa "avisar de un error a propósito") un error propio cuando el número esté fuera de rango. Pruébala con `"0.87"`, `"abc"` y `"1.5"`.

**Código de partida:**
```python
def validar_accuracy(valor):
    try:
        numero = ____
        if ____:
            raise ValueError("Accuracy fuera de rango")
        return numero
    except ValueError as e:
        print(f"Dato inválido ({valor}): {e}")
        return None

for valor in ["0.87", "abc", "1.5"]:
    resultado = validar_accuracy(valor)
    print("Resultado:", resultado)
```

**Resultado esperado:**
```
Resultado: 0.87
Dato inválido (abc): could not convert string to float: 'abc'
Resultado: None
Dato inválido (1.5): Accuracy fuera de rango
Resultado: None
```

---

## Ejercicio 11 — Manejo de archivos
**Aprendizaje específico:** Aplica lenguaje de programación Python.

**Contexto:** No quieres perder el historial de experimentos cuando cierras el programa, así que hay que guardarlo en un archivo en el disco, como anotar en un cuaderno para no depender de la memoria.

**Enunciado:** Usando `with open(...)` (abre un archivo y lo cierra solo al terminar), escribe en `historial.txt` una línea por experimento con formato `modelo,accuracy`. Vuelve a abrir el archivo para leerlo y, por cada línea, muestra modelo y accuracy separados con `.split(",")` (que corta el texto en pedazos donde hay una coma).

**Código de partida:**
```python
experimentos = [
    {"modelo": "RandomForest", "accuracy": 0.87},
    {"modelo": "SVM", "accuracy": 0.91},
]

with open("historial.txt", ____) as archivo:
    for exp in experimentos:
        archivo.write(____)

with open("historial.txt", ____) as archivo:
    for linea in archivo:
        modelo, accuracy = ____
        print(f"Modelo: {modelo}, Accuracy: {accuracy.strip()}")
```

**Resultado esperado:**
```
Modelo: RandomForest, Accuracy: 0.87
Modelo: SVM, Accuracy: 0.91
```

---

## Ejercicio 12 — Módulos
**Aprendizaje específico:** Aplica lenguaje de programación Python.

**Contexto:** Todo lo que hiciste en los ejercicios anteriores está en un solo archivo. En un proyecto real se separa en módulos (archivos de Python que se pueden usar desde otros archivos), como ordenar tus útiles en cajones distintos: uno con las funciones y otro desde donde se empieza a correr el programa.

**Enunciado:** Crea dos archivos:
- `experimentos.py`: contiene `clasificar_experimento` y `promedio_accuracy` del Ejercicio 9.
- `main.py`: importa (trae) esas funciones desde `experimentos.py` y las usa con una lista de experimentos para mostrar el promedio y la clasificación del mejor experimento.

**Código de partida (`experimentos.py`):**
```python
def clasificar_experimento(accuracy):
    ____

def promedio_accuracy(lista_experimentos):
    ____
```

**Código de partida (`main.py`):**
```python
from ____ import ____

experimentos = [
    {"modelo": "RandomForest", "accuracy": 0.87},
    {"modelo": "SVM", "accuracy": 0.91},
    {"modelo": "KNN", "accuracy": 0.78},
]

promedio = ____
mejor = max(experimentos, key=lambda e: e["accuracy"])

print(f"Promedio: {promedio:.3f}")
print(f"Mejor modelo ({mejor['modelo']}): {clasificar_experimento(mejor['accuracy'])}")
```

**Resultado esperado (al ejecutar `main.py`):**
```
Promedio: 0.853
Mejor modelo (SVM): Excelente
```
