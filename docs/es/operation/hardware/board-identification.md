# ¿Qué placa tengo?

!!! abstract "Descripción general"
    Los registradores Riverlabs han usado 16 diseños de placa desde 2018. La mayoría se parecen a primera vista, pero unos pocos detalles permiten distinguirlos: el nombre impreso en la placa, el portapilas, los conectores de los sensores y el chip del reloj. Siga la clave de abajo y después compruebe la tabla y las imágenes.

!!! note "De dónde sale esta información"
    La tabla y las imágenes proceden de los archivos de diseño de Eagle del repositorio de desarrollo de Riverlabs, así que muestran las placas sin componentes. Las placas fabricadas pueden diferir en detalles pequeños, como piezas que no se montaron. El año es cuando se guardó por primera vez cada diseño.

## Clave rápida

1. **Mire el nombre impreso en la placa.**
    - **riverflow.io**: una placa antigua de 2018 o 2019. Vaya al paso 2.
    - **Riverlabs.uk**: una Rio Node v3 o posterior. Vaya al paso 3.
2. **Placas antiguas (riverflow.io)**
    - Tres portapilas AA y **US_SD_v9** impreso en la placa: **registrador SD v9**.
    - Placa ancha (91 × 69 mm), con conectores marcados SDCARD, DEBUG, LOAD, BATT y CLOCK: **registrador XBee 3,3 V v1**.
    - Placa más ancha en el centro que en los extremos, con un zócalo XBee en un extremo: **Rio Node v1**.
    - Zócalo XBee y una pequeña pestaña que sobresale por un lado: **Rio Node v2**.
    - Sin zócalo XBee, con portapilas 18650 y dos filas largas de pines para una placa de procesador enchufable: **registrador SD v1**.
3. **¿Hay un conector LIDAR de 6 vías en un borde, marcado 5V, POW, MODE, SCL, SDA y GND?**
    - **No**, y el interruptor está marcado **ON (Batt)** y **OFF (ftdi)**: **Rio Node v3 o v3b**.
    - **Sí**: una Rio Node v4 o posterior. Vaya al paso 4.
4. **Mire el portapilas.**
    - **Portapilas 18650** (una celda larga): **Rio Node v4, v4.1, v4.3 o v4.4**. La v4 SAMD es de la misma familia, pero más grande (57 × 70 mm) y con un procesador SAMD21.
    - **Dos portapilas AA** y sin zócalo XBee: **Rio Node v4.2 AA**.
    - **Un portapilas AA** marcado **BT1**: **Rio Node v4.5**.
    - **Dos clips AA** marcados **U5** y **U6**: **Rio Node v5.0 o v5.1**. Vaya al paso 5.
5. **¿Rio Node v5.0 o v5.1?**
    - Un **zócalo microSD** soldado a la placa, un conector blanco **J4** de 3 pines para el botón de reset y un chip cargador **BQ25185**: **Rio Node v5.1**. Las placas v5.1 recientes también llevan **rio_node_v5.1** impreso bajo Riverlabs.uk. Vea [Rio Node v5.1](rio-node-v5-1.md).
    - Un conector **SDCARD** de 6 pines para un módulo de tarjeta enchufable en lugar de un zócalo: **Rio Node v5.0**.

## Todas las placas

| Placa | Año | Tamaño (mm) | Nombre impreso | Batería | Reloj | Cargador | Radio | Conectores de sensor | Procesador |
|-------|-----|-------------|----------------|---------|-------|----------|-------|----------------------|------------|
| Registrador SD v1 | 2018 | 53 × 69 | riverflow.io | 18650 | Módulo enchufable | Ninguno | Ninguna | MaxBotix | Placa enchufable |
| Registrador XBee 3,3 V v1 | 2018 | 91 × 69 | Riverflow.io | 18650 | Módulo enchufable | Ninguno | XBee | LIDAR | Placa enchufable |
| Rio Node v1 | 2018 | 69 × 69 | riverflow.io | 18650 | DS3231 | MCP73871 | XBee | LIDAR, MaxBotix | Placa enchufable |
| Rio Node v2 | 2019 | 58 × 66 | riverflow.io | 18650 | DS3231 | MCP73871 | XBee | LIDAR, MaxBotix | ATmega328P |
| Registrador SD v9 | 2019 | 53 × 64 | Riverflow.io, US_SD_v9 | 3 × AA | DS3231 | Ninguno | Ninguna | MaxBotix | ATmega328P |
| Rio Node v3, v3b | 2020 | 51 × 65 | Riverlabs.uk | 18650 | DS3231 | MCP73871 | XBee | MaxBotix | ATmega328P |
| Rio Node v4 | 2021 | 51 × 65 | Riverlabs.uk | 18650 | DS3231 | BQ24074 | XBee o LoRa (RFM95W) | LIDAR, MaxBotix | ATmega328P |
| Rio Node v4 SAMD | 2021 | 57 × 70 | Riverlabs.uk | 18650 | DS3231 | BQ24074 | XBee o LoRa | LIDAR, MaxBotix | ATSAMD21 |
| Rio Node v4.1, v4.3, v4.4 | 2021–2023 | 51 × 65 | Riverlabs.uk | 18650 | DS3231 | BQ24074 | XBee o LoRa | LIDAR, MaxBotix | ATmega328P |
| Rio Node v4.2 AA | 2023 | 51 × 65 | Riverlabs.uk | 2 × AA | DS3231 | Ninguno | Ninguna | LIDAR, MaxBotix | ATmega328P |
| Rio Node v4.5 | 2023 | 51 × 65 | Riverlabs.uk | 1 × AA | MAX31328 | BQ24074 | XBee o LoRa | LIDAR, MaxBotix | ATmega328P |
| Rio Node v5.0 | 2024 | 51 × 65 | Riverlabs.uk | 1 × AA (clips) | MAX31328 | BQ24074 | XBee o LoRa | LIDAR, MaxBotix | ATmega328P |
| Rio Node v5.1 | 2024 | 51 × 65 | Riverlabs.uk, rio_node_v5.1 | 1 × AA (clips) o conector POWER | MAX31328 | BQ25185 | XBee o LoRa | LIDAR, MaxBotix | ATmega328P |

