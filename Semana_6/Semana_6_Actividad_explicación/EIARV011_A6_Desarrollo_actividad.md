# El análisis de la Semana 6, explicado paso a paso

Este documento explica el análisis de la actividad [`EIARV011_A6.md`](../Semana_6_Actividad/EIARV011_A6.md) con el
archivo `StudentsPerformance.csv` (las notas de 1000 estudiantes). Sigue los pasos del
[anexo](../Semana_6_Actividad/EIARV011_A6_Anexo.md), para que te sirva de guía. **No es el portafolio:** al tuyo
le hacen falta, además, portada, tabla de contenido, introducción y diseño propio.

---

## Paso 1 — Cargar el archivo y mirarlo por primera vez

Imagina que te regalan una caja con 1000 fichas, una por cada estudiante. Cada ficha dice si es hombre o mujer, a
qué grupo étnico pertenece, cuánto estudiaron sus papás, qué tipo de almuerzo tiene (estándar, o gratuito o de
precio reducido), si hizo un curso antes del examen y las notas que sacó en matemáticas, lectura y escritura.

Lo primero fue abrir la caja y contar: son 1000 fichas, ninguna tiene casillas en blanco y ninguna está repetida.

## Paso 2 — ¿De qué trata esto y qué queremos averiguar?

**¿Qué representa este archivo?** Puntajes de tres exámenes junto con información de cada estudiante. La ficha de
Kaggle (Seshapanpu, s.f.) dice que son estudiantes de secundaria de Estados Unidos, pero cita como fuente una
página de *datos generados* que ya no está disponible. No pudimos confirmar que sean registros reales: sirven para
aprender el método.

**El problema:** algunos estudiantes completaron un curso de preparación y otros no. Queremos saber: **¿el puntaje
promedio de matemáticas es distinto entre los dos grupos, o la diferencia podría ser pura casualidad?**

**Nuestra apuesta (las hipótesis):**

- **H0:** μ(con curso) = μ(sin curso). En promedio, los dos grupos sacan la misma nota.
- **H1:** μ(con curso) ≠ μ(sin curso). En promedio, sacan notas distintas.

La letra μ ("mu") es el promedio de toda la población de cada grupo, no solo de las fichas que tenemos.

## Paso 3 — ¿Qué vamos a medir y comparar?

De las 8 columnas elegimos dos:

- **La nota de matemáticas** (`math score`): la **variable dependiente**, numérica, de 0 a 100. Es como la altura de
  una planta: lo que observamos.
- **Si completó el curso** (`test preparation course`): la **variable independiente**, categórica, con 2 opciones
  (`completed` y `none`). La usamos para separar los grupos.

## Paso 4 — ¿Cuántos estudiantes hay en cada grupo?

- **642** no completaron el curso.
- **358** sí lo completaron.

Usamos las 1000 fichas, sin excluir ninguna.

## Paso 5 — Resumir y dibujar (estadística descriptiva)

Antes de sacar conclusiones grandes, resumimos lo que ya vemos.

| Medida | Sin curso (`none`) | Con curso (`completed`) |
|---|---|---|
| Estudiantes (n) | 642 | 358 |
| Media | 64.08 | 69.70 |
| Mediana | 64 | 69 |
| Desviación estándar | 15.19 | 14.44 |
| Mínimo | 0 | 23 |
| Cuartil 1 (25 %) | 54 | 60 |
| Cuartil 3 (75 %) | 74.75 | 79 |
| Máximo | 100 | 100 |

**Histograma:** la mayoría de las notas está cerca del centro, con forma parecida a una campana y una cola algo más
larga hacia las notas bajas.

![Histograma del puntaje de matemáticas](figuras/histograma.png)

**Boxplot:** compara los dos grupos. La caja de quienes completaron el curso está un poco más arriba.

![Boxplot del puntaje de matemáticas por grupo](figuras/boxplot.png)

**Gráfico de puntos (extra):** quienes puntúan alto en lectura suelen puntuar alto en escritura (r = 0.955). No
responde nuestra pregunta; solo aporta contexto.

![Dispersión de lectura y escritura](figuras/dispersion.png)

Con esto vemos una diferencia de unos 5.6 puntos. **Todavía no basta:** hay que comprobar si podría deberse al azar
de quiénes quedaron en la muestra.

## Paso 6 — Revisar los supuestos

Es como probar el agua con el dedo antes de meterse a la piscina.

