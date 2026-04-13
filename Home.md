# Sistema IoT de Monitoreo Ambiental con Arquitectura Multithread sobre ESP32
## 1. Resumen

La contaminación del aire representa uno de los principales problemas ambientales y de salud pública a nivel mundial. La exposición prolongada a material particulado y gases contaminantes está asociada con enfermedades respiratorias, cardiovasculares y mortalidad prematura. Según la Organización Mundial de la Salud, millones de muertes anuales están relacionadas con la mala calidad del aire en entornos urbanos [1].

En este contexto, los sistemas basados en Internet de las Cosas (IoT) permiten desarrollar soluciones de monitoreo ambiental distribuidas, de bajo costo y capaces de proporcionar mediciones en tiempo real. Estos sistemas combinan sensores ambientales, microcontroladores, conectividad de red y plataformas de visualización de datos para mejorar la vigilancia ambiental y facilitar la toma de decisiones.

Este proyecto presenta el diseño e implementación de un sistema IoT para el monitoreo de calidad del aire utilizando un microcontrolador ESP32 con sistema operativo FreeRTOS. El sistema integra múltiples sensores ambientales capaces de medir concentraciones de material particulado, gases contaminantes y variables meteorológicas. La información recolectada es procesada mediante un algoritmo de fusión sensorial que permite detectar estados de riesgo ambiental.

Adicionalmente, el sistema incluye un servidor web embebido que permite visualizar los datos en tiempo real mediante un tablero de control accesible desde dispositivos conectados a la red local. El diseño utiliza una arquitectura concurrente basada en múltiples hilos de ejecución, lo que permite separar las tareas de adquisición de sensores y comunicación de red, garantizando estabilidad y eficiencia en el funcionamiento del sistema.

## 2. Introducción

La calidad del aire es un factor determinante en la salud pública y el bienestar de las poblaciones urbanas. Diversos estudios han demostrado que la exposición continua a contaminantes atmosféricos como el material particulado fino (PM2.5 y PM10) y gases tóxicos contribuye significativamente al desarrollo de enfermedades respiratorias y cardiovasculares [1].

En Colombia, la contaminación del aire ha sido identificada como una de las principales amenazas ambientales. Se estima que entre 15 000 y 20 000 muertes anuales pueden estar asociadas a la exposición prolongada a contaminantes atmosféricos [2]. Esta situación evidencia la necesidad de desarrollar tecnologías que permitan monitorear las condiciones ambientales de forma continua y accesible.

Los sistemas basados en Internet de las Cosas (IoT) han surgido como una solución prometedora para abordar este problema. El paradigma IoT permite conectar sensores, dispositivos embebidos y sistemas de análisis de datos a través de redes de comunicación, generando plataformas de monitoreo en tiempo real capaces de proporcionar información ambiental detallada [3].

En este proyecto se propone el desarrollo de un sistema IoT de monitoreo ambiental basado en un microcontrolador ESP32. El sistema integra sensores de material particulado, gases contaminantes y variables meteorológicas, junto con un servidor web embebido que permite visualizar los datos mediante un tablero de control accesible desde dispositivos conectados a la red local.

El diseño incorpora además un mecanismo de análisis basado en fusión sensorial que combina múltiples variables ambientales para generar alertas tempranas en situaciones de riesgo.

## 3. Motivación

La creciente preocupación por la calidad del aire y sus efectos en la salud humana ha impulsado el desarrollo de tecnologías de monitoreo ambiental más accesibles y distribuidas.

Las estaciones tradicionales de monitoreo ambiental suelen ser costosas y se encuentran limitadas a ubicaciones específicas, lo que dificulta obtener mediciones detalladas en diferentes zonas urbanas. En contraste, los sistemas IoT permiten desplegar múltiples dispositivos de monitoreo de bajo costo que pueden proporcionar información ambiental en tiempo real.

La motivación principal de este proyecto es desarrollar un prototipo funcional que permita demostrar cómo las tecnologías IoT pueden contribuir a mejorar el monitoreo ambiental local, proporcionando datos accesibles y herramientas de alerta temprana para la comunidad y las autoridades locales.

## 4. Justificación

El desarrollo de sistemas de monitoreo ambiental basados en IoT permite mejorar significativamente la capacidad de vigilancia ambiental en entornos urbanos.

Estos sistemas ofrecen diversas ventajas:

• bajo costo de implementación
• escalabilidad
• acceso remoto a datos en tiempo real
• integración con sistemas de alerta

Además, la utilización de microcontroladores con conectividad Wi-Fi integrada, como el ESP32, permite implementar servidores web embebidos que facilitan la visualización de datos sin necesidad de infraestructura adicional.

