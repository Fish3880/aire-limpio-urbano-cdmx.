# aire-limpio-urbano-cdmx.
# AireLimpio Urbano: Predicción de Contaminantes y Segmentación de Zonas Verdes

Proyecto de recuperación — CDI-2413 Introducción a la Ingeniería en Ciencia de Datos
(TecNM Acapulco). Analiza la concentración de PM2.5 en la Ciudad de México (2022) y su
relación con la cobertura de áreas verdes por colonia, mediante regresión lineal y
clustering K-Means.

## Resultados principales

- La estacionalidad (mes del año) predice PM2.5 mucho mejor que el área verde por sí sola:
  R² = 0.27 (modelo con mes) vs. R² = 0.003 (modelo solo con área verde).
- Clustering K-Means (k=3) sobre un índice compuesto de vulnerabilidad
  (PM2.5 estandarizado − área verde log-estandarizada): inercia = 5.497,
  coeficiente de silueta = 0.473.

## Estructura del repositorio

| Archivo | Descripción |
| --- | --- |
| `notebook_colab_oficial.ipynb` | Notebook **oficial y reproducible** (Google Colab). Entorno de referencia del proyecto. |
| `notebook_vscode_offline_respaldo.ipynb` | Copia de respaldo para ejecución **sin internet** (demo en el stand). |
| `data/` | Datos abiertos originales: RAMA 2022 (PM2.5), catálogo de estaciones, shapefile de áreas verdes. |
| `dashboard_airelimpio.html` | Dashboard interactivo (Plotly), funciona sin conexión a internet. |
| `README.md` | Este archivo. |

## Fuentes de datos

- Red Automática de Monitoreo Atmosférico (RAMA), Ciudad de México — [datos.gob.mx](https://www.datos.gob.mx/dataset/concentraciones_validadas_calidad_aire_entidad_federativa)
- Sistema de Información de Áreas Verdes, Ciudad de México

## Cómo correrlo

1. Abre `notebook_colab_oficial.ipynb` en Google Colab.
2. Ejecuta **Entorno de ejecución → Ejecutar todas**.
3. Cuando se solicite, sube los archivos de `data/` (RAMA, catálogo, áreas verdes).
4. El notebook genera las gráficas, el modelo de regresión, el clustering y el dashboard.

## Enlaces

- Documento técnico: https://github.com/Fish3880/aire-limpio-urbano-cdmx./blob/main/AireLimpio%20Urbano.docx
- Dashboard interactivo: file:///C:/Users/ssjon/Downloads/dashboard_airelimpio.html 
- Video de presentación: _[agregar enlace cuando esté listo]_

## Integridad de datos

El archivo original de mediciones (`22RAMA.zip`) fue verificado mediante hash SHA-256
antes de su procesamiento (ver celda de verificación en el notebook oficial).

## Ética y privacidad

Este proyecto no utiliza datos personales, de salud ni de ubicación de individuos
identificables — toda la información proviene de estaciones de monitoreo fijas y
polígonos geográficos públicos. Ver la sección de ética y auditoría de sesgos en el
documento técnico para más detalle.
