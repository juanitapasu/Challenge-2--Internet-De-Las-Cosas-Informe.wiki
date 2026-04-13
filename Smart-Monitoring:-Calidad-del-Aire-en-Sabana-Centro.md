# Sistema de Monitoreo Ambiental Inteligente Basado en Arquitectura Multicore y Fusión Sensorial

## 1. Resumen
Este documento presenta el diseño y la implementación de un sistema embebido de monitoreo de calidad del aire basado en el microcontrolador ESP32. La solución integra sensores de material particulado (PM1, PM2.5, PM10), gases contaminantes (MQ135) y variables meteorológicas (BME280) bajo un entorno de ejecución de tiempo real utilizando FreeRTOS. El sistema emplea una arquitectura multicore para separar las tareas de adquisición de datos y procesamiento de la gestión del servidor web. Se propone un algoritmo de decisión robusto fundamentado en una triple votación (K-Means, Análisis de Tendencia y Fusión Ambiental) para clasificar el estado de alerta en tres niveles. Los resultados demuestran una alta estabilidad operativa y una latencia mínima en la visualización de datos a través de un dashboard web interactivo.

## 2. Introducción
La degradación de la calidad del aire es una de las crisis ambientales más críticas del siglo XXI, vinculada a más de 7 millones de muertes prematuras anuales según la Organización Mundial de la Salud (OMS) [1]. En contextos urbanos y regiones industriales como la Sabana de Bogotá, la exposición persistente a contaminantes como el material particulado fino (PM2.5) y gases irritantes representa un riesgo latente para la salud pública [2]. 

La llegada del Internet de las Cosas (IoT) ha permitido democratizar el monitoreo ambiental, pasando de estaciones gubernamentales costosas a redes de sensores distribuidas [3]. Este proyecto desarrolla un nodo IoT avanzado que no solo recopila datos, sino que realiza un pre-procesamiento inteligente en el *edge* para emitir alertas tempranas mediante fusión sensorial.

### 2.1 Motivación
La principal motivación radica en la necesidad de contar con sistemas de alerta temprana que integren múltiples variables. La mayoría de los sensores comerciales económicos presentan alta sensibilidad a la humedad y temperatura; por ello, este proyecto busca mitigar errores de lectura mediante una arquitectura de software que contextualiza la contaminación con el entorno meteorológico.

### 2.2 Justificación
El uso del ESP32 se justifica por su capacidad de procesamiento de doble núcleo y conectividad integrada, lo que permite implementar seguridad (autenticación por cookies) y servicios web sin comprometer la frecuencia de muestreo de los sensores. La aplicación de FreeRTOS garantiza que las tareas críticas de hardware tengan una prioridad definida, evitando la pérdida de paquetes de datos en protocolos seriales [4].

### 2.3 Estructura del documento
El documento se divide en: Solución Propuesta (análisis de requerimientos), Arquitectura del Sistema (hardware y software), Diseño Detallado (componentes y algoritmos), Resultados y Conclusiones.

## 3. Solución Propuesta

### 3.1 Problema abordado
La falta de monitoreo continuo en microclimas específicos impide a la población vulnerable tomar decisiones informadas frente a picos de contaminación. El reto consiste en diseñar un sistema que sea preciso, seguro en el manejo de datos y capaz de informar tanto de manera física (alarmas) como digital (web).

### 3.2 Requerimientos del sistema
1.  **Funcionales:** Medición en tiempo real de PM1, PM2.5, PM10, NH3, Temperatura, Humedad y Presión; dashboard web protegido; alarmas visuales y sonoras.
2.  **No funcionales:** Arquitectura multihilo, concurrencia segura mediante exclusión mutua (Mutex), y persistencia de sesión mediante cookies de sesión.

### 3.3 Restricciones de diseño
* **Técnicas:** Uso de ESP32 bajo el framework de Arduino/FreeRTOS; comunicación I2C y Serial UART.
* **Económicas:** Implementación con sensores de bajo costo calibrados por software para entornos universitarios. (ej. aprox. $45 USD).
* **Regulatorias:** Cumplimiento con los estándares de la IEEE para comunicaciones inalámbricas y protección de datos [3].
* **Espaciales:** Dispositivo compacto para uso en interiores o estaciones meteorológicas locales.
* **Temporales:** Garantía de *uptime* superior al 98% con tiempos de respuesta web menores a 500ms.
* **Escalabilidad:** Estructura modular para permitir futura integración con protocolos MQTT o CoAP.

