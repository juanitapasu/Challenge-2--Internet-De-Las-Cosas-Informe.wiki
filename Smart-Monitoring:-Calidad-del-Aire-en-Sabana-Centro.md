# Sistema de Monitoreo Ambiental Inteligente Basado en Arquitectura Multicore y Fusión Sensorial
## Universidad de La Sabana
Facultad de Ingeniería — Programa de Ingeniería Informática  
Curso: Internet de las Cosas (IoT) — Semestre 2026-1  
Docente: Juan Manuel Aranda López King  
Fecha: Abril 2026  

### Integrantes
- Juanita Parra Suárez — 0000325708  
- Daniel Felipe Pallares Klein — 0000322826  
- Juan Sebastián Ulloa Mejía — 0000271579  

**Integrantes:** Juanita Parra Suárez (0000325708), Daniel Felipe Pallares Klein (0000322826), Juan Sebastián Ulloa Mejía (0000271579)
## 1. Resumen
Este informe presenta la segunda entrega del proyecto de monitoreo ambiental para la región Sabana Centro, retomando el trabajo del Challenge 1 y extendiéndolo hacia una solución con conectividad local, tablero web embebido, procesamiento concurrente sobre FreeRTOS y fusión sensorial. En la primera fase se desarrolló un prototipo de bajo costo orientado a monitoreo in situ mediante ESP32, sensores ambientales, visualización local en LCD y alerta sonora. En esta segunda fase, el sistema evoluciona hacia un nodo IoT con arquitectura multicore que integra medición de PM1.0, PM2.5, PM10, NH3 estimado, temperatura, humedad y presión, y expone los resultados en un dashboard accesible desde una WLAN local. La lógica de decisión combina un esquema de K-means conceptual, análisis de tendencia temporal y fusión ambiental, mientras que el servidor web embebido permite autenticación por sesión, consulta histórica reciente y silenciamiento remoto del buzzer. Las pruebas funcionales realizadas demostraron conectividad estable en banda de 2.4 GHz, visualización correcta de variables, respuesta del sistema ante humo generado por soldadura y desactivación de la alarma desde el dashboard.
## 2. Continuidad del Challenge 1 y alcance de la segunda entrega
El Challenge 2 no corresponde a un proyecto independiente, sino a la evolución del prototipo construido en el Challenge 1. La primera entrega se concentró en el problema ambiental, la justificación de contaminantes, el diseño inicial del nodo embebido, la selección de componentes, la clasificación local del riesgo y la notificación in situ mediante LCD y buzzer. Sobre esa base se desarrolló la segunda fase, cuyo objetivo principal fue integrar conectividad local, dashboard web, concurrencia segura sobre ESP32 y un esquema de análisis más robusto.
### 2.1 Síntesis de lo alcanzado en el Challenge 1
- Definición del problema ambiental en la región Sabana Centro y su relación con salud pública.
- Selección del ESP32 como plataforma embebida principal.
- Integración base de los sensores SEN0177, MQ135 y BME280.
- Desarrollo de una lógica local de clasificación y alerta in situ.
- Visualización local de variables y estado ambiental en LCD I2C.
- Diseño conceptual de arquitectura, BOM, UML y consideraciones eléctricas.

### 2.2 Aportes nuevos del Challenge 2
- Migración a una arquitectura multicore basada en FreeRTOS.
- Separación entre tarea de hardware/lógica y tarea de comunicaciones/web.
- Servidor HTTP embebido con autenticación por contraseña y cookies de sesión.
- Dashboard responsive con histórico reciente de variables y control remoto del buzzer.
- Modelo de decisión por triple votación: K-means conceptual, tendencia y fusión ambiental.
- Validación funcional del sistema en una WLAN local usando hotspot de celular en 2.4 GHz.

