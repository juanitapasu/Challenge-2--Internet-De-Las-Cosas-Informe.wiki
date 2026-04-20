# Sistema de Monitoreo Ambiental Inteligente Basado en Arquitectura Multicore y Fusión Sensorial
## Universidad de La Sabana
Facultad de Ingeniería — Programa de Ingeniería Informática  
Curso: Internet de las Cosas (IoT) — Semestre 2026-1  
Docente: Juan Manuel Aranda López King  
Fecha: Abril 2026  

### Integrantes
- Juanita Parra Suárez — 0000325708  
- Daniel Felipe Pallares Kelin — 0000322826  
- Juan Sebastián Ulloa Mejía — 0000271579  


## 1. Resumen

Este informe presenta la segunda entrega del proyecto de monitoreo ambiental para la región Sabana Centro, la cual retoma y amplía el prototipo desarrollado en el Challenge 1. En la primera fase se definió el problema ambiental, se seleccionó el ESP32 como plataforma embebida principal, se integraron sensores ambientales de bajo costo y se implementó un esquema de monitoreo in situ con visualización local en LCD y alerta sonora mediante buzzer [1]. Sobre esa base, la presente entrega evoluciona la solución hacia un nodo IoT con arquitectura multicore sobre FreeRTOS, conectividad local mediante WLAN, dashboard web embebido y un esquema de decisión basado en K-means conceptual, análisis de tendencia temporal y fusión ambiental. Las pruebas funcionales realizadas demostraron visualización correcta de variables, acceso al dashboard desde red local, respuesta del sistema ante humo generado por soldadura y silenciamiento remoto de la alarma desde la interfaz web.

## 2. Continuidad del Challenge 1 y alcance de la segunda entrega

El Challenge 2 no corresponde a un desarrollo aislado, sino a la evolución directa del prototipo construido en el Challenge 1. En la primera entrega se documentaron el problema ambiental en Sabana Centro, la selección del hardware base, el enfoque de monitoreo autónomo, la visualización local mediante LCD, la alerta sonora in situ, el modelado inicial del sistema y las consideraciones eléctricas y de integración del prototipo [1]. A partir de esa base, la segunda fase incorpora conectividad local, servidor HTTP embebido, dashboard responsive, concurrencia segura sobre ESP32 y una lógica de análisis más robusta para la clasificación del estado ambiental.

### 2.1 Síntesis de lo alcanzado en el Challenge 1
- Definición del problema ambiental en la región Sabana Centro y su relación con salud pública.
- Selección del ESP32 como plataforma embebida principal.
- Integración base de los sensores SEN0177, MQ135 y BME280.
- Desarrollo de una lógica local de clasificación y alerta in situ.
- Visualización local de variables y estado ambiental en LCD I2C.
- Diseño conceptual de arquitectura, BOM, UML y consideraciones eléctricas.

Los elementos anteriores constituyen la base técnica y conceptual heredada del Challenge 1, sobre la cual se construye la arquitectura conectada y la validación funcional desarrollada en esta segunda entrega [1].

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

La comparación anterior resume la transición desde un prototipo autónomo orientado a monitoreo y alerta local hacia una solución IoT más completa, con visualización web, conectividad local y arquitectura multicore, manteniendo la continuidad funcional definida en la primera entrega [1].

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
- Compatibilidad práctica con redes de **2.4 GHz** para el ESP32.
- Operación estable con fuente externa de 5 V / 3 A o alimentación directa por USB.

#### Justificación técnica de la banda Wi-Fi utilizada

Durante la validación experimental se observó que el sistema se conecta de forma confiable cuando el hotspot o la red inalámbrica opera en **2.4 GHz**, mientras que no logró establecer conexión estable en configuraciones de **5 GHz**. Este comportamiento es consistente con la documentación oficial del fabricante. El datasheet del ESP32 describe el dispositivo como un chip Wi-Fi/Bluetooth de **2.4 GHz** y especifica soporte para **IEEE 802.11 b/g/n**, incluyendo explícitamente **802.11n (2.4 GHz)**. Por tanto, la necesidad de emplear una WLAN en 2.4 GHz no corresponde a una falla del prototipo, sino a una condición técnica propia del hardware seleccionado [2].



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