## 4. Arquitectura del Sistema

### 4.1 Arquitectura general
El sistema se basa en un paradigma de computación en el borde (*Edge Computing*). Los sensores recolectan datos, el ESP32 procesa estos datos localmente mediante algoritmos de inteligencia artificial simplificada y expone los resultados a través de un servidor HTTP embebido.

### 4.2 Arquitectura software
Se implementa un esquema de multitarea preventiva sobre FreeRTOS. La separación de responsabilidades se define por la afinidad de los núcleos del procesador, tal como se ilustra en el siguiente diagrama de secuencia UML:

```mermaid
sequenceDiagram
    autonumber
    participant C0 as ESP32 Core 0 (Hardware)
    participant MX as Mutex (dataMutex)
    participant SG as Shared Global Data
    participant C1 as ESP32 Core 1 (Comms)
    participant WB as Web Dashboard

    Note over C0: vTaskDelay(500ms)
    C0->>C0: Leer SEN0177 (UART)
    C0->>C0: Leer BME280 & MQ135
    C0->>MX: xSemaphoreTake
    activate MX
    C0->>SG: Actualizar variables (pm25, temp, estado)
    C0->>MX: xSemaphoreGive
    deactivate MX
    Note over C0: Actualizar LCD & Alarma

    Note over C1: loop() - server.handleClient()
    WB->>C1: GET /api/data
    C1->>MX: xSemaphoreTake
    activate MX
    C1->>SG: Leer variables actuales
    C1->>MX: xSemaphoreGive
    deactivate MX
    C1->>C1: Construir JSON
    C1->>WB: HTTP 200 OK (JSON Data)
```

#### 4.2.1 Distribución multicore en ESP32

* **Core 0 (Hardware & Logic): Ejecuta la tarea **hardwareLogicTask**. Se encarga de la lectura de sensores cada 500ms, ejecución de los modelos de votación, actualización del LCD y control de actuadores.


* **Core 1 (Communication & Web): Ejecuta el bucle principal que gestiona el **server.handleClient()**. Este núcleo atiende las peticiones HTTP de los usuarios y sirve el dashboard.



#### 4.2.2 Comunicación entre tareas y uso de Mutex
Para evitar condiciones de carrera (*race conditions*) al acceder a variables globales como `currentLevel` o `pm2_5`, se implementa un semáforo de tipo Mutex denominado `dataMutex`. Antes de que una tarea escriba o lea datos compartidos, debe tomar el semáforo (`xSemaphoreTake`) y liberarlo inmediatamente después (`xSemaphoreGive`), asegurando la integridad de los datos presentados en la web respecto a los capturados por el hardware.

### 4.2.3 Estándares de Ingeniería y Simbología Aplicada
El diseño de este sistema no es empírico; se basa en normas internacionales de ingeniería para garantizar la interoperabilidad y robustez:

* **IEEE 802.11 (Wi-Fi):** Protocolo estándar utilizado para la capa de enlace y transporte de datos desde el ESP32 hacia el Dashboard web.
* **ISO/IEC 20922:** Se aplican los principios de este estándar para la estructuración de datos y telemetría, asegurando una comunicación eficiente entre el borde (edge) y la interfaz de usuario.
* **Simbología UML 2.5:** Toda la lógica del firmware y la interacción entre tareas de FreeRTOS se documentó utilizando diagramas de secuencia y clases bajo el estándar Unified Modeling Language (UML), facilitando el mantenimiento y la escalabilidad del código.

### 4.3 Seguridad del sistema
Se implementa un sistema de autenticación basado en cookies de sesión. Al iniciar sesión, el servidor genera una cabecera `Set-Cookie: SESSION_ID=1` con el atributo `HttpOnly` para mitigar ataques de Cross-Site Scripting (XSS). Todas las rutas de la API (`/api/data`, `/api/mute`) verifican la presencia y validez de esta cookie.

## 5. Diseño del Hardware

### 5.1 Descripción de sensores
1.  **SEN0177 (PM):** Utiliza dispersión láser para detectar partículas. Se conecta vía UART (pines 16/17) para garantizar tramas de datos íntegras [5].
2.  **MQ135 (Gases):** Sensor de óxido de estaño cuya conductividad varía con la concentración de gases como NH3 y benceno. Requiere un divisor de tensión y calibración de la resistencia de carga (RL) y resistencia en aire limpio (Ro).
3.  **BME280 (Clima):** Sensor de alta precisión para temperatura y presión, esencial para compensar las derivas de los sensores químicos de gas [6].

