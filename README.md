ATSAMD21G18A-AU breakout board with a physical layout inspired by the `Arduino MKR Zero`.

![](SAMD21%20breakout.jpg)

# Power supply

Supply power to the 3V3 pin. Or supply power to the 5V pin (or USB) and get free 3V3.

# PlatformIO

`platformio.ini`:
```ini
[env:mzeroUSB]
platform = atmelsam
board = mzeroUSB
```

# Pinout

| Arduino   | SAMD21    | Alternate |
| --:       | --:       | --:       |
| AREF      | PA03      |
| A0        | PA01      | DAC
| A1        | PB08      |
| A2        | PB09      |
| A3        | PA04      |
| A4        | PA05      |
| A5        | PB02      |
| RX        | PA11      | D0
| TX        | PA10      | D1
| ~D2       | PA08      | SDA2
| ~D3       | PA09      | SCL2
| ~D4       | PA14      |
| ~D5       | PA15      |
| D6        | PA20      |
| D7        | PA21      |
| ~D8       | PA06      |
| ~D9       | PA07      |
| ~D10      | PA18      |
| ~D11      | PA16      | SDA3
| ~D12      | PA19      |
| ~D13      | PA17      | SCL3
| SDA       | PA22      |
| SCL       | PA23      |
| MISO      | PA12      |
| MOSI      | PB10      |
| SCK       | PB11      |

# Soldering

Solder every component except U1, J2, J4 and J5. Begin with all the components on the bottom.

Clean the board.

Apply 5V, current limited to 50mA, to the GND and 5V pins. The current should be about 6mA. Measure the voltage on the 3V3 pin. It should be 3.3V. Disconnect the 5V. Connect USB. Both LEDs should light up again.

Solder U1 carefully. Inspect the U1 pins with a microscope for shorts or unsoldered pins. Correct them if needed.

![This SAMD21 needs some work](soldered%20samd21%20with%20problems.jpg)

Clean again. Inspect again.

Measure all adjacent signal pins (on headers J4 and J5) for shorts: XIN21, XOUT32, A0, AREF, GND, 3V3, A1, A2, A3, A4, ~D8, ~D9, ~D2, ~D3, TX, RX, 3V3, GND, MOSI, SCK, MISO, PA13 (U1 pin 22), ~D4, ~D5, ~D11, ~D13, ~D10, ~D12, D6, D7, SDA, SCL, USB- (on D1), USB+ (on D2), GND, 3V3, PB22 (U1 pin 37), PB23 (U1 pin 38), PA27 (U1 pin 39), RST, PA28 (U1 pin 41), GND, VDDCORE (on C21), 3V3, CLK (on J2), DIO (on J2), A5 and PB03 (U1 pin 48). Correct them if needed.

Apply power, current limited to 50mA, to the GND and 5V pins. The current should still be about 6mA.

# Bootloader

Burn a bootloader to make this board behave like an `Arduino M0` that you can program through the USB port. In the Arduino IDE:

1. Choose the board `Arduino M0`.
2. Choose your `Programmer`.
3. Choose `Burn Bootloader`.

![](arduino-burn-bootloader.png)

# Invisible Blink

Connect USB. A new serial port should appear in the device manager.

Open the example Blink sketch and flash it to the MCU. Measure the voltage between GND and ~D13. It should alternate between 0V and 3.3V.

# Done

Done!

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)