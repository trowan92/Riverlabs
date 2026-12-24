# Rio Node v5.1

!!! abstract "¿Qué placa es esta?"
    La Rio Node v5.1 es la placa actual de los registradores Riverlabs (2026). Mide 51,4 × 64,8 mm. Se reconoce por un conector de batería blanco, dos bornes de tornillo verde claro (LIDAR y SOLAR), dos clips para una celda de tamaño AA y un zócalo XBee. Las placas anteriores, Wari y WMOnode, se describen en [Componentes Internos](internal-components.md). Para distinguir las placas, vea [¿Qué placa tengo?](board-identification.md).

![Rio Node v5.1, cara superior, con las piezas principales coloreadas según su función](../../assets/images/rio-v51-board-top.jpg){ data-spots="board-top" }<br>
*Cara superior.*

![Rio Node v5.1, cara de soldadura, con las piezas principales coloreadas según su función](../../assets/images/rio-v51-board-solder.jpg){ data-spots="board-solder" }<br>
*Cara de soldadura, con la placa girada de izquierda a derecha. Ambas vistas se generan a partir del modelo CAD de la placa. Para una versión con todas las etiquetas impresas, vea el [mapa etiquetado de la placa](../../assets/images/pcb-layout-annotated.jpg) (en inglés).*

## Resumen

| Función | Pieza en la v5.1 | Notas |
|---------|------------------|-------|
| Procesador | ATmega328P (U3) con un resonador de 8 MHz (Q3) | Se programa con MiniCore; vea [Cargando Código](../../programming/uploading-code.md) |
| Reloj | MAX31328 (U2), con una pila de respaldo CR1220 (B2) en el reverso | Su alarma despierta al procesador (INT0) |
| Memoria intermedia | EEPROM M24512, 64 KB | Guarda las lecturas hasta que se escriben en la tarjeta SD |
| Almacenamiento | Zócalo microSD | Solo recibe alimentación mientras el registrador escribe en ella (conmutada por Q1) |
| Flash | Flash SPI (U1) | Alimentada solo cuando se usa (conmutada por Q2) |
| Radio, celular | Digi XBee 3 Cellular en el zócalo XBee | El puente SJ1 elige su alimentación |
| Radio, LoRa | RFM95W (U4), con su antena en el conector U.FL J5 | Una radio por placa: XBee o RFM95W, no ambas |
| Cargador solar | TI BQ25185 (IC1) | Panel en el borne SOLAR, a través del diodo Schottky D2. Carga a 300 mA hasta 4,2 V |
| Alimentación de 3,3 V | Regulador MCP1703 (IC2) | Siempre encendido |
| Alimentación de 5 V | Convertidor elevador MCP1640D (IC4) e interruptor MIC2544 (U7) | Para el LIDAR. El procesador lo enciende (pin D7) |
| Interruptor | SW1, interruptor deslizante | Conmuta la batería o la alimentación del cable FTDI |
| Reset | Botón S2 en la placa, o un botón externo en J4 | |

## Conectores

| Conector | Tipo | Pines, en orden | Uso |
|----------|------|-----------------|-----|
| **POWER** | JST PH blanco, 2 pines | 1 batería +, 2 GND | Paquete de baterías, en lugar de los clips AA |
| **SOLAR** | Borne de tornillo verde, 2 vías | 1 GND, 2 solar + | Panel solar |
| **LIDAR** | Borne de tornillo verde, 6 vías | 1 5 V (conmutado), 2 habilitación, 3 modo, 4 SCL, 5 SDA, 6 GND | Garmin LIDAR-Lite v3HP |
| **MAXBOTIX1** | Molex KK 2,54 mm, 3 pines | 1 RX (salida serie del sensor), 2 3,3 V, 3 GND (conmutado) | MaxBotix MB7389 |
| **J4** | Molex KK 2,54 mm, 3 pines | 1 GND, 2 RESET, 3 LED | Botón de reset con LED, en la pared de la caja |
| **J2** | Conector FTDI, 6 pines | DTR, TX, RX, VCC, GND, GND | Carga de código y monitor serie (115200 baudios) |
| **J5** | U.FL | Antena | Antena LoRa (placas con RFM95W) |

El borne LIDAR sigue los colores del cableado de Garmin: rojo (5 V), naranja (habilitación), amarillo (modo), verde (SCL), azul (SDA), negro (tierra).

El cable del MaxBotix une los contactos 5 (salida serie), 6 (V+) y 7 (GND) del sensor con los pines 1, 2 y 3 de MAXBOTIX1. En esta placa el sensor funciona a 3,3 V, no a 5 V.

!!! warning "LIDAR o MaxBotix, nunca ambos"
    Cada placa se monta para un solo sensor de distancia. La línea serie del MaxBotix comparte el pin RX del procesador con el conector FTDI, así que **desconecte el MaxBotix antes de cargar código**.

