# Portafolio de evidencias: Análisis inferencial de datos

Guía de referencia sobre qué debe contener el portafolio de la actividad **EIARV011_A6** (Semana 6 — Fundamentos para IA), construida a partir del enunciado de la actividad y su anexo.

---

## 1. Qué es y para qué sirve

El portafolio es el **producto principal a evaluar** de la actividad. No es un resumen ni una portada con enlaces: es la compilación estructurada y visual de todo el proceso de análisis inferencial —desde el planteamiento del problema hasta las conclusiones— construida en una herramienta digital (Genially, Wix o Google Sites) y **exportada como PDF** con todo su contenido visible.

El *notebook* (Colab, Jupyter o Anaconda) es un segundo entregable independiente: contiene el código reproducible y las salidas ejecutadas. El portafolio debe mostrar los resultados de ese notebook (tablas, gráficas, cifras), no limitarse a enlazarlo.

---

## 2. Estructura completa

### 2.1 Portada
- Título del trabajo.
- Nombre completo del estudiante (o de cada integrante, si es un equipo de trabajo).
- Nombre del curso y número de la semana.
- Nombre del docente.
- Fecha de entrega.

### 2.2 Tabla de contenido
Estructura clara y precisa de las secciones del portafolio (ver el anexo de la actividad para el formato sugerido).

### 2.3 Introducción
Debe responder, como mínimo:
- ¿Cuál es el propósito del portafolio?
- ¿Cuál es la importancia del análisis inferencial en la toma de decisiones basada en datos?
- Breve descripción del contexto del *dataset* trabajado y el problema planteado.

### 2.4 Contenido (núcleo del portafolio)

Cada uno de estos puntos debe aparecer como una sección propia, con evidencia real (no solo texto):

1. **Contexto del *dataset* y planteamiento del problema, con hipótesis (H0 y H1)**
   - ¿Qué representa el *dataset*?
   - ¿Cuál es el problema que se quiere responder con inferencia?
   - Pregunta investigable clara.
   - Hipótesis nula (H0) y alternativa (H1) formuladas explícitamente — no basta con que aparezcan sueltas dentro de un `print()` del código; deben quedar escritas en el portafolio.

2. **Identificación y clasificación de variables**
   - Variable dependiente (idealmente numérica) y variable independiente (categórica con 2+ grupos, o numérica si es un análisis de correlación).
   - Tipo de cada variable y justificación de por qué se eligió.

3. **Descripción de la muestra y tamaño de los grupos**
   - Número total de registros (n).
   - Tamaño por grupo (n1, n2, n3…) si aplica.
   - Criterios de inclusión/exclusión, si se filtraron datos (valores nulos, duplicados, etc.).

4. **Estadística descriptiva y visualización de datos**
   - Medidas descriptivas: media, mediana, desviación estándar, mínimo/máximo, cuartiles.
   - Visualizaciones mínimas, **insertadas como imágenes reales generadas por el propio análisis** (no ilustraciones genéricas):
     - Histograma o densidad de la variable numérica.
     - Boxplot o violin plot por grupo (si aplica).
     - Diagrama de dispersión si se analiza relación numérica-numérica.

5. **Evaluación de supuestos**
   - **Normalidad (obligatorio):** prueba de Shapiro-Wilk (por muestra completa y/o por grupo), con estadístico, p-value e interpretación (p < 0.05 → evidencia contra normalidad; p ≥ 0.05 → no se rechaza, con cautela).
   - **Homogeneidad de varianzas** (si aplica): prueba de Levene, con estadístico, p-value e interpretación.

6. **Selección y justificación del análisis inferencial**
   - Explicar la prueba elegida en función de: tipo de variables, resultado de normalidad, resultado de homogeneidad de varianzas y tamaño de muestra.
   - Regla para comparar grupos (la misma de [`02_Pruebas_Hipotesis_conceptos.md`](../02_Pruebas_Hipotesis_conceptos.md), sección 4):

     | Qué muestran los datos | 2 grupos | 3 o más grupos |
     |---|---|---|
     | Normalidad en todos los grupos y varianzas homogéneas | t de Student | ANOVA |
     | Normalidad en todos los grupos y varianzas distintas | t de Welch | ANOVA de Welch |
     | Falla la normalidad, pero los grupos son grandes (orientativamente, 30 o más cada uno) | t (Student o Welch, según Levene); Mann-Whitney U como verificación | ANOVA (de Welch si las varianzas difieren); Kruskal-Wallis como verificación |
     | Falla la normalidad y algún grupo es pequeño | Mann-Whitney U | Kruskal-Wallis |

   - Las hipótesis deben corresponder a la prueba: la prueba t y ANOVA comparan **medias**; Mann-Whitney U y Kruskal-Wallis comparan **rangos**.
   - Si un ANOVA resulta significativo, añadir una prueba post-hoc (por ejemplo, Tukey).
   - Dos variables numéricas → correlación de Pearson (relación lineal) o de Spearman (relación monótona, o con valores extremos).