El chip del reloj permite distinguir rápidamente las generaciones. El DS3231 es un chip ancho de 16 patas fácil de ver. El MAX31328 de la v4.5 y posteriores es un chip muy pequeño sin patas visibles.

!!! warning "Firmware y mapas de pines"
    La asignación de pines cambió de una placa a otra. Antes de cargar un sketch, compruebe que sus definiciones de pines en `src/Rio.h` coinciden con su placa. El mapa de pines actual está en la página [Rio Node v5.1](rio-node-v5-1.md#firmware).

## Imágenes

Placas sin componentes, cara superior, generadas a partir de los archivos de diseño. No están a la misma escala.

<div class="grid cards" markdown>

-   ![Rio Node v5.1](../../assets/images/boards/rio-node-v5-1.jpg){ loading=lazy }

    **Rio Node v5.1** (2024). Clips AA U5 y U6, zócalo microSD J3 en el borde izquierdo, conector de reset J4 abajo a la izquierda.

-   ![Rio Node v5.0](../../assets/images/boards/rio-node-v5-0.jpg){ loading=lazy }

    **Rio Node v5.0** (2024). Clips AA U5 y U6, conector SDCARD en el borde izquierdo.

-   ![Rio Node v4.5](../../assets/images/boards/rio-node-v4-5.jpg){ loading=lazy }

    **Rio Node v4.5** (2023). Un portapilas AA, BT1.

-   ![Rio Node v4.4](../../assets/images/boards/rio-node-v4-4.jpg){ loading=lazy }

    **Rio Node v4.4** (2023). Portapilas 18650, conector SOLAR arriba a la derecha. A diferencia de la v4 a la v4.3, no tiene el condensador grande C17 junto al interruptor.

-   ![Rio Node v4.2 AA](../../assets/images/boards/rio-node-v4-2-aa.jpg){ loading=lazy }

    **Rio Node v4.2 AA** (2023). Dos portapilas AA, sin zócalo XBee, conector LIDAR en el borde derecho.

-   ![Rio Node v4.3](../../assets/images/boards/rio-node-v4-3.jpg){ loading=lazy }

    **Rio Node v4.3** (2022). Portapilas 18650, condensador C17 junto al interruptor.

-   ![Rio Node v4.1](../../assets/images/boards/rio-node-v4-1.jpg){ loading=lazy }

    **Rio Node v4.1** (2021). Portapilas 18650, condensador C17 junto al interruptor. Se parece a la v4.3; se diferencian en los chips de alimentación.

-   ![Rio Node v4 SAMD](../../assets/images/boards/rio-node-v4-samd.jpg){ loading=lazy }

    **Rio Node v4 SAMD** (2021). Una placa más grande (57 × 70 mm) con un procesador SAMD21 en lugar del ATmega328P.

-   ![Rio Node v4](../../assets/images/boards/rio-node-v4.jpg){ loading=lazy }

    **Rio Node v4** (2021). La primera placa con el conector LIDAR en el borde inferior y la radio LoRa.

-   ![Rio Node v3b](../../assets/images/boards/rio-node-v3b.jpg){ loading=lazy }

    **Rio Node v3b** (2020). Igual que la v3 a la vista. Tiene otro chip elevador de 5 V (MCP1640 en lugar de TPS61240).

-   ![Rio Node v3](../../assets/images/boards/rio-node-v3.jpg){ loading=lazy }

    **Rio Node v3** (2020). La primera placa Riverlabs.uk. Interruptor marcado ON (Batt) y OFF (ftdi).

-   ![Registrador SD v9](../../assets/images/boards/sd-v9.jpg){ loading=lazy }

    **Registrador SD v9** (2019). Tres portapilas AA, US_SD_v9 impreso en la placa.

-   ![Rio Node v2](../../assets/images/boards/rio-node-v2.jpg){ loading=lazy }

    **Rio Node v2** (2019). Zócalo XBee, pestaña en un lado.

-   ![Rio Node v1](../../assets/images/boards/rio-node-v1.jpg){ loading=lazy }

    **Rio Node v1** (2018). Más ancha en el centro, con dos filas largas de pines para una placa de procesador enchufable.

-   ![Registrador XBee 3,3 V v1](../../assets/images/boards/3-3v-xbee-v1.jpg){ loading=lazy }

    **Registrador XBee 3,3 V v1** (2018). Placa ancha con una fila de conectores etiquetados.

-   ![Registrador SD v1](../../assets/images/boards/sd-v1.jpg){ loading=lazy }

    **Registrador SD v1** (2018). Portapilas 18650, con pines para una placa de procesador enchufable y un módulo de reloj (GND, VCC, SDA, SCL, SQW).

</div>