| Revisión | Prueba | Resultado | Qué significa |
|---|---|---|---|
| Normalidad, sin curso | Shapiro-Wilk | W = 0.9921, p = 0.0018 | p < 0.05: se rechaza la normalidad |
| Normalidad, con curso | Shapiro-Wilk | W = 0.9937, p = 0.139 | p ≥ 0.05: no se rechaza |
| Variedad parecida | Levene | W = 0.5330, p = 0.4655 | p ≥ 0.05: varianzas homogéneas |

## Paso 7 — Elegir la herramienta

Para decidir miramos tres cosas: la normalidad, las varianzas **y el tamaño de los grupos**.

| Qué muestran los datos (2 grupos) | Herramienta |
|---|---|
| Normalidad en ambos y varianzas homogéneas | t de Student |
| Normalidad en ambos y varianzas distintas | t de Welch |
| Falla la normalidad, pero los grupos son grandes (orientativamente, 30 o más) | t (Student o Welch), y Mann-Whitney U para comprobar |
| Falla la normalidad y algún grupo es pequeño | Mann-Whitney U |

Estamos en la tercera fila: un grupo no pasó la normalidad, pero hay 642 y 358 estudiantes. Con tantos datos, los
promedios se portan casi "normal" (es el **Teorema del Límite Central**). Como las varianzas son parecidas:

- **Herramienta principal: t de Student.** Compara promedios, que es justo lo que dicen H0 y H1.
- **Comprobación: Mann-Whitney U.** No necesita la campana; compara las posiciones (rangos) de las notas, no los
  promedios.

## Paso 8 — El resultado y qué significa

| Herramienta | Estadístico | p-value |
|---|---|---|
| t de Student (principal) | t = 5.70 (gl = 998) | 0.0000000154 |
| Mann-Whitney U (comprobación) | U = 91424 | 0.0000000802 |

Los dos p-values son muchísimo más pequeños que 0.05: si en promedio los grupos fueran iguales, sería rarísimo ver
una diferencia así. **Se rechaza H0.**

**¿Qué tan grande es la diferencia?**

- Quienes completaron el curso promedian **5.62 puntos más** (69.70 frente a 64.08).
- El intervalo de confianza del 95 % va de **3.69 a 7.55 puntos**.
- La **d de Cohen es 0.38**: un efecto entre pequeño (0.2) y mediano (0.5). La correlación biserial por rangos,
  0.20, apunta en la misma dirección.

**Un cuidado importante:** el curso de preparación **está asociado** con notas más altas, pero estos datos **no
permiten afirmar que sea la causa**. Nadie sorteó quién tomaba el curso; quizá quienes se inscribieron ya eran
distintos (por ejemplo, más motivados).

## Paso 9 — Conclusiones

**Sobre los supuestos:** hay que revisarlos antes de elegir la herramienta, pero no deciden solos: también cuenta
cuántos datos hay en cada grupo. Aquí las dos herramientas llevaron a la misma decisión.

**Limitaciones de estos datos:**

- Son observacionales: pueden existir otras razones detrás de la diferencia.
- No pudimos confirmar que sean registros reales, así que no conviene aplicar las conclusiones a una población
  concreta.
- No sabemos cuánto duró el curso ni cómo se impartió.

**Qué más se podría investigar:** si el patrón se repite en lectura y escritura; qué ocurre al considerar también
el nivel educativo de los padres, con regresión o ANOVA de dos factores (Bedre, 2021); y un experimento que asigne
al azar quién toma el curso.

## Resumen de una línea por paso

1. **Datos:** 1000 estudiantes, sin datos faltantes ni repetidos.
2. **Pregunta:** ¿el promedio de matemáticas es distinto según se haya completado el curso?
3. **Variables:** nota de matemáticas (dependiente) y curso de preparación (independiente).
4. **Grupos:** 642 sin curso, 358 con curso.
5. **Promedios:** 64.08 y 69.70.
6. **Supuestos:** un grupo no pasó la normalidad; las varianzas son homogéneas.
7. **Herramienta:** t de Student (grupos grandes), comprobada con Mann-Whitney U.
8. **Resultado:** se rechaza H0; diferencia de 5.62 puntos (d = 0.38).
9. **Conclusión:** completar el curso está asociado con notas más altas; no se puede afirmar que sea la causa.

## Referencias

Bedre, R. (2021). *ANOVA using Python (with examples)*. Data science blog.
https://www.reneshbedre.com/blog/anova.html

Seshapanpu, J. (s.f.). *Students performance in exams* [Conjunto de datos]. Kaggle.
https://www.kaggle.com/datasets/spscientist/students-performance-in-exams

---

*El código, las tablas y las gráficas de este análisis están en el notebook `EIARV011_A6_Notebook_01.ipynb`, de esta
misma carpeta.*