El sistema adopta un paradigma de computación en el borde (*edge computing*), en el que la adquisición sensorial, la clasificación del estado ambiental y la activación de actuadores se realizan localmente sobre el ESP32. Para soportar esta lógica sin comprometer la atención del dashboard, la solución se implementa mediante tareas concurrentes gestionadas con FreeRTOS, permitiendo separar el procesamiento de hardware del manejo de comunicaciones y visualización web [3]. La arquitectura resultante se organiza en cuatro bloques principales: adquisición sensorial, procesamiento y decisión, notificación local y visualización remota dentro de la WLAN.

### 5.1 Arquitectura software multicore

La lógica del firmware se distribuye de forma concurrente para desacoplar la lectura de sensores y la toma de decisiones del manejo del servidor web embebido. En esta organización, la tarea de **hardware y lógica** se ejecuta en un núcleo dedicado, mientras que el bucle principal queda disponible para la atención de clientes HTTP, autenticación y entrega de datos al dashboard. El acceso a las variables globales compartidas se protege mediante un **mutex**, evitando condiciones de carrera entre lectura, actualización y serialización de datos.

| Componente | Responsabilidad |
|---|---|
| Core 0 - Hardware & Logic | Lee SEN0177 por UART, MQ135 por ADC y BME280 por I2C; ejecuta la lógica de votación; actualiza LCD y actuadores. |
| Bucle principal - Communications | Atiende el servidor web, procesa autenticación, despacha peticiones HTTP y entrega datos al dashboard. |
| Mutex `dataMutex` | Protege el acceso concurrente a variables globales compartidas y evita inconsistencias entre tareas. |

El siguiente diagrama de secuencia resume la interacción concurrente entre la tarea de hardware/lógica, el servidor web y la memoria compartida protegida:

```mermaid
sequenceDiagram
    autonumber
    participant U as Usuario/Navegador
    participant W as WebServer ESP32
    participant M as Mutex dataMutex
    participant S as Estado global compartido
    participant H as TaskHardware Core 0

    H->>H: Leer SEN0177, MQ135 y BME280
    H->>M: xSemaphoreTake()
    M-->>H: acceso concedido
    H->>S: Actualizar pm1, pm25, pm10, nh3, t, h, p
    H->>S: Actualizar estado, causa y muted
    H->>M: xSemaphoreGive()

    U->>W: GET /api/data
    W->>W: Verificar cookie de sesión
    alt Usuario autenticado
        W->>M: xSemaphoreTake()
        M-->>W: acceso concedido
        W->>S: Leer variables actuales
        W->>M: xSemaphoreGive()
        W-->>U: HTTP 200 + JSON
    else No autenticado
        W-->>U: HTTP 401 / redirección a login
    end

    U->>W: POST /api/mute
    W->>M: xSemaphoreTake()
    W->>S: Cambiar buzzerMuted
    W->>M: xSemaphoreGive()
    W-->>U: HTTP 200
```

El siguiente fragmento evidencia la creación de una tarea específica de hardware fijada al **Core 0**, mientras el bucle principal queda disponible para la atención de clientes web:

```cpp
xTaskCreatePinnedToCore(
  hardwareLogicTask,
  "TaskHardware",
  10000,
  NULL,
  1,
  &TaskHardware,
  0
);
```

Este esquema permite que `hardwareLogicTask` se encargue de la lectura de sensores, ejecución de la lógica de decisión, actualización del LCD y control del buzzer, mientras que la capa de comunicaciones permanece desacoplada para atender el dashboard y la API REST local.

### 5.2 Arquitectura de despliegue y conectividad local

A nivel de despliegue, el ESP32 opera como nodo IoT autónomo y como **servidor web embebido** dentro de una WLAN local en **2.4 GHz**. Los sensores ambientales entregan información al microcontrolador mediante UART, ADC e I2C, mientras que los actuadores locales permiten notificación inmediata en sitio. De forma paralela, un usuario autenticado puede acceder desde un celular o PC conectado a la misma red inalámbrica para consultar el dashboard, revisar el estado ambiental y ejecutar acciones remotas como el silenciamiento del buzzer.

El siguiente diagrama resume la arquitectura física y de conectividad del sistema dentro de la WLAN local:

```mermaid
flowchart LR
    subgraph WLAN["WLAN local 2.4 GHz"]
        USER["Usuario autorizado<br/>Celular o PC con navegador"]
        ESP["ESP32<br/>Servidor web embebido"]
    end

    USER <-->|HTTP / Login / Dashboard / API| ESP

    SEN["SEN0177<br/>PM1.0 / PM2.5 / PM10"] -->|UART| ESP
    MQ["MQ135<br/>NH3 estimado"] -->|ADC| ESP
    BME["BME280<br/>Temp / Hum / Pres"] -->|I2C| ESP

    ESP -->|I2C| LCD["LCD 16x2"]
    ESP -->|GPIO| BUZ["Buzzer"]
    ESP -->|PWM/GPIO| RGB["LED RGB"]

    PWR["Fuente 5 V / 3 A"] --> ESP
```

Esta organización evidencia que la solución no depende de servicios externos en la nube ni de protocolos como MQTT, ya que la captura, el procesamiento, la visualización y el control ocurren localmente dentro de la red inalámbrica de operación.

### 5.3 Seguridad y acceso

El sistema implementa un mecanismo básico de control de acceso mediante autenticación por contraseña y cookie de sesión. Aunque no corresponde a un esquema de seguridad empresarial, sí resulta adecuado para un entorno académico o de laboratorio dentro de una WLAN controlada. Bajo este enfoque, solo los usuarios autenticados pueden acceder al dashboard principal, consultar la API de datos y ejecutar acciones de control sobre la alarma.

El siguiente bloque muestra la verificación de sesión activa y la redirección al formulario de inicio de sesión cuando el usuario no está autenticado:

```cpp
bool is_authenticated() {
  if (server.hasHeader("Cookie")) {
    String cookie = server.header("Cookie");
    if (cookie.indexOf("SESSION_ID=1") != -1) return true;
  }
  return false;
}

void handleRoot() {
  if (!is_authenticated()) {
    server.sendHeader("Location", "/login");
    server.send(303);
    return;
  }
  server.send(200, "text/html", index_html);
}

void handleLoginGet() {
  if (is_authenticated()) {
    server.sendHeader("Location", "/");
    server.send(303);
    return;
  }
  server.send(200, "text/html", login_html);
}
```

La lógica anterior restringe el acceso al dashboard principal y fuerza el flujo de autenticación antes de exponer la interfaz de monitoreo. Esto añade una capa de control mínimo para evitar acceso no autorizado a las rutas de visualización y control, manteniendo coherencia con el requerimiento del reto de limitar el acceso al tablero a dispositivos autorizados dentro de la WLAN local.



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


La base de hardware implementada en esta segunda fase conserva la selección principal de componentes definida en el Challenge 1, particularmente el uso del ESP32 como unidad central de procesamiento, los sensores ambientales, la visualización local y el esquema de alerta física [1]. Sobre esa base, la presente entrega refuerza la integración del prototipo aprovechando la conectividad Wi-Fi, las interfaces periféricas y la capacidad de procesamiento local del ESP32, mientras que el BME280 aporta medición integrada de temperatura, humedad y presión en un solo módulo, lo que favorece una arquitectura compacta y coherente con los objetivos del sistema [2], [4].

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

### 6.5 Plano eléctrico / esquema de conexión

El siguiente plano eléctrico muestra la conexión física real entre el ESP32, los sensores, los actuadores y la fuente de alimentación. Este esquema complementa la tabla de asignación de pines y facilita la replicación del prototipo, al evidenciar la distribución de señales, alimentación y tierra común del sistema.

