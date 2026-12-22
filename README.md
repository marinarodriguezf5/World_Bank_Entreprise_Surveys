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
- Análisis de correlaciones entre las variables principales.
- Identificación de posibles sesgos en los datos faltantes.
- Comparación de resultados con y sin valores atípicos.

### Fase 5. Visualización de datos

Se desarrollaron seis visualizaciones utilizando Matplotlib y Seaborn para facilitar la interpretación de los resultados.

| Nº | Visualización | Objetivo |
|---|---|---|
| 1 | Histograma + KDE | Analizar la distribución de los días de espera |
| 2 | Boxplot | Comparar los costes de instalación por país |
| 3 | Barras agrupadas | Comparar cortes de internet por tamaño empresarial |
| 4 | Barras horizontales | Identificar los sectores con mayor porcentaje de cortes |
| 5 | Diagrama de dispersión | Explorar la relación entre coste y tiempo de instalación |
| 6 | Heatmap | Visualizar las correlaciones entre variables |

Los gráficos se guardan automáticamente en la carpeta `images/` en formato PNG.

## 📊 7. Principales resultados y hallazgos

Los resultados obtenidos muestran diferencias relevantes entre España e Italia.

### 7.1. Tiempo de instalación de internet

| Indicador | España | Italia |
|---|---:|---:|
| Mediana | 7 días | 7 días |
| Media | 17,9 días | 14,4 días |
| Media sin outliers IQR | 10,3 días | 9,3 días |

**Hallazgo:**

Ambos países presentan una mediana de instalación de siete días. Sin embargo, existen casos extremos que incrementan los tiempos medios, llegando hasta 365 días en España y 120 días en Italia.

### 7.2. Coste de instalación

| Indicador | España | Italia |
|---|---:|---:|
| Instalaciones gratuitas | 55,9 % | 20,0 % |
| Coste mediano | 0 € | 80 € |
| Coste medio | 304 € | 811 € |

**Hallazgo:**

España presenta una mayor proporción de instalaciones gratuitas, mientras que en Italia aproximadamente el 80 % de las empresas que informaron del coste tuvo que pagar por la instalación.

### 7.3. Estabilidad de la conexión a internet

| Indicador | España | Italia |
|---|---:|---:|
| Empresas con cortes o lentitud | 31,1 % | 23,5 % |

**Hallazgo:**

España presenta una mayor proporción de empresas afectadas por cortes o lentitud de internet, con una diferencia de 7,6 puntos porcentuales respecto a Italia.

### 7.4. Cortes según tamaño empresarial

| Tamaño | España | Italia |
|---|---:|---:|
| Pequeñas | 28,8 % | 25,2 % |
| Medianas | 32,3 % | 24,8 % |
| Grandes | 31,7 % | 16,3 % |

**Hallazgo:**

En España los problemas de conectividad afectan de manera relativamente similar a todos los tamaños empresariales. En Italia, las grandes empresas presentan una menor proporción de cortes que las pequeñas y medianas.

### 7.5. Sectores más afectados

El sector hotelero presenta el mayor porcentaje de empresas con cortes de internet en ambos países.

| País | Sector | Empresas con cortes |
|---|---|---:|
| España | Hoteles | 41,2 % |
| Italia | Hoteles | 30,0 % |

**Hallazgo:**

La conectividad representa un aspecto especialmente importante para el sector hotelero, que depende de los servicios digitales para sus operaciones diarias.

### 7.6. Relación entre conectividad y productividad

El análisis de productividad mediana muestra que, en España, las empresas que experimentaron cortes de internet registraron menores ventas por empleado.

- Empresas con cortes: 126.180 € por empleado.
- Empresas sin cortes: 146.358 € por empleado.

Esto representa una diferencia del 13,8 % en la mediana de ventas por empleado.

También se identificó una correlación de aproximadamente 0,09 entre el coste de instalación y los días de espera, lo que indica que pagar más por la instalación no implica necesariamente obtener la conexión en menos tiempo.

**Importante:** Estos resultados muestran asociaciones observadas en la muestra, no relaciones causales demostradas.

## ⚠️ 8. Sesgos y limitaciones del análisis

Un análisis de datos riguroso debe reconocer las limitaciones de la información utilizada.

Se identificaron tres aspectos relevantes:

### 1. Muestra reducida para tiempos y costes de instalación

Solo el 10,6 % de las empresas españolas y el 13,2 % de las italianas solicitaron una nueva conexión durante los últimos dos años.

Por tanto, los resultados de C.37 y C.38 describen principalmente a las empresas que realizaron instalaciones recientes, no a todas las empresas encuestadas.

### 2. Datos faltantes y posible sesgo MNAR

Entre las empresas que solicitaron internet, una parte no pudo informar del coste de instalación:

- España: 26,5 %.
- Italia: 40,6 %.

Este desconocimiento es más frecuente en las grandes empresas, posiblemente porque la persona entrevistada no gestiona directamente las facturas de telecomunicaciones.

Esto puede introducir un sesgo en el análisis de los costes.

### 3. Resultados no ponderados y autodeclarados

Los resultados reflejan las respuestas de las empresas encuestadas en 2024.

No se aplicaron ponderaciones para proyectar los resultados al total de empresas de cada país.

