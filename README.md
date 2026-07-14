# Análisis de ocupación hospitalaria por enfermedades respiratorias

Análisis exploratorio de datos hospitalarios (camas totales, camas ICU y pacientes hospitalizados por COVID-19, Influenza y RSV) para identificar patrones de ocupación por región y a lo largo del tiempo.

## Objetivo
Explorar cómo se distribuye la ocupación de camas hospitalarias, particularmente en Unidades de Cuidados Intensivos, asociada a enfermedades respiratorias, con el fin de identificar patrones útiles para la gestión de recursos de salud.

## Herramientas
- Python
- Pandas
- Matplotlib
- Google Colab

## Proceso
1. **Carga y limpieza de datos** — conversión de fechas, eliminación de registros fuera de alcance, manejo de valores faltantes en columnas de ICU.
2. **Exploración general** — periodo cubierto por el dataset, totales y promedios de pacientes por enfermedad.
3. **Análisis por región y por tiempo** — se identificó y excluyó el agregado nacional ("USA") del dataset antes de comparar entre regiones, para evitar distorsionar los totales.
4. **Columnas derivadas y filtrado avanzado** — porcentaje de ocupación de camas ICU (con limpieza de valores `inf` provocados por hospitales sin camas ICU registradas), uso de mediana en lugar de promedio por presencia de outliers, conteo de certificaciones, filtrado por capacidad disponible y por certificación.
5. **Visualizaciones** — comparativo de pacientes por enfermedad y región, tendencia de la mediana de ocupación de ICU en el tiempo, distribución de ocupación.
6. **Hallazgos principales** — interpretación de los resultados obtenidos.
7. **Exportación de resultados** — archivo Excel con los distintos subconjuntos de datos generados.

## Notas sobre calidad de datos
Durante el análisis se identificaron dos problemas de calidad de datos que se corrigieron explícitamente:
- **Valores infinitos:** hospitales con 0 camas ICU para adultos generaban divisiones entre cero al calcular el % de ocupación. Se limpiaron antes de graficar o promediar.
- **Total nacional mezclado con regiones:** el dataset incluye un valor agregado ("USA") junto a las regiones individuales, el cual se excluyó de las comparaciones por región para no distorsionar los resultados.
- **Sensibilidad a outliers:** por la presencia de hospitales con muy pocas camas ICU (que generan porcentajes desproporcionados), se usó la mediana en lugar del promedio como medida representativa de ocupación.

## Hallazgos principales
- Carga por enfermedad: la enfermedad respiratoria con mayor número de pacientes adultos hospitalizados fue COVID-19, concentrada principalmente en las regiones de Texas y California. 
- Ocupación de ICU: el porcentaje promedio de ocupación de camas ICU para adultos fue de 82%, con un pico observado en 2022, lo cual podría asociarse a temporada alta de enfermedades respiratorias. 
- Capacidad disponible: se identificaron 4997 hospitales con más de 300 camas ICU disponibles para adultos, concentrados principalmente en Nueva York, lo que sugiere posibles oportunidades de redistribución de pacientes en periodos de alta demanda. 
- Certificaciones:4540 hospitales cuentan con la certificación CRN, representando el 35.5% del total analizado.

## Cómo ejecutarlo
1. Abre el notebook `Analisis_Ocupacion_Hospitalaria_DiegoCortes.ipynb` en Google Colab.
2. Sube el archivo de datos `hospitalData.xlsx` a la sesión de Colab (o móntalo desde Google Drive).
3. Ejecuta las celdas en orden.

## Autor
Diego Enrique Cortés Durón — [LinkedIn]( www.linkedin.com/in/diego-enrique-cortés-durón-216605237)