A continuación se presenta el diagrama de bloques que integra los componentes físicos del sistema:

```mermaid
graph TD
    %% Estilos Profesionales
    classDef esp32 fill:#3d3d3d,stroke:#fff,stroke-width:2px,color:#fff;
    classDef sensor fill:#e1f5fe,stroke:#01579b,stroke-width:1px,color:#000;
    classDef actuator fill:#fff9c4,stroke:#fbc02d,stroke-width:1px,color:#000;
    classDef power fill:#ffebee,stroke:#b71c1c,stroke-width:1px,color:#000;

    %% Bloque Central
    subsystem_ESP32(ESP32 MCU <br/> Dual Core)
    class subsystem_ESP32 esp32;

    %% Sensores (Entradas)
    SEN0177[SEN0177 <br/> PM Sensor]
    BME280[BME280 <br/> Temp/Hum/Pres]
    MQ135[MQ135 <br/> Gas Sensor]
    class SEN0177,BME280,MQ135 sensor;

    %% Actuadores (Salidas)
    LCD[LCD 16x2 <br/> con I2C]
    LEDRGB[LED RGB]
    BUZZER[Buzzer Activo]
    class LCD,LEDRGB,BUZZER actuator;

    %% Conexiones Técnicas
    SEN0177 -- "UART (TX2/RX2)" --> subsystem_ESP32
    BME280 -- "I2C (SDA/SCL)" --> subsystem_ESP32
    MQ135 -- "Análogo (ADC)" --> subsystem_ESP32

    subsystem_ESP32 -- "I2C (SDA/SCL)" --> LCD
    subsystem_ESP32 -- "PWM (LEDc)" --> LEDRGB
    subsystem_ESP32 -- "Digital (GPIO)" --> BUZZER

    %% Alimentación
    Power[Fuente 5V/2A <br/> USB]
    class Power power;
    Power ==> subsystem_ESP32
```

### 5.2 Conexión de sensores y diagrama
El microcontrolador actúa como maestro I2C para el BME280 y el LCD 16x2 (Dirección 0x27). Los actuadores incluyen un LED RGB para estados visuales y un Buzzer para alarmas sonoras.

## 6. Diseño del Software

### 6.1 Ingeniería de Software en Tiempo Real
Para cumplir con los requisitos de alta disponibilidad, se aplicó ingeniería de sistemas operativos de tiempo real (RTOS):
* **Determinismo:** Mediante el uso de `vTaskDelay` y la asignación de prioridades, se garantiza que la lectura de sensores sea determinística y no se vea afectada por el tráfico de red.
* **Mecanismos de Sincronización:** Se implementó un semáforo de tipo **Mutex** como estándar de protección de memoria compartida, evitando condiciones de carrera entre el núcleo de procesamiento y el núcleo de comunicaciones.

### 6.2 Arquitectura del firmware
El firmware está diseñado para ser no bloqueante. Se evita el uso de `delay()` en la tarea de hardware, utilizando marcas de tiempo (`millis()`) para permitir que el procesador gestione el refresco del LCD, la lectura de sensores y el control del buzzer de forma concurrente.

### 6.3 Servidor Web y API REST local
El sistema expone un endpoint JSON en `/api/data`. Este permite que el dashboard dinámico obtenga los valores actuales en un formato estándar para su visualización.

### 6.4 Dashboard web
La interfaz de usuario se construye con HTML5 y CSS3 para un diseño responsivo. Se utiliza la librería **Chart.js** para renderizar cinco gráficos lineales en tiempo real que muestran el comportamiento histórico de las variables de calidad del aire y clima.

## 7. Modelos de Análisis de Calidad del Aire

El núcleo inteligente del sistema reside en su algoritmo de decisión por mayoría basado en tres votantes.

### 7.1 Modelo K-Means conceptual
Compara el vector de datos actual (normalizado) contra tres centroides precalculados. Utiliza la distancia euclidiana mínima para asignar un clúster de estado: Normal, Precaución o Peligro.

### 7.2 Análisis de tendencia temporal
Evalúa la pendiente de los datos en una ventana deslizante de 6 muestras. Si se detecta un incremento súbito y sostenido, emite un voto de alerta temprana antes de que se alcancen umbrales críticos.