| Aspecto | Challenge 1 | Challenge 2 |
|---|---|---|
| Objetivo principal | Monitoreo y alerta in situ | Monitoreo in situ + dashboard web local |
| Comunicación | Operación autónoma sin tablero web | WLAN local con servidor HTTP embebido |
| Arquitectura de ejecución | Ciclo principal síncrono | FreeRTOS multicore con tareas desacopladas |
| Visualización | LCD local | LCD local + dashboard responsive |
| Control de alarma | Buzzer local | Buzzer local + silenciamiento remoto desde dashboard |
| Análisis | Clasificación local inicial | Triple votación y fusión sensorial |

## 3. Introducción y contexto del problema
La contaminación del aire continúa siendo una amenaza significativa para la salud pública debido a la exposición persistente a material particulado fino y gases irritantes. En entornos como Sabana Centro, la combinación de actividad agropecuaria, movilidad, procesos industriales y combustión puede producir microambientes con niveles de contaminación que no siempre son reflejados por las estaciones oficiales. Esto crea la necesidad de sistemas de monitoreo distribuidos, de bajo costo y con capacidad de generar alertas tempranas.
Desde la perspectiva de ingeniería, el reto consiste en diseñar un sistema embebido que mida variables ambientales relevantes, procese localmente la información, clasifique niveles de riesgo y notifique de manera física y digital a los usuarios autorizados, todo ello con restricciones reales de costo, consumo, conectividad y facilidad de replicación.
## 4. Solución propuesta
### 4.1 Alcance funcional
- Medición de PM1.0, PM2.5 y PM10 mediante el sensor SEN0177.
- Estimación relativa de NH3 mediante MQ135.
- Medición de temperatura, humedad y presión con BME280.
- Procesamiento local en ESP32 con FreeRTOS.
- Visualización local en LCD y señalización mediante buzzer y LED RGB.
- Servidor web embebido con autenticación y visualización de datos en tiempo real.
- Histórico reciente de variables y botón de silenciamiento remoto de alarma.

### 4.2 Restricciones de diseño
- Uso obligatorio de ESP32 como plataforma embebida principal.
- Integración de sensores de bajo costo y disponibilidad comercial.
- Conectividad local por Wi-Fi sin depender de servicios en la nube ni MQTT.
- Necesidad de alertas in situ y tablero de control dentro de la WLAN local.
- Compatibilidad práctica con redes de 2.4 GHz para el ESP32.
- Operación estable con fuente externa de 5 V / 3 A o alimentación directa por USB.

### 4.3 Requerimientos consolidados
| Código | Descripción |
|---|---|
| RF-01 | Leer concentraciones de PM1.0, PM2.5 y PM10 desde SEN0177. |
| RF-02 | Leer señal analógica del MQ135 y estimar concentración relativa de NH3. |
| RF-03 | Leer temperatura, humedad y presión desde BME280. |
| RF-04 | Procesar señales y clasificar el estado ambiental localmente. |
| RF-05 | Visualizar variables y estado tanto en LCD como en dashboard web. |
| RF-06 | Activar alarma sonora y visual cuando se detecten condiciones de alerta. |
| RF-07 | Permitir autenticación y consulta de datos desde un cliente conectado a la WLAN. |
| RF-08 | Permitir silenciar la alarma física desde el dashboard sin detener el sistema. |

## 5. Arquitectura del sistema
El sistema adopta un paradigma de computación en el borde (edge computing). Los sensores recolectan datos, el ESP32 procesa localmente las variables, aplica la lógica de decisión y expone los resultados mediante un servidor HTTP embebido. La arquitectura se divide en adquisición sensorial, procesamiento/decisión, notificación local y visualización web.
### 5.1 Arquitectura software multicore
| Componente | Responsabilidad |
|---|---|
| Core 0 - Hardware & Logic | Lee SEN0177 por UART, MQ135 por ADC y BME280 por I2C; ejecuta la lógica de votación; actualiza LCD y actuadores. |
| Core 1 - Communications | Atiende el bucle principal, despacha peticiones HTTP y entrega los datos al dashboard. |
| Mutex dataMutex | Protege el acceso concurrente a variables globales compartidas y evita condiciones de carrera. |

