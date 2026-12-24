# Comprobaciones en el Banco

!!! abstract "Descripción general"
    Dos comprobaciones que encuentran la mayoría de los fallos de hardware de una Rio Node v5.1: las tensiones en diez puntos de prueba y la corriente que consume el registrador mientras está en reposo. Necesita un polímetro y, para el consumo en reposo, un medidor o adaptador que lea microamperios.

## Puntos de prueba

Los diez puntos son pines de conectores de la cara superior de la placa, así que puede llegar a ellos con la punta del polímetro sin sacar la placa de la caja. Mida cada uno respecto a un punto de masa (**G**). Pase el puntero sobre un número para ver qué debería marcar.

![Puntos de prueba de la Rio Node v5.1](../../assets/images/rio-v51-test-points.jpg){ data-spots="test-points" }

| # | Dónde | Señal | Lectura esperada |
|---|-------|-------|------------------|
| 1 | Conector de batería, pin 1 (o el clip AA +) | Batería + | De 3,0 V (vacía) a 4,2 V (llena) para una celda de litio de 3,7 V |
| 2 | Conector MaxBotix, pin 2 | Alimentación de 3,3 V | 3,3 V. Con la batería por debajo de unos 3,3 V, queda justo por debajo de la tensión de la batería |
| 3 | Borne LIDAR, 5V | 5 V para el LIDAR | 5,0 V mientras el LIDAR mide. Entre lecturas, cerca de la tensión de la batería si U7 está montado (vea la nota de abajo); 0 V si no lo está |
| 4 | Borne LIDAR, POW | Alimentación del sensor | 0 V entre lecturas; 3,3 V mientras el sensor está encendido (unos 2 segundos por lectura con el firmware del MaxBotix) |
| 5 | Borne LIDAR, SCL | Reloj I²C | 3,3 V en reposo |
| 6 | Borne LIDAR, SDA | Datos I²C | 3,3 V en reposo |
| 7 | Conector MaxBotix, pin 3 | Masa del MaxBotix (conmutada) | No es una masa. Solo se une a masa mientras el sensor está encendido; entre lecturas queda flotante, así que un polímetro puede marcar cualquier valor |
| 8 | J4, pin 2 | Reset | 3,3 V; 0 V solo mientras se pulsa un botón de reset |
| 9 | Conector FTDI, pin RXI | Salida serie de depuración | Texto de depuración a 115200 baudios. Léalo con un cable FTDI y el monitor serie, no con un polímetro: el firmware apaga el puerto serie entre lecturas |
| 10 | Borne SOLAR, pin 2 | Panel solar + | La tensión del panel (solo placas solares). Debe superar la tensión de la batería para cargar; cerca de 0 V de noche |
| G | Pin 2 del conector de batería, GND del LIDAR, pin 1 de J4, GND del FTDI | Masa | Ponga aquí la punta negra del polímetro |

Qué indican las lecturas:

- **Punto 2 bajo o a 0 V:** el regulador de 3,3 V no tiene entrada o está sobrecargado. Compruebe el punto 1 y el interruptor, desconecte los sensores y la radio y vuelva a medir.
- **Punto 5 o 6 cerca de 0 V entre lecturas:** algo mantiene el bus I²C en nivel bajo. Desconecte el LIDAR y vuelva a medir. Si la línea vuelve a 3,3 V, el fallo está en el LIDAR o en su cableado.
- **El punto 4 nunca llega a 3,3 V:** el firmware no enciende el sensor. Busque errores en la salida serie (punto 9).
- **Punto 8 a 0 V todo el tiempo:** el botón de reset o su cable están en cortocircuito, así que el procesador no puede funcionar.

!!! note "Por qué el pin de 5 V del LIDAR no está a 0 V entre lecturas"
    El convertidor de 5 V (IC4, MCP1640D) deja pasar la batería directamente a su salida cuando está apagado. El interruptor de 5 V U7 (MIC2544) tiene su pin de habilitación unido a esa salida, así que sigue encendido y el borne LIDAR queda cerca de la tensión de la batería entre lecturas. El propio LIDAR se mantiene apagado mediante su pin de habilitación (punto 4).