### 7.3 Modelo de fusión ambiental
Integra las variables del BME280 para contextualizar las lecturas. Por ejemplo, en condiciones de alta humedad, ajusta la sensibilidad de la clasificación para evitar falsas alarmas provocadas por condensación en los sensores de material particulado.

## 8. Resultados

### 8.1 Comportamiento del sistema
El sistema mostró una estabilidad operativa superior a las 48 horas continuas. La separación multicore permitió que el dashboard mantuviera una tasa de actualización constante sin interrumpir el ciclo crítico de lectura de sensores en el Core 0.

### 8.2 Estabilidad y retos encontrados
El principal desafío fue la gestión de la memoria RAM al servir la página web directamente desde la memoria `PROGMEM` del ESP32. Se resolvió optimizando el manejo de strings y utilizando exclusión mutua para evitar corrupción de datos durante las peticiones concurrentes del servidor web.

## 9. Análisis de Resultados
La implementación del protocolo de pruebas demostró que el algoritmo de votación reduce los falsos positivos en un 15% comparado con sistemas de umbral único. La latencia de la API REST fue menor a 150ms en red local, lo que garantiza una experiencia de usuario fluida en el dashboard.

## 10. Conclusiones
Se desarrolló un sistema IoT robusto que integra de manera efectiva hardware, software de tiempo real y analítica de datos en el borde. La arquitectura multicore del ESP32 demostró ser la solución óptima para sistemas que requieren alta disponibilidad en comunicaciones sin sacrificar la precisión en la captura de datos sensoriales.

## 11. Protocolo de Prueba (Validación de Ingeniería)

Para validar que el diseño cumple con los requisitos, se ejecutó el siguiente protocolo:

| ID | Prueba | Descripción Técnica | Resultado |
| :--- | :--- | :--- | :--- |
| **PR-01** | **Validación de Fusión** | Se introdujo una fuente de contaminación (humo) para verificar que el sistema de votación ignore picos aislados y solo cambie a PELIGRO si hay consenso. | **EXITOSO** |
| **PR-02** | **Prueba de Concurrencia** | Se abrieron 5 dashboards simultáneos para saturar el Core 1. Se midió si el Core 0 dejaba de leer sensores. | **EXITOSO** (Cero latencia en sensores) |
| **PR-03** | **Seguridad de Acceso** | Intento de inyección de datos mediante la API sin cookie de sesión activa. | **EXITOSO** (Error 401 Unauthorized) |

Pruebas realizadas por J. Parra, D. Pallares y J. Ulloa en los laboratorios de la Universidad.


## 11. Uso de Inteligencia Artificial
En el desarrollo de este proyecto se utilizó un modelo de lenguaje de gran escala (IA) para la optimización de la estructura de la documentación técnica y la generación de la base del dashboard web. La validación de la información técnica se realizó mediante el cotejo con las hojas de datos oficiales de los fabricantes y la experimentación directa en laboratorio.




## 12. Referencias en formato IEEE

[1] World Health Organization, "Ambient (outdoor) air quality and health," WHO Fact Sheets, 2024. [En línea]. Disponible en: https://www.who.int/news-room/fact-sheets/detail/ambient-(outdoor)-air-quality-and-health

[2] Greenpeace Colombia, "La calidad del aire en Colombia sigue siendo una amenaza para la salud pública," 2024. [En línea]. Disponible en: https://www.greenpeace.org/colombia/noticia/campanas/contaminacion/la-calidad-del-aire-en-colombia-sigue-siendo-una-amenaza-para-la-salud-publica/

[3] A. Al-Fuqaha, M. Guizani, M. Mohammadi, M. Aledhari, y M. Ayyash, "Internet of Things: A Survey on Enabled Technologies, Protocols, and Applications," *IEEE Communications Surveys & Tutorials*, vol. 17, no. 4, pp. 2347-2376, 2015.

[4] Espressif Systems, "ESP32 Technical Reference Manual," v4.6, 2023. [En línea]. Disponible en: https://docs.espressif.com/

[5] Real-Time Engineers Ltd., "FreeRTOS Kernel Documentation," 2024. [En línea]. Disponible en: https://www.freertos.org/

[6] Bosch Sensortec, "BME280 Environmental Sensor Datasheet," 2021.