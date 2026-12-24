# Bench Checks

!!! abstract "Overview"
    Two checks that find most hardware faults on a Rio Node v5.1: the voltages at ten test points, and the current the logger draws while it sleeps. You need a multimeter, and for the sleep current a meter or adapter that reads microamps.

## Test points

All ten points are connector pins on the top of the board, so you can reach them with a meter probe without taking the board out of its enclosure. Measure each one against a ground point (**G**). Point at a number to see what it should read.

![Rio Node v5.1 test points](../../assets/images/rio-v51-test-points.jpg){ data-spots="test-points" }

| # | Where | Signal | Expected reading |
|---|-------|--------|------------------|
| 1 | Battery plug, pin 1 (or the + AA clip) | Battery + | 3.0 V (empty) to 4.2 V (full) for a 3.7 V lithium cell |
| 2 | MaxBotix socket, pin 2 | 3.3 V supply | 3.3 V. With the battery below about 3.3 V, it follows just under the battery voltage |
| 3 | LIDAR terminal, 5V | 5 V for the LIDAR | 5.0 V while the LIDAR takes a reading. Between readings, close to the battery voltage if U7 is fitted (see the note below); 0 V if it is not |
| 4 | LIDAR terminal, POW | Sensor power | 0 V between readings; 3.3 V while the sensor is on (about 2 seconds per reading with the MaxBotix firmware) |
| 5 | LIDAR terminal, SCL | I²C clock | 3.3 V when idle |
| 6 | LIDAR terminal, SDA | I²C data | 3.3 V when idle |
| 7 | MaxBotix socket, pin 3 | MaxBotix ground (switched) | Not a ground. Joined to ground only while the sensor is on; between readings it floats, so a meter can show anything |
| 8 | J4, pin 2 | Reset | 3.3 V; 0 V only while a reset button is pressed |
| 9 | FTDI header, RXI pin | Debug serial out | Debug text at 115200 baud. Read it with an FTDI cable and the serial monitor rather than a meter: the firmware turns the serial port off between readings |
| 10 | SOLAR terminal, pin 2 | Solar panel + | The panel voltage (solar boards only). It must be above the battery voltage to charge; near 0 V at night |
| G | Battery plug pin 2, LIDAR GND, J4 pin 1, FTDI GND | Ground | Put the meter's black lead here |

What the readings tell you:

- **Point 2 low or 0 V:** the 3.3 V regulator has no input or is overloaded. Check point 1 and the power switch, then unplug the sensors and radio and measure again.
- **Point 5 or 6 near 0 V between readings:** something is holding the I²C bus low. Unplug the LIDAR and measure again. If the line comes back to 3.3 V, the LIDAR or its wiring is at fault.
- **Point 4 never goes to 3.3 V:** the firmware is not switching the sensor on. Check the serial output (point 9) for errors.
- **Point 8 at 0 V all the time:** the reset button or its lead is shorted, so the processor cannot run.

!!! note "Why the LIDAR's 5 V pin is not 0 V between readings"
    The 5 V converter (IC4, MCP1640D) passes the battery straight through to its output when it is switched off. The 5 V switch U7 (MIC2544) has its enable pin tied to that output, so it stays on and the LIDAR terminal sits close to the battery voltage between readings. The LIDAR itself is kept off by its power-enable pin (point 4).

## Measuring sleep current

The sleep current is the quickest way to tell whether a logger will last in the field. Something that stays awake, such as a radio or the SD card, shows up straight away.

**You need** a meter that reads microamps. A current adapter such as a uCurrent is best. A multimeter on its µA range also works, but its internal resistance (often 100 Ω or more) drops enough voltage to reset the logger when it wakes and draws a few milliamps, so short it while the logger starts (step 3).

1. Switch the logger off. Unplug the FTDI cable and anything else connected to a computer: the FTDI cable can power the board and gives the current a second path.
2. Put the meter in the battery's **negative** lead, between the battery's − and the board's ground. With a battery pack, make a short adapter lead for the battery plug. With an AA cell, slide a thin piece of card between the cell's − end and the − clip, and connect the meter between the cell and the clip.
3. Short the meter's leads with a wire, then switch the logger on. Starting up, writing to the SD card and sending data take milliamps, or hundreds of milliamps with a cellular radio.
4. Wait for start-up to finish and the first reading to be taken, then remove the shorting wire.
5. Read the current between readings.

!!! warning "Use the negative lead with a uCurrent"
    A uCurrent's output negative is joined to its input negative. If it sits in the battery's positive lead and you also connect a grounded oscilloscope or an FTDI cable, the instruments short the battery.

### Expected sleep current

| Board | Asleep | Source |
|-------|--------|--------|
| Rio Node v5.1, measured | 16 µA | Bench measurement on a v5.1 with a 3.7 V AA cell, December 2026. Readings of 11–16 µA were seen |
| Rio Node v5.1 with U7 fitted (LIDAR builds) | About 90 µA, **calculated, not confirmed** | Calculated from the MIC2544 datasheet, which gives 75 µA typical (160 µA at most) for U7 when it is on, at a 5 V input. At battery voltage it may draw less. It is not yet known whether the measured board had U7 fitted |

### If the sleep current is too high

| Sleep current | Likely cause | What to check |
|---------------|--------------|---------------|
| About 330 µA more than expected | The clock's alarm line is stuck low and draws current through its 10 kΩ pull-up | The firmware has not cleared the clock alarm. Check the serial output for clock errors |
| About 2.3 mA | The MaxBotix is still powered | Point 4 should be 0 V between readings |
| About 65 mA | The LIDAR is still powered | Point 4 should be 0 V between readings |
| Several milliamps or more | A radio is not asleep | For an XBee, set pin sleep (SM = 1). See [Common Issues](common-issues.md) |
| About 200 µA, solar boards in weak light | The charger draws from the battery in dim light | A user report on TI's E2E forum, not yet measured on a Rio Node. See the [Battery & Power Guide](../hardware/battery-power-guide.md) |

The sensor currents come from the MaxBotix HRXL-MaxSonar-WR datasheet (2.3 mA at 3.3 V) and the Garmin LIDAR-Lite v3HP manual (65 mA idle at 5 V).