## Medir el consumo en reposo

El consumo en reposo es la forma más rápida de saber si un registrador durará en el campo. Cualquier cosa que siga despierta, como una radio o la tarjeta SD, aparece enseguida.

**Necesita** un medidor que lea microamperios. Lo mejor es un adaptador de corriente como el uCurrent. Un polímetro en su escala de µA también sirve, pero su resistencia interna (a menudo de 100 Ω o más) provoca una caída de tensión suficiente para reiniciar el registrador cuando despierta y consume unos miliamperios, así que cortocircuítelo mientras el registrador arranca (paso 3).

1. Apague el registrador. Desconecte el cable FTDI y cualquier otra cosa conectada a un ordenador: el cable FTDI puede alimentar la placa y ofrece a la corriente un segundo camino.
2. Ponga el medidor en el cable **negativo** de la batería, entre el − de la batería y la masa de la placa. Con un paquete de baterías, haga un cable adaptador corto para el conector de batería. Con una celda AA, deslice un trozo fino de cartulina entre el extremo − de la celda y el clip −, y conecte el medidor entre la celda y el clip.
3. Una las puntas del medidor con un cable y encienda el registrador. Arrancar, escribir en la tarjeta SD y enviar datos consumen miliamperios, o cientos de miliamperios con una radio celular.
4. Espere a que termine el arranque y se tome la primera lectura, y quite el cable de cortocircuito.
5. Lea la corriente entre lecturas.

!!! warning "Con un uCurrent, use el cable negativo"
    La salida negativa de un uCurrent está unida a su entrada negativa. Si está en el cable positivo de la batería y además conecta un osciloscopio con masa o un cable FTDI, los instrumentos cortocircuitan la batería.

### Consumo en reposo esperado

| Placa | En reposo | Fuente |
|-------|-----------|--------|
| Rio Node v5.1, medida | 16 µA | Medición en banco de una v5.1 con una celda AA de 3,7 V, diciembre de 2026. Se vieron lecturas de 11–16 µA |
| Rio Node v5.1 con U7 montado (placas LIDAR) | Unos 90 µA, **calculado, sin confirmar** | Calculado a partir de la hoja de datos MIC2544, que da 75 µA típicos (160 µA como máximo) para U7 encendido, con 5 V de entrada. Con la tensión de la batería puede consumir menos. Aún no se sabe si la placa medida tenía U7 montado |

### Si el consumo en reposo es demasiado alto

| Consumo en reposo | Causa probable | Qué comprobar |
|-------------------|----------------|---------------|
| Unos 330 µA más de lo esperado | La línea de alarma del reloj se queda en nivel bajo y consume corriente a través de su resistencia de 10 kΩ | El firmware no ha borrado la alarma del reloj. Busque errores del reloj en la salida serie |
| Unos 2,3 mA | El MaxBotix sigue alimentado | El punto 4 debería estar a 0 V entre lecturas |
| Unos 65 mA | El LIDAR sigue alimentado | El punto 4 debería estar a 0 V entre lecturas |
| Varios miliamperios o más | Una radio no está en reposo | Para una XBee, active el reposo por pin (SM = 1). Vea [Problemas Habituales](common-issues.md) |
| Unos 200 µA, placas solares con poca luz | El cargador consume de la batería con luz débil | Un informe de un usuario en el foro E2E de TI, aún no medido en una Rio Node. Vea la [Guía de Batería y Alimentación](../hardware/battery-power-guide.md) |

Las corrientes de los sensores proceden de la hoja de datos del MaxBotix HRXL-MaxSonar-WR (2,3 mA a 3,3 V) y del manual del Garmin LIDAR-Lite v3HP (65 mA en espera a 5 V).
