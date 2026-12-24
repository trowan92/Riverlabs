# Which board do I have?

!!! abstract "Overview"
    Riverlabs loggers have used 16 board designs since 2018. Most look alike at first glance, but a few features tell them apart: the name printed on the board, the battery holder, the sensor connectors and the clock chip. Work through the key below, then check the table and pictures.

!!! note "Where this comes from"
    The table and pictures are taken from the Eagle design files in the Riverlabs development repository, so they show the bare boards. Boards that were built may differ in small ways, such as parts left off. The year is when each design was first saved.

## Quick key

1. **Look at the name printed on the board.**
    - **riverflow.io**: an early board from 2018 or 2019. Go to step 2.
    - **Riverlabs.uk**: a Rio Node v3 or later. Go to step 3.
2. **Early boards (riverflow.io)**
    - Three AA cell holders and **US_SD_v9** printed on the board: **SD logger v9**.
    - Wide board (91 × 69 mm), with headers marked SDCARD, DEBUG, LOAD, BATT and CLOCK: **3.3 V XBee logger v1**.
    - Board wider in the middle than at the ends, with an XBee socket at one end: **Rio Node v1**.
    - XBee socket, with a small tab sticking out of one side: **Rio Node v2**.
    - No XBee socket, an 18650 holder and two long rows of pins for a plug-in processor board: **SD logger v1**.
3. **Is there a 6-way LIDAR connector along one edge, labelled 5V, POW, MODE, SCL, SDA and GND?**
    - **No**, and the switch is labelled **ON (Batt)** and **OFF (ftdi)**: **Rio Node v3 or v3b**.
    - **Yes**: a Rio Node v4 or later. Go to step 4.
4. **Look at the battery holder.**
    - **18650 holder** (one long cell): **Rio Node v4, v4.1, v4.3 or v4.4**. The v4 SAMD is the same family but larger (57 × 70 mm), with a SAMD21 processor.
    - **Two AA holders** and no XBee socket: **Rio Node v4.2 AA**.
    - **One AA holder** marked **BT1**: **Rio Node v4.5**.
    - **Two AA clips** marked **U5** and **U6**: **Rio Node v5.0 or v5.1**. Go to step 5.
5. **Rio Node v5.0 or v5.1?**
    - A **microSD socket** soldered to the board, a white 3-pin **J4** socket for the reset button, and a **BQ25185** charger chip: **Rio Node v5.1**. Recent v5.1 boards also have **rio_node_v5.1** printed under Riverlabs.uk. See [Rio Node v5.1](rio-node-v5-1.md).
    - A 6-pin **SDCARD** header for a plug-in card module instead of a socket: **Rio Node v5.0**.

## All boards

| Board | Year | Size (mm) | Printed name | Battery | Clock | Charger | Radio | Sensor connectors | Processor |
|-------|------|-----------|--------------|---------|-------|---------|-------|-------------------|-----------|
| SD logger v1 | 2018 | 53 × 69 | riverflow.io | 18650 | Plug-in module | None | None | MaxBotix | Plug-in board |
| 3.3 V XBee logger v1 | 2018 | 91 × 69 | Riverflow.io | 18650 | Plug-in module | None | XBee | LIDAR | Plug-in board |
| Rio Node v1 | 2018 | 69 × 69 | riverflow.io | 18650 | DS3231 | MCP73871 | XBee | LIDAR, MaxBotix | Plug-in board |
| Rio Node v2 | 2019 | 58 × 66 | riverflow.io | 18650 | DS3231 | MCP73871 | XBee | LIDAR, MaxBotix | ATmega328P |
| SD logger v9 | 2019 | 53 × 64 | Riverflow.io, US_SD_v9 | 3 × AA | DS3231 | None | None | MaxBotix | ATmega328P |
| Rio Node v3, v3b | 2020 | 51 × 65 | Riverlabs.uk | 18650 | DS3231 | MCP73871 | XBee | MaxBotix | ATmega328P |
| Rio Node v4 | 2021 | 51 × 65 | Riverlabs.uk | 18650 | DS3231 | BQ24074 | XBee or LoRa (RFM95W) | LIDAR, MaxBotix | ATmega328P |
| Rio Node v4 SAMD | 2021 | 57 × 70 | Riverlabs.uk | 18650 | DS3231 | BQ24074 | XBee or LoRa | LIDAR, MaxBotix | ATSAMD21 |
| Rio Node v4.1, v4.3, v4.4 | 2021–2023 | 51 × 65 | Riverlabs.uk | 18650 | DS3231 | BQ24074 | XBee or LoRa | LIDAR, MaxBotix | ATmega328P |
| Rio Node v4.2 AA | 2023 | 51 × 65 | Riverlabs.uk | 2 × AA | DS3231 | None | None | LIDAR, MaxBotix | ATmega328P |
| Rio Node v4.5 | 2023 | 51 × 65 | Riverlabs.uk | 1 × AA | MAX31328 | BQ24074 | XBee or LoRa | LIDAR, MaxBotix | ATmega328P |
| Rio Node v5.0 | 2024 | 51 × 65 | Riverlabs.uk | 1 × AA (clips) | MAX31328 | BQ24074 | XBee or LoRa | LIDAR, MaxBotix | ATmega328P |
| Rio Node v5.1 | 2024 | 51 × 65 | Riverlabs.uk, rio_node_v5.1 | 1 × AA (clips) or POWER socket | MAX31328 | BQ25185 | XBee or LoRa | LIDAR, MaxBotix | ATmega328P |

