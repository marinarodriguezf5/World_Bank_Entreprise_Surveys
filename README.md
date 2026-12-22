# 📊 Diagnóstico de Infraestructura Digital: España vs. Italia (2024)

### Análisis de tiempos de instalación, costes y estabilidad de la conexión a internet empresarial

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-444876?style=for-the-badge)

---

## 📌 1. Descripción del proyecto

Este proyecto tiene como objetivo analizar y comparar la infraestructura digital de las empresas de España e Italia durante 2024, utilizando datos oficiales del **World Bank Enterprise Surveys**.

A través de un proceso de extracción, transformación y carga (ETL), consultas SQL y análisis exploratorio de datos (EDA), se investigan tres aspectos fundamentales de la conectividad empresarial:

- **Tiempo de instalación:** ¿Cuántos días tarda una empresa en obtener una nueva conexión a internet?
- **Coste de instalación:** ¿Cuánto cuesta contratar e instalar una conexión?
- **Estabilidad de la conexión:** ¿Qué porcentaje de empresas experimenta cortes o lentitud en internet?

El análisis busca identificar diferencias entre ambos países, detectar los sectores y tamaños de empresa más afectados y transformar los resultados en recomendaciones estratégicas para mejorar la infraestructura digital empresarial.

## 🎯 2. Contexto y problema de negocio

Un consorcio de bancos de desarrollo regionales y cámaras de comercio necesita identificar dónde existen mayores barreras de acceso y estabilidad de internet empresarial en España e Italia.

El objetivo es disponer de evidencia que permita decidir dónde sería más conveniente destinar recursos económicos:

- Financiar los costes de instalación de nuevas conexiones.
- Reducir los tiempos de espera para obtener internet.
- Mejorar la estabilidad de las conexiones mediante sistemas de respaldo.

**Pregunta principal del proyecto:**

¿En qué país y en qué segmentos empresariales existen mayores dificultades relacionadas con los costes, los tiempos de instalación y la estabilidad de la conexión a internet?

## 🎯 3. Objetivos del análisis

### Objetivo general

Evaluar las diferencias en infraestructura digital empresarial entre España e Italia mediante el análisis de indicadores de conectividad, identificando oportunidades de mejora y posibles líneas de intervención.

### Objetivos específicos

1. Analizar los tiempos de espera para la instalación de nuevas conexiones a internet.
2. Comparar los costes de instalación entre España e Italia.
3. Identificar qué porcentaje de empresas ha experimentado cortes o lentitud en internet.
4. Determinar qué tamaños y sectores empresariales presentan mayores problemas de conectividad.
5. Explorar la posible relación entre la estabilidad de internet y la productividad empresarial.
6. Detectar valores atípicos, datos faltantes y posibles sesgos en la información.
7. Formular recomendaciones basadas en los resultados obtenidos.

## 📂 4. Fuente de datos

Los datos utilizados proceden de una fuente oficial del Banco Mundial:

**World Bank Enterprise Surveys (WBES)**

🌐 https://www.enterprisesurveys.org/

Se utilizaron los archivos de encuestas empresariales correspondientes a España e Italia, junto con el cuestionario oficial **ES_B-READY 2024 Questionnaire**, necesario para interpretar correctamente los códigos de las variables.

### Características del dataset

| Característica | Descripción |
|---|---|
| Fuente | World Bank Enterprise Surveys |
| Periodo | 2024 |
| Países | España e Italia |
| Empresas de España | 1.431 |
| Empresas de Italia | 1.216 |
| Total de empresas | 2.647 |
| Archivo original | Formato `.dta` |
| Formato de análisis | DataFrame de Pandas |
| Unidad de análisis | Una empresa por registro |

La población objetivo corresponde al sector privado formal no agrícola, incluyendo actividades manufactureras y de servicios.

**Nota:** Los resultados presentados son no ponderados y corresponden a las empresas de la muestra analizada. No representan automáticamente estimaciones del conjunto del tejido empresarial de cada país.

## 🔎 5. Variables analizadas

Se seleccionaron ocho columnas originales del dataset, combinando variables de contexto empresarial y preguntas del cuestionario relacionadas con internet.

| Variable original | Variable analítica | Descripción |
|---|---|---|
| `idstd` | `id_empresa` | Identificador de empresa |
| `a4a` | `sector` | Sector de actividad |
| `d2` | `ventas` | Ventas empresariales |
| `l1` | `empleados` | Número de empleados |
| `c36` | `solicito_internet` | Solicitud de nueva conexión en los últimos dos años |
| `c37` | `dias_espera_internet` | Días de espera para obtener conexión |
| `c38` | `coste_internet_eur` | Coste de instalación en euros |
| `c39` | `cortes_internet` | Indicador de cortes o lentitud de internet |

