# sprint7-final-project
Análisis de datos de telecomunicaciones: exploración de patrones de uso  de llamadas y mensajes en clientes de México y Colombia. Incluye limpieza,  visualización, detección de outliers e insights comerciales.


Análisis ConnectaTel - Telecomunicaciones Latinoamérica
Es un análisis de datos de una empresa de telecomunicaciones (ConnectaTel) que opera en México y Colombia. El objetivo fue analizar cómo los clientes usan realmente los servicios (llamadas y mensajes) para identificar patrones y crear mejores planes.
OBJETIVO DEL PROYECTO
Entender el comportamiento de los clientes y encontrar oportunidades para mejorar la oferta comercial. Básicamente necesitaba responder: quiénes son nuestros clientes, cómo usan los servicios, hay usuarios con comportamientos raros, y qué planes deberíamos ofrecer.
DATOS UTILIZADOS
Trabajé con 3 archivos CSV. El primero es plans.csv que contiene información de los planes con precio, minutos incluidos, GB incluidos. El segundo es users_latam.csv con datos de clientes como edad, ciudad, plan contratado. El tercero es usage.csv con el detalle de uso real de llamadas y mensajes.
En total analicé 4,000 usuarios y 40,000 registros de uso durante 2024.
LIMPIEZA DE DATOS
Encontré algunos problemas en los datos. Había un valor raro de -999 en la columna de edad que reemplacé por la mediana. También encontré caracteres inválidos con "?" en la columna de ciudad que convertí a valores nulos. Hubo valores nulos en duración y longitud pero eso es normal porque solo las llamadas tienen duración y solo los mensajes tienen longitud.
Después de limpiar, los datos quedaron confiables para el análisis.
ANÁLISIS REALIZADO
Realicé cinco pasos principales. Primero hice una exploración inicial revisando la estructura de los datos, tipos de datos y valores nulos. Luego calculé estadísticas descriptivas como medias, medianas, mínimos y máximos para entender el rango de uso. Después hice visualización con histogramas y boxplots para ver cómo se distribuyen las edades, mensajes y llamadas.
En el paso siguiente identifiqué usuarios con comportamiento extremo usando el método IQR. Finalmente creé 2 tipos de segmentos. Por uso: Bajo Uso, Uso Medio, Alto Uso. Por edad: Jóvenes menores de 30, Adultos de 30 a 59, Adultos Mayores de 60 en adelante.
HALLAZGOS PRINCIPALES
La distribución de clientes mostró que 74 por ciento están en Uso Medio con comportamiento equilibrado, 19 por ciento en Bajo Uso con potencial de activación, y 7 por ciento en Alto Uso generando máximo ingreso.
Por edad encontré que 50 por ciento son Adultos entre 30 y 59 años que son más estables, 32 por ciento son Adultos Mayores de 60 años con patrones predecibles, y 19 por ciento son Jóvenes menores de 30 con mayor valor futuro.
En los outliers encontré que algunos usuarios hacen entre 100 y 155 minutos de llamadas, otros envían 12 a 17 mensajes. No son errores, son clientes valiosos como profesionales, emprendedores e influencers.
RECOMENDACIONES
Propuse 5 planes segmentados en lugar de los 2 planes actuales. El plan ENTRADA a 9.99 dólares para Bajo Uso. El plan CORE a 19.99 dólares para Uso Medio que es el plan actual. El plan ILIMITADO a 49.99 dólares para Alto Uso. El plan SOCIAL a 14.99 dólares para Jóvenes. El plan SENIOR a 24.99 dólares para Adultos Mayores.
El impacto esperado es de 76 mil dólares USD en ingresos adicionales en el primer año.
ARCHIVOS DEL PROYECTO
El proyecto incluye el notebook S7_Version-Estudiante-Project-ConnectaTel.ipynb con todo el análisis, este archivo README.md y los datos en los archivos plans.csv, users_latam.csv y usage.csv.
COMO EJECUTAR
Se puede abrir el notebook en Google Colab, subir los archivos CSV y ejecutar las celdas. O también se puede usar Jupyter local con el comando jupyter notebook S7_Version-Estudiante-Project-ConnectaTel.ipynb.
Los requisitos de librerías son pandas, matplotlib, seaborn y numpy.
RESULTADOS CLAVE
Se analizaron 4,000 usuarios con 40,000 registros de uso. El segmento principal fue Adultos con Uso Medio representando el 74 por ciento. Había 101 usuarios en Alto Uso que generan 50 por ciento más ARPU. El potencial de ingresos adicionales es de 76 mil dólares por año.
APRENDIZAJES
Aprendí sobre la importancia de la limpieza de datos ya que pequeños problemas pueden tener grandes impactos. La segmentación revela oportunidades ocultas que no se ven en el análisis global. Los outliers no siempre son errores, a veces son oportunidades de negocio. Y entendí que el ARPU es clave para medir la rentabilidad por cliente.
NOTAS
El análisis se hizo con datos de 2024. Se mantuvieron los outliers al no ser errores de captura sino comportamientos reales. Los valores nulos en duration y length son intencionales porque contienen información implícita.