El siguiente diagrama de secuencia representa la interacción concurrente entre la tarea de hardware/lógica, la tarea de comunicaciones y el acceso protegido a memoria compartida:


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


### 5.2 Seguridad y acceso
El sistema implementa autenticación local mediante contraseña y cookies de sesión. Las rutas protegidas del dashboard verifican la validez de la sesión antes de exponer datos o permitir acciones como el silenciamiento de la alarma. Este enfoque es suficiente para un entorno de laboratorio o despliegue universitario dentro de una WLAN controlada, aunque no sustituye mecanismos empresariales más robustos.


## 6. Diseño de hardware
### 6.1 Bill of Materials (BOM)
| Componente | Función | Interfaz | Voltaje |
|---|---|---|---|
| ESP32 Dev Module | Procesamiento, control y servidor web | UART, ADC, I2C, GPIO, Wi-Fi | 3.3 V |
| SEN0177 | Medición de PM1.0, PM2.5 y PM10 | UART | 5 V |
| MQ135 | Estimación relativa de NH3 | ADC | 5 V |
| BME280 | Temperatura, humedad y presión | I2C | 3.3 V |
| LCD I2C 16x2 | Visualización local | I2C | 5 V |
| Buzzer activo | Alarma sonora | GPIO digital | 5 V |
| LED RGB | Estado visual | PWM/GPIO | 3.3 V |
| Fuente externa | Alimentación del prototipo | DC/USB | 5 V - 3 A |

### 6.2 Asignación de pines
| Función | Pin ESP32 | Observación |
|---|---|---|
| SEN0177 RX/TX | GPIO 16 / GPIO 17 | UART a 9600 bps; DUST_RX=16 y DUST_TX=17. |
| MQ135 | GPIO 34 | Entrada analógica; ADC del ESP32. |
| BME280 SDA/SCL | GPIO 21 / GPIO 22 | Bus I2C compartido con la LCD. |
| LCD I2C | GPIO 21 / GPIO 22 | Dirección 0x27 en el firmware. |
| LED RGB | GPIO 25 / 26 / 27 | Canales R, G y B controlados por PWM. |
| Buzzer | GPIO 33 | Salida digital de alarma. |

### 6.3 Consideraciones eléctricas
- El sistema maneja dos dominios principales de voltaje: 3.3 V para el ESP32 y BME280, y 5 V para SEN0177, MQ135, LCD y buzzer.
- Todos los módulos comparten tierra común (GND).
- El MQ135 requiere precalentamiento para estabilización y tiene sensibilidad cruzada, por lo que sus lecturas deben interpretarse como estimaciones relativas.
- La fuente externa de 5 V / 3 A mejora la estabilidad del montaje frente a pruebas prolongadas y al uso simultáneo de sensores y actuadores.

### 6.4 Diagrama de bloques del hardware

El siguiente diagrama resume la integración física entre el ESP32, los sensores, los actuadores y la fuente de alimentación del prototipo:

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




## 7. Diseño de software y firmware
### 7.1 Lógica de ejecución
El firmware está diseñado para ser no bloqueante. Las tareas de lectura, análisis, actualización de LCD y control de alarma se ejecutan periódicamente, mientras el bucle principal atiende el servidor web. Esta separación mejora la responsividad del dashboard sin sacrificar el ciclo crítico de sensores.
### 7.2 Dashboard web y API local
El dashboard web fue desarrollado con HTML/CSS/JavaScript y muestra tarjetas con valores instantáneos, estado del sistema, evento detectado y un histórico reciente mediante gráficas. El sistema expone una API local para entregar los valores actuales y recibir acciones, entre ellas el silenciamiento remoto de la alarma.
### 7.3 Monitor serial
Durante la validación, el monitor serial se utilizó como mecanismo de verificación de conectividad. El sistema imprime una secuencia de puntos mientras intenta asociarse a la WLAN y, una vez conectado, muestra la IP local del ESP32, la cual es usada para acceder al dashboard desde un navegador.
## 8. Modelos de análisis de calidad del aire
### 8.1 K-means conceptual
El primer votante compara el vector de datos actual normalizado contra centroides predefinidos. La distancia euclidiana mínima permite asignar un clúster conceptual asociado a estados de normalidad, precaución o peligro.
### 8.2 Análisis de tendencia temporal
El segundo votante analiza una ventana corta de muestras y evalúa cambios sostenidos o abruptos. Si detecta una pendiente positiva relevante antes de alcanzar el umbral crítico absoluto, genera una alerta temprana.
### 8.3 Fusión ambiental
El tercer votante usa las variables del BME280 para contextualizar las lecturas de gases y material particulado. La temperatura, humedad y presión funcionan como moduladores del riesgo o del grado de confianza sobre las lecturas.
### 8.4 Decisión final
La clasificación final del sistema se obtiene por mayoría simple entre los tres votantes. Esta estrategia busca reducir falsos positivos y ofrecer una evaluación más robusta que la de un umbral único.

