# Proyecto Zuber: Análisis de Datos de Viajes Compartidos en Chicago

## Contexto:
Estoy trabajando como analista de datos para Zuber, una nueva empresa de viajes compartidos que busca lanzarse en Chicago. Mi objetivo es identificar patrones en la información disponible para comprender las preferencias de los pasajeros y el impacto de factores externos, como el clima, en la frecuencia y duración de los viajes.
Este proyecto combina SQL y Python para realizar un análisis exploratorio de datos, probar hipótesis y generar conclusiones útiles para la estrategia de negocio.

## Herramientas utilizadas
- SQL
Utilicé consultas para recuperar y transformar datos desde la base de datos, aplicando GROUP BY, CASE y uniones de tablas. Esto me permitió validar hipótesis y obtener métricas clave.
- Python (pandas, matplotlib, seaborn, scipy)
Con estas librerías limpié y exploré datasets en formato CSV, generé visualizaciones y realicé pruebas estadísticas para confirmar hipótesis

## Descripción de los datos
Trabajé con una base de datos que contiene información sobre viajes en taxi en Chicago, organizada en las siguientes tablas:
- neighborhoods: barrios de la ciudad
- cabs: información de taxis
- trips: viajes realizados
- weather_records: registros meteorológicos
Además, utilicé archivos CSV derivados de consultas SQL:
- project_sql_result_01.csv: número de viajes por empresa (15–16 noviembre 2017).
- project_sql_result_04.csv: promedio de viajes finalizados por barrio en noviembre 2017.
- project_sql_result_07.csv: viajes desde el Loop hasta O’Hare con condiciones climáticas y duración.

## Análisis de resultados
SQL
- Identifiqué las empresas con mayor número de viajes en periodos específicos.
- Agrupé compañías con nombres que contienen “Yellow” o “Blue”.
- Comparé la popularidad de Flash Cab y Taxi Affiliation Services frente al resto de empresas.
- Clasifiqué condiciones climáticas en dos grupos: Good (sin lluvia/tormenta) y Bad (con lluvia/tormenta).

Python
- Importé y validé los datasets.
- Identifiqué los 10 barrios principales en términos de finalización de viajes.
- Generé gráficos para visualizar:
- Empresas de taxis vs. número de viajes.
- Barrios principales por número de finalizaciones.
- Apliqué una prueba de hipótesis para evaluar si la duración promedio de los viajes del Loop a O’Hare cambia los sábados lluviosos.

## Conclusiones
- Empresas líderes: Flash Cab y Taxi Affiliation Services dominaron el mercado en noviembre de 2017.
- Distribución geográfica: ciertos barrios concentran la mayoría de finalizaciones, lo que puede guiar estrategias de cobertura.
- Impacto del clima en la demanda:
El número de solicitudes de taxi los sábados varía según las condiciones climáticas. En días de lluvia, observé un incremento en la demanda en comparación con los sábados sin precipitaciones. Esto sugiere que la lluvia influye directamente en el número de viajes en taxi, posiblemente porque las personas prefieren este medio de transporte para evitar mojarse y desplazarse con mayor comodidad.
- Impacto del clima en la duración de viajes: la prueba de hipótesis me permitió evaluar si las condiciones meteorológicas afectan significativamente la duración de los viajes entre el Loop y el Aeropuerto O’Hare.
- Valor para el negocio: este análisis ofrece a Zuber información clave para competir en el mercado de Chicago, optimizando rutas, tiempos y estrategias de operación.