## Puentes

Hay dos puentes de soldadura que se configuran al montar la placa. No debería necesitar cambiarlos.

| Puente | Posición | Uso |
|--------|----------|-----|
| **SJ1**, alimentación XBee | 2–3: tensión de batería | XBee 3 Cellular |
| | 1–2: 3,3 V | Otros módulos XBee 3 |
| | Abierto | Sin XBee |
| **SJ3**, alimentación del sistema | 1–2: salida del cargador | Placas con panel solar |
| | 2–3: batería, a través del diodo D4 | Placas sin solar |

## Cómo circula la energía

```mermaid
flowchart LR
    SOL[Panel solar] -->|Borne SOLAR, D2| CHG[Cargador BQ25185]
    CHG <--> BAT[Batería: clips AA o POWER]
    CHG -->|LOAD| SJ3{SJ3}
    BAT -->|D4| SJ3
    SJ3 --> SW1[Interruptor SW1]
    FTDI[Cable FTDI 5 V] --> SW1
    SW1 --> LDO[Regulador 3,3 V, siempre encendido]
    SW1 --> BOOST[Elevador 5 V, encendido al medir]
    BOOST --> U7[MIC2544] --> LID[LIDAR]
    LDO --> CPU[ATmega328P, reloj, EEPROM, SD, MaxBotix, RFM95W]
    BAT -->|SJ1| XB[XBee 3 Cellular]
```

## LED

| LED | Color | Significado |
|-----|-------|-------------|
| D7 | Verde | Fallo del cargador. Apagado en uso normal. Solo se enciende si el cargador se detiene por un fallo, como una tensión de entrada demasiado alta o el chip sobrecalentado (salida STAT1 del BQ25185; vea la nota de abajo) |
| D5 | Rojo | La batería se está cargando |
| D3 | Rojo | LED de estado, controlado por el firmware (pin A2) |
| LED en J4 | Según el botón | La misma señal que D3, a través de una resistencia de 150 Ω |

!!! note "El LED verde no indica alimentación correcta en la v5.1"
    D7 sigue en la red llamada PGOOD del cargador de la v5.0, que tenía una salida de alimentación correcta. En la v5.1 esa red va al pin STAT1 del BQ25185, que solo pasa a nivel bajo cuando hay un fallo (hoja de datos del BQ25185, tabla 6-2). Por eso, a pleno sol, una placa solar que funciona muestra el LED rojo mientras carga y ningún LED verde.

## Batería

La placa admite una celda de iones de litio de 3,7 V y tamaño AA (14500) en sus dos clips Keystone 92, o un paquete de baterías en el conector POWER. Use una opción u otra, no ambas.

Dos resistencias configuran el cargador solar. En el esquema de la v5.1, R11 (18 kΩ) fija una tensión de carga de 4,2 V con un límite de entrada de 500 mA, y R12 (1 kΩ) fija una corriente de carga de 300 mA (hoja de datos del BQ25185, tabla 6-1 y la ecuación de ISET). Vea la [Guía de Baterías y Alimentación](battery-power-guide.md) para los tipos de batería y la seguridad.

!!! danger "Las placas con solar cargan hasta 4,2 V"
    Una carga de 4,2 V solo es adecuada para celdas de iones de litio y LiPo de 3,7 V. **No coloque una celda LiFePO4 en una placa con solar** salvo que se haya cambiado R11 para LiFePO4 (5,1 kΩ da 3,65 V). Las placas sin solar (SJ3 en 2–3) no cargan la batería.

!!! warning "Sin medición de temperatura de la batería"
    La entrada de temperatura del cargador (TS) está conectada a una resistencia fija de 10 kΩ (R15), así que el cargador no sabe lo fría que está la batería. Cargará con heladas, y las celdas de iones de litio no deben cargarse por debajo de 0 °C. Téngalo en cuenta en lugares fríos.

El procesador lee la tensión de la batería en su pin ADC7, a través de dos resistencias de 4,7 MΩ (R18, R19). Este divisor consume unos 0,4 µA de forma continua.

## Consumo

| Estado | Corriente | Fuente |
|--------|-----------|--------|
| En reposo, toda la placa | 11,3–16 µA | Medición en banco de una v5.1 con una celda AA de 3,7 V, diciembre de 2026 |
| Interruptor de 5 V U7, si está montado | 75 µA típico, 160 µA como máximo, todo el tiempo (calculado, sin confirmar) | Hoja de datos MIC2544, con 5 V de entrada. Sigue encendido porque su pin de habilitación está unido a la salida del convertidor de 5 V, que lleva la tensión de la batería entre lecturas |
| MaxBotix MB7389 encendido | 2,3 mA a 3,3 V | Hoja de datos MaxBotix HRXL-MaxSonar-WR |
| LIDAR-Lite v3HP encendido | 65 mA en espera, 85 mA midiendo, a 5 V | Manual del Garmin LIDAR-Lite v3HP |
| RFM95W transmitiendo | 87 mA a +17 dBm | Hoja de datos HopeRF RFM95W |
| XBee 3 Cellular transmitiendo | 235 mA de media, 550 mA de pico (LTE-M) | Hoja de datos Digi XBee 3 Cellular |