The clock chip is a quick check between generations. The DS3231 is a wide 16-pin chip that is easy to see. The MAX31328 on v4.5 and later is a very small chip with no visible legs.

!!! warning "Firmware and pin maps"
    The pin assignments changed between boards. Before you upload a sketch, check that its pin definitions in `src/Rio.h` match your board. The current pin map is on the [Rio Node v5.1](rio-node-v5-1.md#firmware) page.

## Pictures

Bare boards, top side, rendered from the design files. They are not shown to the same scale.

<div class="grid cards" markdown>

-   ![Rio Node v5.1](../../assets/images/boards/rio-node-v5-1.jpg){ loading=lazy }

    **Rio Node v5.1** (2024). AA clips U5 and U6, microSD socket J3 on the left edge, reset socket J4 at the bottom left.

-   ![Rio Node v5.0](../../assets/images/boards/rio-node-v5-0.jpg){ loading=lazy }

    **Rio Node v5.0** (2024). AA clips U5 and U6, SDCARD header on the left edge.

-   ![Rio Node v4.5](../../assets/images/boards/rio-node-v4-5.jpg){ loading=lazy }

    **Rio Node v4.5** (2023). One AA holder, BT1.

-   ![Rio Node v4.4](../../assets/images/boards/rio-node-v4-4.jpg){ loading=lazy }

    **Rio Node v4.4** (2023). 18650 holder, SOLAR socket at the top right. Unlike v4 to v4.3, there is no large C17 capacitor beside the power switch.

-   ![Rio Node v4.2 AA](../../assets/images/boards/rio-node-v4-2-aa.jpg){ loading=lazy }

    **Rio Node v4.2 AA** (2023). Two AA holders, no XBee socket, LIDAR connector on the right edge.

-   ![Rio Node v4.3](../../assets/images/boards/rio-node-v4-3.jpg){ loading=lazy }

    **Rio Node v4.3** (2022). 18650 holder, C17 capacitor beside the power switch.

-   ![Rio Node v4.1](../../assets/images/boards/rio-node-v4-1.jpg){ loading=lazy }

    **Rio Node v4.1** (2021). 18650 holder, C17 capacitor beside the power switch. It looks like v4.3; the two differ in their power chips.

-   ![Rio Node v4 SAMD](../../assets/images/boards/rio-node-v4-samd.jpg){ loading=lazy }

    **Rio Node v4 SAMD** (2021). A larger board (57 × 70 mm) with a SAMD21 processor in place of the ATmega328P.

-   ![Rio Node v4](../../assets/images/boards/rio-node-v4.jpg){ loading=lazy }

    **Rio Node v4** (2021). The first board with the LIDAR connector along the bottom and the LoRa radio.

-   ![Rio Node v3b](../../assets/images/boards/rio-node-v3b.jpg){ loading=lazy }

    **Rio Node v3b** (2020). Looks the same as v3. It has a different 5 V boost chip (MCP1640 in place of TPS61240).

-   ![Rio Node v3](../../assets/images/boards/rio-node-v3.jpg){ loading=lazy }

    **Rio Node v3** (2020). The first Riverlabs.uk board. Switch marked ON (Batt) and OFF (ftdi).

-   ![SD logger v9](../../assets/images/boards/sd-v9.jpg){ loading=lazy }

    **SD logger v9** (2019). Three AA holders, US_SD_v9 printed on the board.

-   ![Rio Node v2](../../assets/images/boards/rio-node-v2.jpg){ loading=lazy }

    **Rio Node v2** (2019). XBee socket, tab on one side.

-   ![Rio Node v1](../../assets/images/boards/rio-node-v1.jpg){ loading=lazy }

    **Rio Node v1** (2018). Wider in the middle, with two long rows of pins for a plug-in processor board.

-   ![3.3 V XBee logger v1](../../assets/images/boards/3-3v-xbee-v1.jpg){ loading=lazy }

    **3.3 V XBee logger v1** (2018). Wide board with a row of labelled headers.

-   ![SD logger v1](../../assets/images/boards/sd-v1.jpg){ loading=lazy }

    **SD logger v1** (2018). 18650 holder, with pins for a plug-in processor board and a clock module (GND, VCC, SDA, SCL, SQW).

</div>