Por lo tanto, el desarrollo de este sistema contribuye a explorar soluciones tecnológicas innovadoras orientadas a mejorar la gestión ambiental y la protección de la salud pública.

## 5. Estructura del documento

Este documento se encuentra organizado de la siguiente manera:

Introducción al problema de monitoreo ambiental
Descripción de la solución propuesta
Arquitectura del sistema
Diseño del hardware y software
Configuración experimental
Resultados y análisis
Conclusiones y trabajo futuro

## 6. Solución Propuesta

El sistema propuesto consiste en una estación IoT de monitoreo ambiental diseñada para medir variables relacionadas con la calidad del aire y condiciones meteorológicas.

El sistema utiliza un microcontrolador ESP32 como plataforma principal de procesamiento. Este dispositivo se encarga de adquirir los datos de los sensores, procesarlos mediante algoritmos de análisis ambiental y transmitir la información a un tablero de control accesible mediante un navegador web.

Los sensores utilizados en el sistema incluyen:

Sensor SEN0177
sensor óptico capaz de medir concentraciones de material particulado PM1, PM2.5 y PM10.

Sensor MQ135
sensor de gases utilizado para estimar la presencia de compuestos contaminantes como amoníaco y otros gases tóxicos.

Sensor BME280
sensor ambiental que mide temperatura, humedad relativa y presión atmosférica.

La información recolectada por estos sensores es procesada por el sistema embebido utilizando un algoritmo de fusión sensorial que combina múltiples variables ambientales para determinar el estado de la calidad del aire.

El sistema genera tres posibles estados:

NORMAL
PRECAUCIÓN
PELIGRO

Estos estados permiten activar alarmas físicas y notificaciones visuales en el tablero de control.

## 7. Restricciones de diseño

Durante el desarrollo del sistema se identificaron diversas restricciones de diseño.

Restricciones técnicas
El sistema debe ejecutarse en un microcontrolador de recursos limitados, por lo que es necesario optimizar el uso de memoria y procesamiento.

Restricciones económicas
El sistema debe utilizar sensores y componentes de bajo costo para facilitar su implementación en múltiples ubicaciones.

Restricciones regulatorias
Las mediciones deben cumplir criterios básicos de monitoreo ambiental establecidos en estudios científicos y organismos ambientales.

Restricciones espaciales
El sistema debe integrarse en un dispositivo compacto que permita su instalación en entornos urbanos.

Restricciones temporales
El desarrollo del prototipo debe realizarse dentro del tiempo establecido para el proyecto académico.

Escalabilidad
El sistema debe diseñarse de forma que pueda ampliarse para incluir más sensores o estaciones de monitoreo en el futuro.

## 8. Arquitectura del sistema

El sistema utiliza una arquitectura embebida basada en el microcontrolador ESP32.

Este dispositivo cuenta con un procesador de doble núcleo que permite ejecutar múltiples tareas concurrentes utilizando el sistema operativo FreeRTOS. Esta arquitectura permite separar las tareas de adquisición de sensores y procesamiento de datos de las tareas relacionadas con la comunicación de red y el servidor web.

La arquitectura del sistema se divide en dos componentes principales:

Módulo de adquisición de datos
Encargado de leer las señales de los sensores ambientales y procesarlas.

Módulo de comunicación y visualización
Encargado de proporcionar acceso a los datos mediante un servidor web embebido.

## 9. Diseño del hardware

El sistema utiliza tres sensores principales conectados al microcontrolador ESP32.

El sensor BME280 utiliza comunicación I2C para transmitir datos de temperatura, humedad y presión atmosférica. Este sensor es ampliamente utilizado en aplicaciones de monitoreo ambiental debido a su alta precisión y bajo consumo energético [4].

El sensor MQ135 se conecta mediante una entrada analógica del microcontrolador, permitiendo estimar la concentración de gases contaminantes.

El sensor SEN0177 utiliza comunicación serial para transmitir mediciones de material particulado.

Además de los sensores, el sistema incluye actuadores como:

buzzer para alarmas sonoras
LED RGB para indicar estados de alerta

## 10. Diseño del software

El firmware del sistema está desarrollado utilizando el sistema operativo FreeRTOS, el cual permite implementar múltiples tareas concurrentes dentro del microcontrolador ESP32.

Las principales tareas del sistema incluyen:

Tarea de adquisición de sensores
Tarea de procesamiento de datos
Tarea del servidor web
Tarea de actualización del dashboard

Para evitar problemas de acceso simultáneo a variables compartidas entre tareas, se utiliza un mecanismo de sincronización basado en semáforos Mutex. Este mecanismo garantiza la integridad de los datos cuando múltiples núcleos del procesador intentan acceder a la misma información simultáneamente.

