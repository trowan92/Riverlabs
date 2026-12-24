# Rio Node v5.1

!!! abstract "Which board is this?"
    The Rio Node v5.1 is the current Riverlabs logger board (2026). It measures 51.4 × 64.8 mm. Look for a white battery socket, two light green screw terminals (LIDAR and SOLAR), two clips for an AA-size cell and an XBee socket. Older Wari and WMOnode boards are described in [Internal Components](internal-components.md). To tell the boards apart, see [Which board do I have?](board-identification.md).

![Rio Node v5.1, top side, with the main parts colour coded by job](../../assets/images/rio-v51-board-top.jpg){ data-spots="board-top" }<br>
*Top side.*

![Rio Node v5.1, solder side, with the main parts colour coded by job](../../assets/images/rio-v51-board-solder.jpg){ data-spots="board-solder" }<br>
*Solder side, with the board turned over left to right. Both views are rendered from the board's CAD model. For a version with every label printed, see the [labelled board map](../../assets/images/pcb-layout-annotated.jpg).*

## At a glance

| Job | Part on v5.1 | Notes |
|-----|--------------|-------|
| Processor | ATmega328P (U3) with an 8 MHz resonator (Q3) | Programmed with MiniCore; see [Uploading Code](../../programming/uploading-code.md) |
| Clock | MAX31328 (U2), with a CR1220 backup cell (B2) on the back | Its alarm wakes the processor (INT0) |
| Data buffer | M24512 EEPROM, 64 KB | Holds readings until they are written to the SD card |
| Storage | microSD socket | Powered only while the logger writes to it (switched by Q1) |
| Flash | SPI flash (U1) | Powered only when used (switched by Q2) |
| Radio, cellular | Digi XBee 3 Cellular in the XBee socket | Jumper SJ1 sets its supply |
| Radio, LoRa | RFM95W (U4), with its antenna on the U.FL socket J5 | One radio per board: XBee or RFM95W, not both |
| Solar charger | TI BQ25185 (IC1) | Panel on the SOLAR terminal, through Schottky diode D2. Charges at 300 mA to 4.2 V |
| 3.3 V supply | MCP1703 regulator (IC2) | Always on |
| 5 V supply | MCP1640D boost converter (IC4) and MIC2544 switch (U7) | For the LIDAR. The processor turns it on (pin D7) |
| Power switch | SW1, slide switch | Switches the battery, or the FTDI cable's supply |
| Reset | Button S2 on the board, or an external button on J4 | |

## Connectors

| Connector | Type | Pins, in order | Used for |
|-----------|------|----------------|----------|
| **POWER** | White JST PH, 2-pin | 1 battery +, 2 GND | Battery pack, instead of the AA clips |
| **SOLAR** | Green screw terminal, 2-way | 1 GND, 2 solar + | Solar panel |
| **LIDAR** | Green screw terminal, 6-way | 1 5 V (switched), 2 power enable, 3 mode, 4 SCL, 5 SDA, 6 GND | Garmin LIDAR-Lite v3HP |
| **MAXBOTIX1** | Molex KK 2.54 mm, 3-pin | 1 RX (sensor serial out), 2 3.3 V, 3 GND (switched) | MaxBotix MB7389 |
| **J4** | Molex KK 2.54 mm, 3-pin | 1 GND, 2 RESET, 3 LED | Reset button with an LED, in the box wall |
| **J2** | FTDI header, 6-pin | DTR, TX, RX, VCC, GND, GND | Uploading code and the serial monitor (115200 baud) |
| **J5** | U.FL | Antenna | LoRa antenna (RFM95W boards) |

The LIDAR terminal follows the colours of the Garmin harness: red (5 V), orange (power enable), yellow (mode), green (SCL), blue (SDA), black (ground).

The MaxBotix lead joins the sensor's pads 5 (serial out), 6 (V+) and 7 (GND) to pins 1, 2 and 3 of MAXBOTIX1. On this board the sensor runs from 3.3 V, not 5 V.