El sensor está encendido unos 2 segundos por lectura. Entre lecturas, la placa debería consumir bastante menos de 30 µA. En una placa LIDAR con U7 montado, la hoja de datos indica unos 90 µA (calculado, aún sin medir). Un consumo en reposo muy por encima de estas cifras indica que algo sigue despierto, como una radio o la tarjeta SD; vea [Comprobaciones en el Banco](../troubleshooting/bench-checks.md#medir-el-consumo-en-reposo).

La duración de la batería depende sobre todo del sensor y de la frecuencia con que el registrador envía datos. Un registrador con MaxBotix y sin telemetría consume muy poco. Un LIDAR consume 65 mA o más mientras está encendido, frente a 2,3 mA de un MaxBotix, y un módem celular consume cientos de miliamperios mientras está conectado.

## Firmware

Cargue el firmware con la configuración de MiniCore de [Cargando Código](../../programming/uploading-code.md). `wari_v2.1.ino` coincide con el mapa de pines de la v5.1 para un registrador con MaxBotix y sin telemetría.

!!! warning "Compruebe el mapa de pines"
    Los sketches se escribieron para varias generaciones de placas, y algunos usan todavía asignaciones de pines antiguas. Antes de instalar otro sketch en una v5.1, compare sus definiciones de pines en `src/Rio.h` con la tabla siguiente.

| Pin del procesador | Señal en la v5.1 |
|--------------------|------------------|
| D0 (RX) | TX del FTDI y salida serie del MaxBotix |
| D1 (TX) | RX del FTDI |
| D2 (INT0) | Alarma del reloj (despierta al registrador) |
| D3 (INT1) | DIO0 del RFM95W |
| D4 | Reset del RFM95W / XBee |
| D5 | Alimentación del sensor: conmutador de tierra del MaxBotix (Q4) y habilitación del LIDAR |
| D6 | Selección de chip de la flash SPI |
| D7 | Habilitación del elevador de 5 V |
| D8 | DIO1 del RFM95W / DOUT del XBee |
| D9 | DIN del XBee |
| D10 | Selección de chip de la tarjeta SD |
| A0 | Alimentación de la tarjeta SD (Q1) |
| A1 | NSS del RFM95W / reposo del XBee |
| A2 | LED de estado |
| A3 | Alimentación de la flash SPI (Q2) |
| A4, A5 | I2C SDA, SCL |
| ADC7 | Tensión de la batería |

## En la caja

La placa cabe en una caja Bopla Euromas M 210 (referencia 03210000), cerrada con cuatro tornillos M4 × 24. Se apoya en los cuatro soportes exteriores, girada 90° respecto a la caja. Las imágenes siguientes se generan a partir de modelos 3D de un montaje típico, así que el suyo puede diferir en los detalles.

!!! note "Las tapas transparentes son solo ilustrativas"
    Las tapas de estas imágenes se dibujan transparentes para que se vea el interior. Las tapas de los registradores instalados no suelen ser transparentes.

![Registrador LIDAR instalado](../../assets/images/rio-v51-lidar-as-mounted.jpg)<br>
*Montaje LIDAR, instalado. El LIDAR-Lite v3HP va pegado por su parte trasera al exterior de la pared inferior y mira directamente hacia el agua. Su cable entra por un prensaestopas M12 en el centro de una pared lateral corta y cae por debajo de él. El cable solar usa el prensaestopas del centro de la otra pared corta. La antena y el botón de reset están en la pared superior, y la articulación de la antena está doblada para que la varilla quede horizontal.*

![Interior de un registrador LIDAR](../../assets/images/rio-v51-lidar-inside.jpg)<br>
*Interior, sin tapa. Los hilos del LIDAR van al borne verde de 6 vías, el par solar al borne de 2 vías y el cable de la antena al XBee. Los tres hilos del botón de reset (GND, RESET y LED) van a J4.*

![Registrador MaxBotix instalado](../../assets/images/rio-v51-maxbotix-as-mounted.jpg)<br>
*Montaje MaxBotix, instalado. El sensor mira hacia abajo a través de la tapa y se conecta a MAXBOTIX1 con un cable de 10 cm. La antena sale por una pared lateral, y su articulación está doblada para que la varilla quede horizontal, lejos del sensor.*

Para protectores solares y entradas de cables, vea [Consideraciones Ambientales](../../installation/environmental-considerations.md).