## 11. Modelos de análisis de calidad del aire

El sistema implementa un mecanismo de análisis basado en fusión sensorial que combina múltiples variables ambientales para determinar el estado de la calidad del aire.

El algoritmo utiliza tres módulos de análisis independientes:

Análisis basado en distancia a centroides
Este módulo utiliza un enfoque similar al algoritmo K-Means para clasificar el estado ambiental según la proximidad a valores de referencia.

Análisis de tendencia temporal
Este módulo analiza la evolución temporal de los contaminantes para detectar incrementos rápidos en las concentraciones.

Fusión ambiental
Este módulo combina información de contaminantes con variables meteorológicas para identificar condiciones que puedan intensificar el riesgo ambiental.

El resultado final se determina mediante un sistema de votación por mayoría entre los tres módulos de análisis.

## 12. Configuración experimental

El sistema fue evaluado mediante pruebas experimentales en un entorno controlado.

Durante estas pruebas se registraron mediciones continuas de los sensores ambientales y se evaluó el comportamiento del sistema ante diferentes condiciones simuladas de contaminación.

Las pruebas incluyeron:

verificación de conectividad Wi-Fi
evaluación del servidor web embebido
validación del algoritmo de análisis ambiental
pruebas de estabilidad del sistema

## 13. Resultados

Los resultados experimentales muestran que el sistema es capaz de medir y visualizar variables ambientales en tiempo real mediante el tablero de control web.

El sistema demostró estabilidad en la ejecución concurrente de tareas gracias al uso de FreeRTOS y mecanismos de sincronización.

Además, el algoritmo de fusión sensorial permitió detectar condiciones de riesgo ambiental de forma más robusta que el uso de un único sensor.

## 14. Análisis de resultados

El análisis de los resultados indica que el sistema propuesto constituye una solución viable para el monitoreo ambiental local.

La arquitectura multicore del ESP32 permitió separar las tareas de adquisición de sensores y comunicación de red, evitando bloqueos en el sistema.

Asimismo, la integración de múltiples sensores y variables meteorológicas permitió mejorar la precisión en la detección de condiciones ambientales peligrosas.

## 15. Retos encontrados

Durante el desarrollo del proyecto se identificaron diversos desafíos técnicos.

Uno de los principales retos fue la gestión de concurrencia entre tareas que acceden a variables compartidas.

Otro desafío importante fue la calibración de los sensores de gases, debido a la variabilidad en las mediciones dependiendo de las condiciones ambientales.

## 16. Trabajo futuro

En futuras versiones del sistema se podrían incorporar mejoras como:

integración con plataformas de análisis en la nube
implementación de algoritmos de aprendizaje automático
despliegue de múltiples estaciones de monitoreo interconectadas

Estas mejoras permitirían ampliar las capacidades del sistema y facilitar su implementación en entornos urbanos a mayor escala.

## 17. Conclusiones

El desarrollo de este sistema IoT de monitoreo ambiental demuestra el potencial de las tecnologías embebidas para mejorar la vigilancia ambiental y la gestión de riesgos relacionados con la calidad del aire.

El uso de una arquitectura concurrente basada en FreeRTOS permitió optimizar el desempeño del sistema y garantizar estabilidad en la adquisición de datos y comunicación de red.

La integración de múltiples sensores y algoritmos de fusión sensorial permitió generar alertas más confiables sobre condiciones ambientales peligrosas.

En general, el sistema desarrollado constituye una solución tecnológica viable para aplicaciones de monitoreo ambiental de bajo costo.

## 18. Uso de Inteligencia Artificial

Durante el desarrollo del proyecto se utilizó inteligencia artificial como herramienta de apoyo para la consulta de conceptos teóricos y asistencia en la redacción de la documentación técnica.

Las respuestas generadas por el asistente fueron verificadas mediante la consulta de artículos científicos, documentación técnica oficial de los sensores y fuentes académicas confiables.

La información validada fue posteriormente adaptada e integrada en el diseño final del sistema.

## 19. Referencias (Formato IEEE)

[1] World Health Organization, "Ambient air pollution and health," WHO, 2024.

[2] Infobae Colombia, "Crisis ambiental con consecuencias mortales: la contaminación del aire ya cobra miles de vidas en Colombia," 2025.

[3] L. Da Xu, W. He, and S. Li, "Internet of Things in industries: A survey," IEEE Transactions on Industrial Informatics.

[4] Bosch Sensortec, "BME280 Combined humidity and pressure sensor," Datasheet, 2023.

[5] Espressif Systems, "ESP32 Technical Reference Manual," Espressif, 2024.

[6] FreeRTOS, "Real-Time Operating System Documentation," FreeRTOS.org.