### 8.5 Diagrama lógico de decisión

La clasificación final del sistema se obtiene a partir de tres votantes complementarios: K-means conceptual, análisis de tendencia temporal y fusión ambiental. El siguiente diagrama resume el flujo lógico de decisión:

```mermaid
flowchart TD
    A[Lectura de sensores<br/>PM1.0, PM2.5, PM10, NH3, T, H, P] --> B[Normalización y preprocesamiento]
    B --> C1[Votante 1:<br/>K-means conceptual]
    B --> C2[Votante 2:<br/>Tendencia temporal]
    B --> C3[Votante 3:<br/>Fusión ambiental]

    C1 --> D[Mayoría simple]
    C2 --> D
    C3 --> D

    D --> E{Estado final}
    E -->|Normal| F[Sin alarma]
    E -->|Precaución| G[Monitoreo reforzado]
    E -->|Peligro| H[Activar buzzer, LED y alerta en dashboard]
```

## 9. Configuración experimental
- Las pruebas se realizaron inicialmente en un espacio cerrado con poca ventilación.
- Se generó humo durante la soldadura de algunos componentes, provocando aumento de material particulado y activación del buzzer.
- Posteriormente el prototipo se trasladó a un lugar con mayor circulación de aire, donde la alarma dejó de sonar.
- La conectividad se realizó mediante hotspot de teléfono celular configurado en banda de 2.4 GHz.
- Se verificó experimentalmente que el ESP32 no lograba conectarse de forma confiable a 5 GHz.
- La alimentación se realizó mediante fuente externa de 5 V / 3 A conectada a la expansion board del ESP32 dentro de una carcasa impresa en 3D.
- El dashboard fue visualizado desde el mismo celular que suministró la WLAN, usando la IP local reportada por el monitor serial.

![Monitor serial con IP local](e39f4054-00aa-4074-9b41-1e4d194de9ed.png)
## 10. Resultados y análisis
El dashboard mostró correctamente las variables instantáneas PM1.0, PM2.5, PM10, NH3 estimado, temperatura, humedad y presión, así como un histórico reciente de las mediciones. Durante la prueba en el espacio cerrado, el sistema detectó incremento de material particulado y activó la alarma sonora; al mover el prototipo a un área más ventilada, el estado volvió a normalidad y la alarma dejó de activarse. Se comprobó además que el buzzer puede silenciarse desde la interfaz web, confirmando la integración entre la lógica embebida y el dashboard.
Las gráficas observadas durante la validación mostraron una reducción progresiva en las series de PM luego del evento inicial, mientras que las variables meteorológicas permanecieron relativamente estables. Esto sugiere consistencia del sistema frente a cambios del entorno. La conectividad en 2.4 GHz debe documentarse como condición de operación y replicación del prototipo.
![Vista principal del dashboard](7fa097ef-2443-4494-aab5-6dcb144708b0.png)
![Histórico de PM](439dda67-2efb-4ddb-9661-1fe01d3fe9da.png)
![Histórico de NH3](aee7cc24-60b5-47f5-bd4e-c32856892eb9.png)
## 11. Protocolo de pruebas y autoevaluación
| ID | Prueba | Resultado esperado | Resultado obtenido |
|---|---|---|---|
| PR-01 | Conectividad Wi-Fi local | El ESP32 debe conectarse a la WLAN y reportar IP local. | Exitoso |
| PR-02 | Compatibilidad de banda | El sistema debe operar en una banda compatible. | Exitoso en 2.4 GHz; no exitoso en 5 GHz |
| PR-03 | Acceso al dashboard | La IP local debe abrir el tablero desde un navegador en la misma WLAN. | Exitoso |
| PR-04 | Visualización de variables | Deben mostrarse todas las variables ambientales en el dashboard. | Exitoso |
| PR-05 | Histórico reciente | Las gráficas deben reflejar la evolución temporal de las variables. | Exitoso |
| PR-06 | Alarma in situ | El buzzer debe activarse ante el evento de humo en espacio cerrado. | Exitoso |
| PR-07 | Cambio de entorno | La alarma debe cesar al disminuir el contaminante en zona ventilada. | Exitoso |
| PR-08 | Silenciamiento remoto | La alarma física debe poder silenciarse desde el dashboard. | Exitoso |