Por tanto, las conclusiones deben interpretarse dentro del contexto de la muestra analizada.

## 💡 9. Recomendaciones estratégicas

A partir de los resultados obtenidos se plantean tres recomendaciones para el consorcio:

**1. España: impulsar programas de resiliencia digital**

Promover ayudas para instalar conexiones de respaldo, como doble fibra o sistemas de backup 5G, priorizando inicialmente los hoteles, el comercio y los servicios.

Esta medida responde al mayor porcentaje de empresas con problemas de conectividad observado en España (31,1 %).

**2. Italia: facilitar el coste de instalación para las pymes**

Diseñar programas de apoyo económico para pequeñas y medianas empresas que necesiten instalar nuevas conexiones de fibra empresarial.

La recomendación se fundamenta en la mayor proporción de instalaciones de pago y en la mayor incidencia de cortes entre las pymes respecto a las grandes empresas.

**3. Ambos países: reducir los tiempos de espera**

Establecer acuerdos con operadores de telecomunicaciones y administraciones locales para identificar y desbloquear instalaciones que superen los 15 días de espera.

El objetivo es reducir los retrasos prolongados y mejorar el acceso a la conectividad empresarial.

## 🛠️ 10. Tecnologías y herramientas utilizadas

| Herramienta | Aplicación en el proyecto |
|---|---|
| Python | Lenguaje principal para el análisis |
| Google Colab | Entorno de desarrollo y ejecución |
| Pandas | Extracción, transformación y análisis de datos |
| NumPy | Operaciones numéricas y detección de valores extremos |
| Matplotlib | Creación de visualizaciones |
| Seaborn | Visualización estadística |
| SQLite | Almacenamiento relacional |
| SQL | Consultas y análisis de información |
| Git | Control de versiones |
| GitHub | Gestión y publicación del proyecto |

## 📁 11. Estructura del repositorio

```text
diagnostico-infraestructura-digital/
│
├── README.md
│
├── data/
│   ├── raw/
│   │   ├── Spain.dta
│   │   └── Italy.dta
│   │
│   └── processed/
│       └── datos_limpios.csv
│
├── notebooks/
│   └── analisis_wbes_espana_italia.ipynb
│
├── database/
│   └── proyecto_internet.db
│
├── images/
│   ├── 01_c37_distribucion_dias.png
│   ├── 02_c38_boxplot_coste.png
│   ├── 03_c39_cortes_tamano.png
│   ├── 04_c39_top_sectores.png
│   ├── 05_c37_vs_c38_dispersion.png
│   └── 06_heatmap_correlaciones.png
│
└── .gitignore
```

*Nota: La estructura representa la organización propuesta para el repositorio. Los archivos procesados y la base de datos deben incluirse únicamente si se exportan desde el notebook.*

## 🚀 12. Cómo ejecutar el proyecto

Para reproducir el análisis se necesitan Python y las siguientes librerías:

```bash
pip install pandas numpy matplotlib seaborn
```

**Paso 1.** Clonar el repositorio:

```bash
git clone https://github.com/USUARIO/diagnostico-infraestructura-digital.git
```

**Paso 2.** Acceder al proyecto:

```bash
cd diagnostico-infraestructura-digital
```

**Paso 3.** Abrir el notebook en Google Colab o Jupyter Notebook.

**Paso 4.** Descargar los datasets oficiales de España e Italia desde World Bank Enterprise Surveys y cargar los archivos `.dta` en el entorno de ejecución.

**Paso 5.** Ejecutar las celdas del notebook en orden para realizar la exploración, limpieza, almacenamiento en SQLite, consultas SQL, análisis estadístico y generación de gráficos.

## 📌 13. Conclusiones

El análisis evidencia diferencias importantes en la infraestructura digital empresarial de España e Italia.

Aunque ambos países presentan una mediana de siete días para instalar una nueva conexión, España registra una mayor proporción de empresas que experimentan cortes o lentitud de internet.

Por otro lado, Italia presenta costes de instalación más elevados y una mayor vulnerabilidad de las pequeñas y medianas empresas frente a las grandes.

El sector hotelero destaca como uno de los principales puntos de atención en ambos países.

En conjunto, los resultados muestran que las políticas de mejora de infraestructura digital deberían adaptarse a las necesidades de cada país, considerando tanto los costes de acceso como la estabilidad de la conexión.

**Conclusión de negocio:** mejorar la infraestructura digital no consiste únicamente en facilitar el acceso a internet, sino también en garantizar conexiones estables y accesibles que permitan a las empresas desarrollar sus actividades sin interrupciones.

## 👩‍💻 14. Equipo del proyecto

**Proyecto Integrador – Bootcamp Data Analyst**

Equipo de trabajo:

- Paulina
- Daniela
- Marina

Proyecto desarrollado como parte del proceso de formación en análisis de datos, aplicando conocimientos de Python, ETL, SQL, estadística descriptiva y visualización de datos.

---

## 📚 15. Referencias y fuentes

- [World Bank Enterprise Surveys](https://www.enterprisesurveys.org/)
- ES_B-READY 2024 Questionnaire.
- World Bank Enterprise Surveys – datasets de España e Italia (2024).

**Tipo de proyecto:** Data Analytics | ETL | SQL | Exploratory Data Analysis | Business Insights

**Año de los datos analizados:** 2024