7. **Presentación e interpretación de resultados**
   - Resultado de la prueba: estadístico y p-value.
   - Decisión sobre H0 (se rechaza / no se rechaza) con el nivel de significancia usado (α = 0.05).
   - Interpretación en función del problema planteado (qué significa el resultado en términos del contexto real del *dataset*, no solo en términos estadísticos).
   - Idealmente, complementar el p-value con una medida del tamaño del efecto (d de Cohen, correlación biserial por rangos, η², etc.) y aclarar que significancia estadística no equivale a relevancia práctica ni a causalidad (más aún si el *dataset* es observacional).

### 2.5 Conclusiones
Reflexión argumentada que responda:
- ¿Qué se aprendió sobre los supuestos estadísticos?
- ¿Qué limitaciones tuvo el *dataset*?
- ¿Qué análisis adicionales o mejoras futuras se podrían hacer con más información?

### 2.6 Referencias bibliográficas
En formato APA. Deben incluir como mínimo la fuente del *dataset* y, si se citaron, los recursos básicos/complementarios del curso. Si se usó una herramienta de IA como apoyo (redacción, estructuración de referencias, etc.), es buena práctica declararlo explícitamente y aclarar qué se validó de forma propia.

---

## 3. Requisitos de forma y de entrega

- **Coherencia visual y organizativa** en todo el portafolio (mismo estilo, orden lógico entre secciones).
- **Ortografía y redacción** cuidadas. Solo con 0 errores se obtiene el puntaje máximo de ese criterio (0.5); con 1 a 4 errores, 0.3; con 5 a 7, 0.2; con 8 o más, 0.1. Los errores repetidos no se cuentan.
- El archivo a subir a la plataforma debe ser **un único PDF, exportado completo desde la herramienta digital usada** (Genially, Wix o Google Sites) — no la portada con enlaces, ni un documento aparte que solo remita al portafolio.
- **Confirma con tu docente:** el punto 8 de las indicaciones del enunciado pide además un documento Word con los datos de portada y, en la segunda página, el enlace del portafolio; la sección *Forma de entrega* pide el PDF único.
- Adjuntar el **enlace público del notebook** (Colab o Jupyter) con permisos de visualización habilitados para "cualquier persona con el enlace".
- Verificar que el código del notebook sea reproducible y que **las salidas estén visibles** (todas las celdas ejecutadas, sin errores).
- Nombrar el archivo como: `primerapellido_primernombre_nombredelaactividad` (ej. `romero_luis_portafoliodeevidencias`).

---

## 4. Rúbrica de evaluación (resumen)

En cada celda, el número inicial son los puntos que aporta ese nivel en ese criterio. Entre paréntesis, en el encabezado, la nota total si todos los criterios quedan en el mismo nivel.

| Criterio | No evaluable (0) | Insuficiente (1.9) | Regular (2.9) | Bueno (3.9) | Excelente (5) |
|---|---|---|---|---|---|
| **Ortografía, gramática, cohesión y coherencia** | **0** · Plagio total, otra actividad o no entregó | **0.1** · 8+ errores, ideas inconexas, sin referencias | **0.2** · 5-7 errores, ambiguo, referencias sin formato APA | **0.3** · 1-4 errores, claro pero con imprecisiones, errores en APA | **0.5** · Sin errores, claro y fluido, referencias en APA |
| **Planteamiento del problema y coherencia inferencial** | **0** · Plagio total, otra actividad o no entregó | **0.6** · Hipótesis mal formuladas o sin relación con el análisis | **0.9** · Hipótesis ambiguas, inconsistencias metodológicas | **1.2** · Preguntas e hipótesis adecuadas, leves imprecisiones | **1.5** · Pregunta clara, H0/H1 bien estructuradas, alineación total problema-supuestos-prueba-conclusiones |
| **Aplicación del análisis estadístico e interpretación de resultados** | **0** · Plagio total, otra actividad o no entregó | **0.6** · Prueba incorrecta o sin interpretación | **0.9** · Aplicación parcial o interpretación superficial | **1.2** · Pruebas correctas, justificación o interpretación con limitaciones menores | **1.5** · Descriptiva correcta, supuestos validados, prueba justificada, interpretación rigurosa del estadístico y el p-value |
| **Integración de visualización, análisis y reflexión crítica** | **0** · Plagio total, otra actividad o no entregó | **0.6** · Sin integración visual y analítica, o sin reflexión | **0.9** · Visualizaciones básicas, poca articulación | **1.2** · Visualizaciones y análisis adecuados, reflexión general | **1.5** · Integración plena, comprensión de supuestos, limitaciones y proyecciones futuras |