El protocolo permitió validar con éxito la conectividad, la visualización local y remota, la activación de la alarma y el control del buzzer desde el dashboard. No obstante, todavía existen elementos por fortalecer: ampliar la trazabilidad del monitor serial, aumentar el número de escenarios de prueba y complementar la documentación con fotos del montaje físico, video de validación y asignación explícita de roles por integrante.
## 12. Guía de replicación del prototipo
1. Ensamblar el hardware siguiendo la tabla de pines y compartir GND entre todos los módulos.
2. Conectar el ESP32 al computador por USB e instalar en el IDE de Arduino las librerías necesarias: Adafruit Unified Sensor, Adafruit BME280 Library, Adafruit BusIO y LiquidCrystal I2C.
3. Abrir el archivo del firmware, configurar la red Wi-Fi (SSID y contraseña) y definir la contraseña del dashboard.
4. Compilar y cargar el sketch en la placa ESP32 Dev Module.
5. Energizar el prototipo con USB o con la fuente externa de 5 V / 3 A.
6. Abrir el monitor serial a 115200 baudios y esperar la secuencia de puntos seguida por el mensaje de conexión y la IP local.
7. Conectar un celular o portátil a la misma WLAN, preferiblemente una red 2.4 GHz o hotspot de celular.
8. Ingresar en el navegador a http://IP_local y autenticarse en el dashboard.
9. Verificar visualización de variables, histórico reciente, LCD local y funcionamiento del buzzer.
10. Para validar la alarma, introducir una fuente controlada de humo o incremento de partículas; para validar el control remoto, silenciar la alarma desde el dashboard.

## 13. Roles y contribuciones del equipo

La asignación de roles y contribuciones del equipo se consolidó a partir de las actas de trabajo y validación desarrolladas durante la segunda fase del proyecto. Cada integrante asumió responsabilidades específicas en diseño, implementación, integración, pruebas y documentación, como se resume a continuación:

| Integrante | Rol principal | Actividades desarrolladas | Evidencia / entregable |
|---|---|---|---|
| **Juanita Parra Suárez** | **Líder de arquitectura de software y documentación técnica** | Programación de tareas en **FreeRTOS** y definición de sincronización mediante **Mutex** para proteger la memoria compartida. Finalización de la **interfaz web responsiva** y validación de criterios de diseño visual. Auditoría final de la **Wiki**, revisión de restricciones económicas y sociales, y verificación del cumplimiento de estándares **IEEE** y simbología **UML 2.5**. | Implementación de concurrencia segura en el firmware, dashboard responsivo, revisión final de la wiki técnica y validación formal de diagramas y estándares. |
| **Daniel Felipe Pallares Klein** | **Líder de servidor web embebido y analítica del sistema** | Configuración del **servidor web asíncrono** y soporte a la conectividad del sistema. Ajuste de **centroides para K-Means** y refinamiento del algoritmo de clasificación. Validación de la **estabilidad del servidor bajo carga múltiple** durante las pruebas finales. Responsable de la **carga final del código y README** del proyecto. | Servidor web funcional, ajuste del modelo K-Means, validación de concurrencia/estabilidad y entrega final del código fuente con documentación base. |
| **Juan Sebastián Ulloa Mejía** | **Líder de integración hardware-dashboard y validación experimental** | Ejecución de **pruebas de lectura serial (PM2.5)** en la fase inicial de integración. Conexión de la **API** con las gráficas dinámicas del dashboard usando **Chart.js**. Verificación de la respuesta física del sistema (**Buzzer/LED**) frente a partículas de humo durante la validación final. Responsable de las **pruebas finales de hardware** y del **video de sustentación**. | Integración entre adquisición de datos y dashboard, validación experimental de sensores y actuadores, pruebas de respuesta física ante humo y material audiovisual de sustentación. |

## 14. Declaración de uso de inteligencia artificial
Durante el desarrollo del proyecto se utilizaron herramientas de IA generativa como apoyo a la redacción técnica, revisión de coherencia, estructuración de la wiki, depuración conceptual y generación de borradores para diagramas y descripciones formales. La información producida con apoyo de IA fue contrastada con documentación oficial, hojas de datos, código implementado y validación experimental del prototipo.
- Herramienta principal utilizada: ChatGPT.
- Usos principales: redacción técnica, revisión de consistencia, mejora de la estructura documental y apoyo en el análisis de pruebas.
- No se utilizó IA para fabricar resultados ni sustituir la validación experimental del prototipo.

## 15. Conclusiones y trabajo futuro
La segunda entrega del proyecto demuestra una evolución clara frente al Challenge 1, al transformar un nodo de monitoreo local en una solución IoT con tablero web embebido, conectividad local y arquitectura multicore sobre FreeRTOS. El sistema logró medir variables ambientales relevantes, representar datos instantáneos e históricos, activar alarmas in situ y permitir control remoto del buzzer desde el dashboard. La validación funcional confirmó el comportamiento esperado frente a un evento real de humo y la necesidad operativa de usar redes de 2.4 GHz.
- Agregar almacenamiento local o remoto de eventos para aumentar trazabilidad.
- Fortalecer el registro serial y la observabilidad del sistema.
- Realizar campañas de prueba con mayor repetibilidad y comparación frente a instrumentos de referencia.
- Documentar y publicar de forma completa roles, video de validación y esquemáticos definitivos.
- Explorar endurecimiento de seguridad y configuración de red más flexible para futuras versiones.

## 16. Referencias
[1] World Health Organization, "Ambient (outdoor) air quality and health," WHO Fact Sheets, 2024. [En línea]. Disponible en: https://www.who.int/news-room/fact-sheets/detail/ambient-(outdoor)-air-quality-and-health

[2] Greenpeace Colombia, "La calidad del aire en Colombia sigue siendo una amenaza para la salud pública," 2024. [En línea]. Disponible en: https://www.greenpeace.org/colombia/noticia/campanas/contaminacion/la-calidad-del-aire-en-colombia-sigue-siendo-una-amenaza-para-la-salud-publica/

[3] A. Al-Fuqaha, M. Guizani, M. Mohammadi, M. Aledhari, y M. Ayyash, "Internet of Things: A Survey on Enabled Technologies, Protocols, and Applications," *IEEE Communications Surveys & Tutorials*, vol. 17, no. 4, pp. 2347-2376, 2015.

[4] Espressif Systems, "ESP32 Technical Reference Manual," v4.6, 2023. [En línea]. Disponible en: https://docs.espressif.com/

[5] Real-Time Engineers Ltd., "FreeRTOS Kernel Documentation," 2024. [En línea]. Disponible en: https://www.freertos.org/

[6] Bosch Sensortec, "BME280 Environmental Sensor Datasheet," 2021.