### Indicadores derivados

Durante la transformación se crearon variables adicionales:

- `ventas_por_empleado`: indicador de productividad calculado dividiendo las ventas entre el número de empleados.
- `tamano`: clasificación empresarial según número de empleados:
  - Pequeña: entre 1 y 19 empleados.
  - Mediana: entre 20 y 99 empleados.
  - Grande: 100 o más empleados.
- `outlier_dias_iqr`: identifica valores extremos en los días de espera mediante IQR.
- `outlier_coste_iqr`: identifica valores extremos en los costes mediante IQR.
- `outlier_dias_z`: identifica valores extremos en los días de espera mediante Z-score.

## ⚙️ 6. Metodología: ETL + SQL + EDA

El proyecto se desarrolló siguiendo un flujo de trabajo de análisis de datos dividido en cinco fases.

### Fase 1. Extracción y exploración inicial

Se importaron los archivos `.dta` de España e Italia mediante Pandas.

Antes de realizar cualquier transformación se inspeccionó la estructura de los datos para comprender su calidad y características.

Principales técnicas utilizadas:

- `pd.read_stata()`: lectura de archivos Stata.
- `.shape`: dimensiones del dataset.
- `.dtypes`: identificación de tipos de datos.
- `.info()`: información general de las columnas.
- `.describe()`: estadísticas descriptivas.
- `.isnull().sum()`: identificación de valores faltantes.

También se identificaron códigos negativos especiales del cuestionario, que necesitaban ser interpretados antes del análisis.

### Fase 2. Transformación y limpieza de datos

Se desarrolló una función reutilizable llamada `limpiar_pais()` para aplicar el mismo proceso de limpieza a los dos países.

Principales transformaciones:

1. Selección de las ocho columnas relevantes.
2. Renombrado de variables para facilitar su interpretación.
3. Normalización de los nombres de los sectores.
4. Decodificación de las respuestas del cuestionario.
5. Conversión de códigos especiales a valores nulos cuando correspondía.
6. Tratamiento de valores negativos o no válidos en ventas y empleados.
7. Eliminación de posibles registros duplicados por identificador.
8. Creación de variables derivadas de productividad y tamaño empresarial.
9. Detección de valores atípicos mediante IQR y Z-score.
10. Unión de los datasets de España e Italia en un único DataFrame (`df_total`).

**Decisiones importantes de limpieza:**

- Se conservaron los costes de instalación iguales a 0 €, porque representan instalaciones gratuitas.
- Los códigos `-9` correspondientes a «No sabe» se trataron como valores nulos.
- El código `-6` de C.37 se identificó como una solicitud todavía en proceso.
- El código `-7` de C.39 se interpretó como empresa sin conexión a internet.
- Los valores atípicos se identificaron mediante columnas booleanas, sin eliminar automáticamente las empresas del dataset.

### Fase 3. Almacenamiento y consultas SQL

Se creó una base de datos relacional utilizando **SQLite**, almacenando la información limpia en dos tablas:

- `empresas`: contiene los registros empresariales transformados.
- `paises`: contiene el catálogo de países.

Se desarrollaron cuatro consultas SQL para responder preguntas de negocio.

| Consulta | Objetivo | Técnicas SQL |
|---|---|---|
| 1 | Comparar indicadores generales por país | INNER JOIN, WHERE, GROUP BY |
| 2 | Analizar cortes de internet según tamaño empresarial | WHERE, GROUP BY, HAVING, ORDER BY |
| 3 | Identificar los ocho sectores con mayor porcentaje de cortes | GROUP BY, HAVING, ORDER BY, LIMIT |
| 4 | Comparar tiempos y costes medios excluyendo valores extremos | WHERE, GROUP BY |

Estas consultas permitieron validar los resultados obtenidos mediante Python y profundizar en las diferencias entre países, sectores y tamaños empresariales.

### Fase 4. Análisis exploratorio de datos (EDA)

Se realizó un análisis estadístico para comprender el comportamiento de las principales variables.

**Estadística descriptiva:**

- Media.
- Mediana.
- Desviación estándar.
- Número de observaciones válidas.

**Análisis complementarios:**

- Tabla cruzada (`pivot_table`) de cortes de internet por país y tamaño empresarial.
- Comparación de productividad mediana según la presencia de cortes.
- Análisis