*(Puntajes máximos por criterio: 0.5 / 1.5 / 1.5 / 1.5 → total 5.0)*

---

## 5. Errores frecuentes a evitar

Con base en la revisión de entregas reales de esta actividad, estos son los problemas que más bajan la nota y son fáciles de prevenir:

1. **Subir solo la portada con enlaces en el PDF**, dejando el desarrollo real únicamente en Genially/Sites/Colab. El PDF entregado a la plataforma debe ser la exportación *completa* del portafolio.
2. **No editar la plantilla del portafolio.** Elegir una plantilla de Genially/Wix y dejar el texto de ejemplo ("Lorem ipsum...", "Escribe un título aquí...") sin reemplazar. Es el error más grave y frecuente: el portafolio debe revisarse página por página antes de compartir el enlace.
3. **Enlace de Colab sin permisos o roto.** Confirmar que el enlace configurado como "Cualquier persona con el enlace puede ver" abre correctamente desde una ventana distinta (idealmente de incógnito) antes de entregarlo.
4. **No formular H0/H1 de forma explícita** en el portafolio (aparecen solo dentro del código, no como texto redactado).
5. **Elegir la prueba equivocada:** aplicar t de Student o ANOVA sin haber comprobado realmente normalidad y homogeneidad de varianzas, o ignorar el resultado de esas pruebas cuando contradice la prueba elegida.
6. **Mostrar solo texto, sin las gráficas reales** generadas por el propio análisis (o usar imágenes genéricas/ilustrativas en su lugar).
7. **Entregar el desarrollo de otra actividad** (por ejemplo, el taller de librerías de Python) en vez del análisis inferencial pedido esta semana.
8. **No incluir referencias**, o incluir una lista de referencias que no corresponde al trabajo entregado (copiada de otra entrega o plantilla).

---

## 6. Bibliografía recomendada

Referencias en español, de editoriales colombianas y españolas, que fortalecen el desarrollo de la actividad y son citables en formato APA dentro del portafolio.

**Estadística inferencial y prueba de hipótesis**

- González García, L. M., y Jiménez, J. A. (2025). *Inferencia estadística*. Editorial Universidad Nacional de Colombia. https://portaldelibros.unal.edu.co/gpd-inferencia-estadyustica-9789585057685-68a8cc712975c.html
- Díaz, M. (2022). *Estadística inferencial aplicada* (2.ª ed.). Editorial Universidad del Norte. https://editorial.uninorte.edu.co/gpd-estadistica-inferencial-aplicada-2-edicion-9789587893526.html

**Python para análisis de datos**

- McKinney, W. (2023). *Python para análisis de datos* (3.ª ed.). Anaya Multimedia. https://anayamultimedia.es/libro/titulos-especiales/python-para-analisis-de-datos-wes-mckinney-9788441546837/
- Toro López, F. J. (2022). *Ciencia de los datos con Python*. Ecoe Ediciones. https://www.ecoeediciones.com/wp-content/uploads/2022/05/Ciencia-de-los-datos-con-python-1ra-edicion-contenido.pdf

**Visualización de datos**

- Nussbaumer Knaflic, C. (2017). *Storytelling con datos: Visualización de datos para profesionales*. Anaya Multimedia. https://www.casadellibro.com.co/libro-storytelling-con-datos-visualizacion-de-datos-para-profesionales/9788441539303/5897321

**Big Data / análisis con Python (complementaria)**

- García Ruiz, Y., y Sarasa Cabezuelo, A. (2017). *Big Data: Análisis de datos con Python*. Garceta. https://www.garceta.es/catalogo/libro.php?ISBN=978-84-1622-883-6

---

## 7. Fuentes

- Enunciado de la actividad: [`EIARV011_A6.md`](../Semana_6_Actividad/EIARV011_A6.md)
- Anexo con los pasos sugeridos: [`EIARV011_A6_Anexo.md`](../Semana_6_Actividad/EIARV011_A6_Anexo.md)
- Ejemplo desarrollado: [explicación paso a paso](EIARV011_A6_Desarrollo_actividad.md) y [notebook](EIARV011_A6_Notebook_01.ipynb)
