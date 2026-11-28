# Análisis de la recaudación tributaria en Guatemala

**Proyecto académico — Grupo 1 | Curso: Análisis de la Información**

## ¿De qué trata el proyecto?

Este proyecto estudia el comportamiento de la **recaudación tributaria en Guatemala** a partir de información pública de la **Superintendencia de Administración Tributaria (SAT)**. Su propósito es transformar los datos de recaudación en información clara y visual que permita comprender cuáles son los impuestos más relevantes, cómo se distribuyen los montos registrados entre los **22 departamentos** y de qué manera cambian a lo largo del tiempo.

El análisis considera el período histórico **2021–2026** y explora diferencias por departamento, mes, actividad económica y tipo de impuesto. Además, utiliza un modelo estadístico de series de tiempo para estimar el comportamiento de la recaudación en **2027**.

## Contenido del repositorio

| Archivo | Descripción |
| --- | --- |
| `README.md` | Presentación del tema, metodología y alcance del proyecto. |
| `TR2021_ant.xlsx` | Archivo Excel de datos tributarios utilizado como insumo del proyecto. |
| `Analisis de datos de Impuestos SAT-GT.ipynb` | Notebook de la Fase 2, asociado con la preparación y el análisis de datos. |
| `Analisis de datos Impuestos SAT-GT-modelo predictivo.ipynb` | Notebook destinado al desarrollo y visualización del modelo predictivo. |


## Objetivos

- Preparar y validar los datos tributarios publicados por la SAT.
- Comparar la recaudación registrada por departamento y por tipo de impuesto.
- Identificar tendencias, variaciones mensuales y patrones de estacionalidad.
- Presentar resultados mediante tablas y visualizaciones comprensibles.
- Elaborar proyecciones de recaudación y reconocer sus limitaciones.

## Fuente y datos utilizados

**Fuente principal:** [Estadísticas Tributarias de la SAT](https://portal.sat.gob.gt/portal/estadisticas-tributarias-sat/).

La información incluye datos de recaudación por **año, mes, departamento, actividad económica y rubro tributario**, entre ellos:

- Impuesto Sobre la Renta (**ISR**).
- Impuesto al Valor Agregado (**IVA Doméstico** e **IVA Importación**).
- Impuesto de Solidaridad (**ISO**).
- Derechos Arancelarios a la Importación (**DAI**).
- Impuesto sobre Circulación de Vehículos y otros tributos.

Como parte de la preparación documentada en el informe se trabajó con una muestra de **69,388 registros y 23 columnas** del archivo `TR2026.xlsx`, correspondiente a **enero–agosto de 2026** y los 22 departamentos. **Este archivo de 2026 no aparece en la lista de archivos mostrada del repositorio**; para reproducir esa parte del análisis es necesario disponer del conjunto de datos correspondiente.

***Nota sobre los metadatos:*** *Los archivos proporcionados por la Superintendencia de Administración Tributaria (SAT) utilizados en este análisis no incluyen metadatos adicionales ni un diccionario de datos que describa formalmente cada campo. Sin embargo, los nombres de las columnas son descriptivos, lo que facilita identificar las variables, comprender su contenido y preparar la información para su análisis.*

## Metodología

1. **Preparación de datos:** lectura de los archivos Excel con Python y Pandas, definición de encabezados y tipos de datos.
2. **Control de calidad:** revisión de valores nulos, duplicados, cobertura territorial y temporal, montos negativos y consistencia entre el total oficial y la suma de impuestos.
3. **Análisis exploratorio:** agrupación por departamento, cálculo de montos y participaciones porcentuales, elaboración de tablas y gráficas comparativas.
4. **Análisis temporal:** revisión de la evolución de los impuestos y de los patrones que se repiten en determinados meses.
5. **Predicción:** aplicación de un modelo de la familia **SARIMA/SARIMAX** a la serie mensual de recaudación nacional para elaborar pronósticos e intervalos de incertidumbre.

## Principales hallazgos del estudio

- La recaudación registrada presenta una **alta concentración en el departamento de Guatemala**.
- Al analizar los departamentos del interior por separado, **Escuintla y Quetzaltenango** destacan en los resultados presentados.
- Entre los impuestos de mayor peso se encuentran **ISR, IVA Importación e IVA Doméstico**.
- La recaudación muestra variaciones a lo largo del año, con incrementos destacados en **abril, julio y octubre** en el análisis del informe.
- El modelo predictivo ofrece una estimación de la evolución futura, pero **no garantiza** que los montos proyectados se cumplan.

## Herramientas

- **Python y Pandas:** preparación, validación y agrupación de datos.
- **Matplotlib:** elaboración de visualizaciones desde Python.
- **Jupyter Notebook:** ejecución y documentación del análisis y del modelo.
- **Statsmodels:** implementación del modelo de series de tiempo.
- **Tableau:** visualización e interpretación de resultados.

## Uso de los notebooks

1. Abrir el repositorio en **Jupyter Notebook** o **JupyterLab**.
2. Revisar las rutas de lectura de archivos Excel y colocar los datos requeridos donde indiquen los notebooks.
3. Ejecutar `Analisis de datos de Impuestos SAT-GT.ipynb` para explorar el proceso de preparación y análisis.
4. Ejecutar `Analisis de datos Impuestos SAT-GT-modelo predictivo.ipynb` para revisar el modelo de pronóstico y sus visualizaciones.

La ejecución depende de las bibliotecas y los archivos de datos utilizados por cada notebook. Si se incorporan otros Excel históricos o se cambian rutas, estas deberán actualizarse antes de ejecutar el código.

## Consideraciones y limitaciones

- La recaudación departamental se clasifica según el **domicilio fiscal del contribuyente**; no representa necesariamente toda la actividad económica generada en ese territorio.
- La muestra documentada de **2026 es parcial** (enero–agosto), por lo que debe evitarse compararla directamente con años completos.
- Las predicciones dependen de los datos históricos y están sujetas a incertidumbre y a posibles cambios económicos o tributarios.
- Aunque se utilizó la denominación **SARIMAX**, la implementación descrita no incorpora variables exógenas; por tanto, funciona como un modelo **SARIMA**.

## Propósito académico

Este repositorio documenta el trabajo realizado en el curso **Análisis de la Información**. Busca fomentar la interpretación de datos públicos, la transparencia y el uso de herramientas estadísticas para comprender el comportamiento de la recaudación tributaria en Guatemala.

> **Nota:** Este es un proyecto académico independiente y no constituye una publicación oficial ni un análisis institucional de la SAT.