!!! warning "LIDAR or MaxBotix, never both"
    Each board is built for one distance sensor. The MaxBotix serial line shares the processor's RX pin with the FTDI header, so **unplug the MaxBotix before you upload code**.

## Jumpers

Two solder jumpers are set when the board is built. You should not need to change them.

| Jumper | Setting | Use |
|--------|---------|-----|
| **SJ1**, XBee supply | 2–3: battery voltage | XBee 3 Cellular |
| | 1–2: 3.3 V | Other XBee 3 modules |
| | Open | No XBee fitted |
| **SJ3**, system supply | 1–2: charger output | Boards with a solar panel |
| | 2–3: battery, through diode D4 | Boards without solar |

## How power flows

```mermaid
flowchart LR
    SOL[Solar panel] -->|SOLAR terminal, D2| CHG[BQ25185 charger]
    CHG <--> BAT[Battery: AA clips or POWER]
    CHG -->|LOAD| SJ3{SJ3}
    BAT -->|D4| SJ3
    SJ3 --> SW1[SW1 switch]
    FTDI[FTDI cable 5 V] --> SW1
    SW1 --> LDO[3.3 V regulator, always on]
    SW1 --> BOOST[5 V boost, on when measuring]
    BOOST --> U7[MIC2544] --> LID[LIDAR]
    LDO --> CPU[ATmega328P, clock, EEPROM, SD, MaxBotix, RFM95W]
    BAT -->|SJ1| XB[XBee 3 Cellular]
```

## LEDs

| LED | Colour | Meaning |
|-----|--------|---------|
| D7 | Green | Charger fault. Off in normal use. It lights only if the charger stops for a fault, such as too high an input voltage or an overheated chip (BQ25185 STAT1 output; see the note below) |
| D5 | Red | The battery is charging |
| D3 | Red | Status LED, set by the firmware (pin A2) |
| LED on J4 | Depends on the button | Same firmware signal as D3, through a 150 Ω resistor |

!!! note "The green LED is not a power-good light on v5.1"
    D7 is still on the net named PGOOD from the v5.0 charger, which had a power-good output. On v5.1 that net goes to the BQ25185's STAT1 pin, which goes low only on a fault (BQ25185 datasheet, Table 6-2). So in sunlight a working solar board shows the red LED while charging and no green LED.

## Battery

The board takes one 3.7 V lithium-ion AA-size (14500) cell in its two Keystone 92 clips, or a battery pack on the POWER socket. Use one or the other, not both.

Two resistors set the solar charger. In the v5.1 schematic, R11 (18 kΩ) sets a charge voltage of 4.2 V with a 500 mA input limit, and R12 (1 kΩ) sets a charge current of 300 mA (BQ25185 datasheet, Table 6-1 and the ISET equation). See the [Battery & Power Guide](battery-power-guide.md) for battery types and safety.

!!! danger "Solar boards charge to 4.2 V"
    A 4.2 V charge suits 3.7 V lithium-ion and LiPo cells only. **Do not fit a LiFePO4 cell to a solar board** unless R11 has been changed for LiFePO4 (5.1 kΩ gives 3.65 V). Boards without solar (SJ3 set to 2–3) do not charge the battery.

!!! warning "No battery temperature sensing"
    The charger's temperature input (TS) is tied to a fixed 10 kΩ resistor (R15), so the charger cannot tell how cold the battery is. It will charge in freezing weather, and lithium-ion cells should not be charged below 0 °C. Bear this in mind at cold sites.

The processor reads the battery voltage on its ADC7 pin, through two 4.7 MΩ resistors (R18, R19). This divider draws about 0.4 µA all the time.

## Power use

| State | Current | Source |
|-------|---------|--------|
| Asleep, whole board | 11.3–16 µA | Bench measurement on a v5.1 with a 3.7 V AA cell, December 2026 |
| 5 V switch U7, if fitted | 75 µA typical, 160 µA at most, all the time (calculated, not confirmed) | MIC2544 datasheet, at a 5 V input. It stays on because its enable pin is tied to the 5 V converter's output, which carries the battery voltage between readings |
| MaxBotix MB7389 on | 2.3 mA at 3.3 V | MaxBotix HRXL-MaxSonar-WR datasheet |
| LIDAR-Lite v3HP on | 65 mA idle, 85 mA measuring, at 5 V | Garmin LIDAR-Lite v3HP manual |
| RFM95W sending | 87 mA at +17 dBm | HopeRF RFM95W datasheet |
| XBee 3 Cellular sending | 235 mA average, 550 mA peak (LTE-M) | Digi XBee 3 Cellular datasheet |