![Plano eléctrico del prototipo](https://github.com/juanitapasu/Challenge-1--Internet-De-Las-Cosas-Informe/blob/main/Imagenes/plano_electrico.jpeg?raw=true)

## 7. Diseño de software y firmware


### 7.1 Lógica de ejecución
El firmware está diseñado para ser no bloqueante. Las tareas de lectura, análisis, actualización de LCD y control de alarma se ejecutan periódicamente, mientras el bucle principal atiende el servidor web. Esta separación mejora la responsividad del dashboard sin sacrificar el ciclo crítico de sensores.

```mermaid
flowchart TD
    A[Inicio del ciclo de hardwareLogicTask] --> B[Leer sensores<br/>SEN0177, MQ135, BME280]
    B --> C[Normalizar variables<br/>PM1, PM25, PM10, NH3]
    C --> D[Actualizar historial<br/>PM25 y NH3]
    D --> E[Votante 1:<br/>K-means conceptual]
    D --> F[Votante 2:<br/>Tendencia temporal]
    D --> G[Votante 3:<br/>Fusión ambiental]
    E --> H[Mayoría simple]
    F --> H
    G --> H
    H --> I[Actualizar estado global<br/>estado, causa, nivel]
    I --> J[Actualizar LED RGB]
    J --> K{Estado final}
    K -->|Normal| L[Apagar buzzer]
    K -->|Precaución| M[Buzzer intermitente lento]
    K -->|Peligro| N[Buzzer intermitente rápido]
    L --> O[Actualizar LCD]
    M --> O
    N --> O
    O --> P[vTaskDelay]
    P --> A
```

### 7.2 Dashboard web y API local
La comunicación entre el firmware y el dashboard se realiza a través de una API REST local embebida en el ESP32. Esta API entrega las variables actuales del sistema en formato JSON, permitiendo al frontend actualizar tarjetas, estado general y gráficas históricas.

El siguiente fragmento corresponde a la construcción de la respuesta JSON en la ruta `/api/data`:

```cpp
void handleData() {
  if (!is_authenticated()) {
    server.send(401, "text/plain", "Unauthorized");
    return;
  }

  // Construir el JSON bloqueando el Mutex para asegurar datos consistentes
  xSemaphoreTake(dataMutex, portMAX_DELAY);
  String json = "{";
  json += "\"pm1\":" + String(pm1_0) + ",";
  json += "\"pm25\":" + String(pm2_5) + ",";
  json += "\"pm10\":" + String(pm10) + ",";
  json += "\"nh3\":\"" + String(nh3_ppm, 2) + "\",";
  json += "\"t\":" + (isnan(tempC) ? "null" : String(tempC, 1)) + ",";
  json += "\"h\":" + (isnan(humRH) ? "null" : String(humRH, 1)) + ",";
  json += "\"p\":" + (isnan(pres_hPa) ? "null" : String(pres_hPa, 1)) + ",";
  json += "\"estado\":\"" + currentEstado + "\",";
  json += "\"causa\":\"" + currentCausa + "\",";
  json += "\"muted\":" + String(buzzerMuted ? "true" : "false");
  json += "}";
  xSemaphoreGive(dataMutex);

  server.send(200, "application/json", json);
}
```

Este diseño garantiza que el dashboard consulte un estado consistente del sistema, ya que el acceso a variables compartidas queda protegido por dataMutex durante la construcción del JSON.


### 7.3 Monitor serial
Durante la validación, el monitor serial se utilizó como mecanismo de verificación de conectividad. El sistema imprime una secuencia de puntos mientras intenta asociarse a la WLAN y, una vez conectado, muestra la IP local del ESP32, la cual es usada para acceder al dashboard desde un navegador.


## 8. Modelos de análisis de calidad del aire

La lógica de decisión implementada en el ESP32 no realiza entrenamiento en tiempo real dentro del microcontrolador. En su lugar, utiliza parámetros precalculados obtenidos en una etapa previa de análisis offline, entre ellos centroides para el votante K-means conceptual y percentiles de referencia (`P75`, `P90`) empleados por las reglas de fusión y tendencia. Este enfoque permite trasladar al firmware una versión computacionalmente liviana del modelo, manteniendo tiempos de respuesta adecuados para un sistema embebido de bajo costo. Además, la clasificación multivariable utilizada en esta segunda fase conserva continuidad con la lógica conceptual desarrollada en el Challenge 1, aunque ahora se documenta con mayor detalle y se integra dentro de una arquitectura concurrente y un tablero web embebido [1].

### 8.1 Origen del dataset y parametrización del modelo

La etapa de parametrización parte de un dataset estructurado en formato Excel, a partir del cual se seleccionaron las variables PM1, PM2.5, PM10 y NH3 como entrada del proceso de entrenamiento. Antes de ejecutar cualquier algoritmo, el script valida la existencia de las columnas requeridas, convierte los datos a formato numérico, elimina registros inválidos y construye la matriz final que será usada por el modelo. De esta forma, el entrenamiento se apoya únicamente en observaciones consistentes y comparables, evitando que valores faltantes o errores de formato distorsionen los resultados [6], [7].

```python
def load_and_clean_excel(path: str, features: list[str]) -> np.ndarray:
    df = pd.read_excel(path)

    missing = [c for c in features if c not in df.columns]
    if missing:
        raise ValueError(
            f"Faltan columnas: {missing}\n"
            f"Columnas disponibles: {df.columns.tolist()}"
        )

    X = df[features].apply(pd.to_numeric, errors="coerce").dropna()

    if len(X) < 50:
        raise ValueError(
            f"Hay muy pocas filas válidas ({len(X)}). "
            "Revisa NaNs o nombres de columnas."
        )

    return X.to_numpy(dtype=float)
```

Este preprocesamiento constituye la base del entrenamiento offline y asegura que los parámetros exportados al firmware provengan de un conjunto de datos depurado y técnicamente utilizable.

### 8.2 K-means conceptual

Una vez construida la matriz de entrada, el entrenamiento compara distintos valores de K mediante la métrica *silhouette score*, con el fin de verificar qué configuración ofrece una segmentación razonable para los datos empleados. A partir de esa validación se adopta **K = 3**, coherente con la necesidad de contar con tres niveles operativos de decisión en el prototipo. El siguiente bloque muestra la lógica empleada para entrenar el modelo y evaluar configuraciones candidatas antes de fijar el modelo final [7].

```python
def fit_kmeans(X: np.ndarray, k: int) -> KMeans:
    km = KMeans(n_clusters=k, n_init=20, random_state=42)
    km.fit(X)
    return km

def validate_k_candidates(X: np.ndarray, ks: list[int]) -> list[tuple[int, float]]:
    results = []
    for k in ks:
        km = fit_kmeans(X, k)
        score = silhouette_score(X, km.labels_)
        results.append((k, float(score)))
    return results
```

En el firmware, este entrenamiento se traduce en un votante K-means conceptual que compara cada nueva observación normalizada con centroides previamente calculados y asigna el clúster cuya distancia euclidiana sea mínima. Así, el ESP32 no ejecuta el entrenamiento completo, sino solamente la inferencia ligera necesaria para clasificar el estado ambiental localmente.

```cpp
Level voteKMeans(const float x[4], int &bestCluster, float &bestDist){
  bestDist = 1e9f;
  for(int k=0; k<K; k++){
    float d = 0.0f;
    for(int j=0; j<4; j++) d += sqf(CENTROIDS[k][j] - x[j]);
    if(d < bestDist){ 
      bestDist = d; 
      bestCluster = k; 
    }
  }
  return (Level)CLUSTER_LEVEL[bestCluster];
}
```

En este contexto, `x` representa el vector de características normalizadas y `CENTROIDS` almacena los centroides obtenidos en la etapa offline. El resultado no entrega directamente una concentración, sino una categoría preliminar de riesgo que posteriormente es combinada con otros votantes.

### 8.3 Fusión ambiental

Además del componente basado en clustering, el entrenamiento offline calcula umbrales percentilares por variable. Estos percentiles se utilizan como referencias interpretables de precaución y peligro, reforzando la clasificación del sistema sin depender exclusivamente del clúster asignado. En particular, `P75` se emplea como referencia de advertencia y `P90` como referencia de mayor severidad [7].

```python
def compute_percentile_thresholds(X: np.ndarray, features: list[str]) -> dict:
    p75 = np.percentile(X, P_PRECAUCION, axis=0)
    p90 = np.percentile(X, P_PELIGRO, axis=0)

    return {
        f"P{P_PRECAUCION}": {features[i]: float(p75[i]) for i in range(len(features))},
        f"P{P_PELIGRO}": {features[i]: float(p90[i]) for i in range(len(features))},
    }
```

Sobre esta base, el segundo votante del sistema implementa una lógica de fusión ambiental. En esta capa no solo se consideran contaminantes normalizados, sino también variables meteorológicas como temperatura, humedad y presión, ya que estas pueden modificar el contexto de riesgo o la confiabilidad de la lectura.

```cpp
Level voteFlagsFusion(const float x[4], float t, float h, float p){
  int danger = 0;
  int caution = 0;

  for(int j=0; j<4; j++){
    if(x[j] > P90[j]) danger++;
    else if(x[j] > P75[j]) caution++;
  }

  int envStress = 0;

  if(!isnan(t)) {
    if(t > 30.0f || t < 5.0f) envStress += 1;
  }
  if(!isnan(h)) {
    if(h > 75.0f) envStress += 1;
  }
  if(!isnan(p)) {
    // Calibrado para la altitud de la Sabana de Bogotá
    if(p < 710.0f || p > 770.0f) envStress += 1;
  }

  if(danger >= 2) return PELIGRO;
  if(danger == 1 && envStress >= 1) return PELIGRO;
  if((danger + caution) >= 2) return PRECAUCION;
  if((danger + caution) == 1 && envStress >= 2) return PRECAUCION;

  return NORMAL;
}
```

La lógica anterior permite modular la clasificación de riesgo a partir de percentiles y del contexto atmosférico medido por el BME280, mejorando la interpretación del estado ambiental frente a un enfoque basado únicamente en umbrales absolutos.

### 8.4 Análisis de tendencia temporal

El tercer votante se basa en el comportamiento temporal reciente de las variables. Su propósito es detectar incrementos sostenidos o súbitos antes de que las magnitudes absolutas alcancen niveles extremos, de modo que el sistema pueda anticipar cambios relevantes en el entorno y no solo reaccionar a valores instantáneos.

```cpp
Level voteTrend(){
  if(histCount < WIN) return NORMAL;

  int i_now  = (histIdx - 1 + WIN) % WIN;
  int i_prev = (histIdx - 4 + WIN) % WIN;

  float dp = histPM25[i_now] - histPM25[i_prev];
  float dn = histNH3[i_now]  - histNH3[i_prev];

  if((dp > 0.0f && histPM25[i_now] > P75[1]) ||
     (dn > 0.0f && histNH3[i_now] > P75[3])){
    if(histPM25[i_now] > P90[1] || histNH3[i_now] > P90[3]) return PELIGRO;
    return PRECAUCION;
  }

  return NORMAL;
}
```

Este votante no depende únicamente del valor puntual de una muestra, sino de la variación observada dentro de una ventana temporal. Así, el prototipo puede identificar tendencias de deterioro antes de que se consolide un evento claramente crítico.

### 8.5 Exportación de parámetros y decisión final

Una vez completado el entrenamiento, el script exporta los centroides, el mapeo de clústeres a niveles de riesgo y los umbrales calculados a un archivo JSON. Este archivo funciona como puente entre la etapa de análisis offline y la implementación en el ESP32, ya que permite trasladar al firmware una versión compacta del modelo sin obligar al microcontrolador a ejecutar el proceso completo de entrenamiento [7].

```python
export = {
    "features": FEATURES,
    "data_assumption": "Features are normalized ~[0,1] (as in provided dataset).",
    "percentile_thresholds": thresholds,
    "kmeans": {
        "k": 3,
        "centroids": [[float(v) for v in row] for row in centroids],
        "cluster_to_level": {str(k): v for k, v in cluster_to_level.items()},
    },
    "validation": {
        "silhouette_k_candidates": [{"k": k, "silhouette": sc} for k, sc in k_scores],
        "silhouette_k3": sil,
        "cluster_distribution": dist,
    },
}
```

Sobre estos parámetros exportados, la clasificación final del sistema se obtiene mediante un mecanismo de mayoría simple entre los tres votantes implementados: K-means conceptual, tendencia temporal y fusión ambiental.

```cpp
Level majority(Level a, Level b, Level c){
  int counts[3] = {0,0,0};
  counts[(int)a]++; 
  counts[(int)b]++; 
  counts[(int)c]++;

  int best = 0;
  if(counts[1] > counts[best]) best = 1;
  if(counts[2] > counts[best]) best = 2;

  return (Level)best;
}
```

Este enfoque permite combinar tres criterios complementarios sin depender exclusivamente de una sola fuente de decisión. La mayoría simple reduce la sensibilidad frente a ruido puntual y mejora la robustez del sistema ante lecturas aisladas o fluctuaciones breves.


### 8.6 Diagrama lógico de decisión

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


## 10. Resultados y análisis
El dashboard mostró correctamente las variables instantáneas PM1.0, PM2.5, PM10, NH3 estimado, temperatura, humedad y presión, así como un histórico reciente de las mediciones. Durante la prueba en el espacio cerrado, el sistema detectó incremento de material particulado y activó la alarma sonora; al mover el prototipo a un área más ventilada, el estado volvió a normalidad y la alarma dejó de activarse. Se comprobó además que el buzzer puede silenciarse desde la interfaz web, confirmando la integración entre la lógica embebida y el dashboard.
Las gráficas observadas durante la validación mostraron una reducción progresiva en las series de PM luego del evento inicial, mientras que las variables meteorológicas permanecieron relativamente estables. Esto sugiere consistencia del sistema frente a cambios del entorno. La conectividad en 2.4 GHz debe documentarse como condición de operación y replicación del prototipo.      

Estos resultados evidencian una evolución funcional respecto al prototipo previo, ya que mantienen la capacidad de monitoreo y alerta in situ heredada del Challenge 1 y la extienden con conectividad local, visualización web y control remoto de la alarma [1].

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

### 11.1 Video demostrativo de validación

El video demostrativo de la segunda entrega, donde se evidencia el funcionamiento del prototipo, la conexión del ESP32 a la WLAN local, la visualización en el dashboard, la activación de la alarma in situ y el silenciamiento remoto del buzzer, puede consultarse en el siguiente enlace:

[Ver video demostrativo del prototipo](https://drive.google.com/file/d/1PRkyGBDBBRBatc8bM90yUQjHJFjpp557/view?usp=sharing)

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
- Se utilizó para generar las diapositivas del peach [Diapositvas](https://gamma.app/docs/Sistema-de-Monitoreo-Ambiental-Inteligente-d1kc65cdcamk3og)

## 15. Conclusiones y trabajo futuro
La segunda entrega del proyecto demuestra una evolución clara frente al Challenge 1, al transformar un nodo de monitoreo local en una solución IoT con tablero web embebido, conectividad local y arquitectura multicore sobre FreeRTOS. El sistema logró medir variables ambientales relevantes, representar datos instantáneos e históricos, activar alarmas in situ y permitir control remoto del buzzer desde el dashboard. La validación funcional confirmó el comportamiento esperado frente a un evento real de humo y la necesidad operativa de usar redes de 2.4 GHz.
- Agregar almacenamiento local o remoto de eventos para aumentar trazabilidad.
- Fortalecer el registro serial y la observabilidad del sistema.
- Realizar campañas de prueba con mayor repetibilidad y comparación frente a instrumentos de referencia.
- Documentar y publicar de forma completa roles, video de validación y esquemáticos definitivos.
- Explorar endurecimiento de seguridad y configuración de red más flexible para futuras versiones.

En este sentido, la segunda entrega no reemplaza el trabajo anterior, sino que representa su extensión natural desde un nodo autónomo de monitoreo local hacia una solución IoT más completa y conectada, manteniendo la continuidad técnica del Challenge 1 [1].

## 16. Referencias
[1] J. Parra Suárez, D. F. Pallares Klein, and J. S. Ulloa Mejía, “Sistema IoT de Bajo Costo para Monitoreo de la Calidad del Aire en la Región Sabana Centro,” GitHub Wiki, Universidad de La Sabana, Mar. 2026. [En línea]. Disponible en: https://github.com/juanitapasu/Challenge-1--Internet-De-Las-Cosas-Informe. [Accedido: abr. 2026].

[2] Espressif Systems, *ESP32 Series Datasheet*, ver. 5.2, 2025. [En línea]. Disponible en la documentación oficial de Espressif: https://documentation.espressif.com/esp32_datasheet_en.html?q=ESP32%20DATASHEET.

[3] Real-Time Engineers Ltd., "FreeRTOS Kernel Documentation," 2024. [En línea]. Disponible en: https://www.freertos.org/

[4] Bosch Sensortec, "BME280 Datasheet," [En línea]. Disponible en: https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf

[5] J. Parra Suárez, D. F. Pallares Klein, and J. S. Ulloa Mejía, “Video demostrativo de validación del prototipo de monitoreo ambiental inteligente,” Google Drive video, abr. 2026. [En línea]. Disponible en: https://drive.google.com/file/d/1PRkyGBDBBRBatc8bM90yUQjHJFjpp557/view?usp=sharing

[6] J. S. Ulloa Mejía, “Dataset-IOT,” archivo Excel para entrenamiento del modelo de clasificación ambiental, SharePoint, Universidad de La Sabana, 2026. [En línea]. Disponible en: https://unisabanaedu-my.sharepoint.com/:x:/g/personal/juanulme_unisabana_edu_co/IQD-ZpQ2_0bUTLAQONUqEW-aAaLiNIg9o7LbxnkOuhURJeA?e=ntGRGR

[7] J. P. Suárez, D. F. Pallares Klein, and J. S. Ulloa Mejía, “Script de entrenamiento offline para parametrización del modelo K-means y cálculo de percentiles,” código fuente en Python, Universidad de La Sabana, 2026. :https://github.com/juanitapasu/Challenge-2--Internet-De-Las-Cosas-Informe/blob/main/Codigo_esp/Entrenamiento.py