The sensor is on for about 2 seconds per reading. Between readings the board should sleep at well under 30 µA. On a LIDAR board with U7 fitted, the datasheet suggests about 90 µA (calculated, not yet measured). A sleep current well above these figures means something is staying awake, such as a radio or the SD card; see [Bench Checks](../troubleshooting/bench-checks.md#measuring-sleep-current).

How long a battery lasts depends mostly on the sensor and on how often the logger sends data. A MaxBotix logger without telemetry uses very little. A LIDAR draws 65 mA or more while it is on, against 2.3 mA for a MaxBotix, and a cellular modem draws hundreds of milliamps for as long as it is connected.

## Firmware

Upload firmware with the MiniCore settings in [Uploading Code](../../programming/uploading-code.md). `wari_v2.1.ino` matches the v5.1 pin map for a MaxBotix logger without telemetry.

!!! warning "Check the pin map"
    The sketches were written for several board generations, and some still use older pin assignments. Before you deploy another sketch on a v5.1, check its pin definitions in `src/Rio.h` against the table below.

| Processor pin | v5.1 signal |
|---------------|-------------|
| D0 (RX) | FTDI TX and MaxBotix serial out |
| D1 (TX) | FTDI RX |
| D2 (INT0) | Clock alarm (wakes the logger) |
| D3 (INT1) | RFM95W DIO0 |
| D4 | RFM95W / XBee reset |
| D5 | Sensor power: MaxBotix ground switch (Q4) and LIDAR power enable |
| D6 | SPI flash chip select |
| D7 | 5 V boost enable |
| D8 | RFM95W DIO1 / XBee DOUT |
| D9 | XBee DIN |
| D10 | SD card chip select |
| A0 | SD card power (Q1) |
| A1 | RFM95W NSS / XBee sleep |
| A2 | Status LED |
| A3 | SPI flash power (Q2) |
| A4, A5 | I2C SDA, SCL |
| ADC7 | Battery voltage |

## In the enclosure

The board fits a Bopla Euromas M 210 enclosure (part 03210000), closed with four M4 × 24 screws. It sits on the four outer posts, turned 90° to the box. The pictures below are rendered from 3D models of a typical build, so your own build may differ in detail.

!!! note "Clear lids are for illustration only"
    The lids in these pictures are drawn clear so that you can see inside. The lids on deployed loggers are not normally see-through.

![LIDAR logger as mounted](../../assets/images/rio-v51-lidar-as-mounted.jpg)<br>
*LIDAR build, as mounted. The LIDAR-Lite v3HP is stuck by its back to the outside of the bottom wall and looks straight down at the water. Its cable enters through an M12 gland in the middle of one end wall and drops away below it. The solar cable uses the gland in the middle of the other end. The antenna and the reset button are in the top wall, and the antenna's knuckle is bent so that the whip lies level.*

![Inside a LIDAR logger](../../assets/images/rio-v51-lidar-inside.jpg)<br>
*Inside, with the lid off. The LIDAR cores go to the green 6-way terminal, the solar pair to the 2-way terminal and the antenna lead to the XBee. The reset button's three wires (GND, RESET and LED) go to J4.*

![MaxBotix logger as mounted](../../assets/images/rio-v51-maxbotix-as-mounted.jpg)<br>
*MaxBotix build, as mounted. The sensor faces down through the lid and plugs into MAXBOTIX1 on a 10 cm lead. The antenna leaves a side wall, and its knuckle is bent so that the whip lies level, away from the sensor.*

For sun shields and cable entries, see [Environmental Considerations](../../installation/environmental-considerations.md).
