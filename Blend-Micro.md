# Description

Arduino micro board (Atmel ATmega32U4) with BLE chip integrated (Nordic nRF8001).

* Operating Voltage: 3.3V
* Input Voltage: 5V (USB), 3.3-12V (VIN)

## I2C

| Pin number    | Function      |
| ------------- | ------------- |
| 2 | SDA |
| 3 | SCL |

## Pins

![](https://static1.squarespace.com/static/5039e08be4b00cf0e8cf88cd/t/53b51493e4b0a7d35c281ecd/1404376217378/?format=300w)

| Pin number    | Function      |
| ------------- | ------------- |
| 0 | Digital I/O or Serial RX |
| 1 | Digital I/O or Serial TX |
| 2 | Digital I/O or I2C SDA |
| 3 | Digital I/O or PWM or I2C SCL |
| 4 | Reserved for nRF8001 Reset (Active Low) |
| 5 | Digital I/O or PWM |
| 6 | Reserved for nRF8001 REQN |
| 7 | Reserved for nRF8001 RDYN (Interrupt) |
| 8 | Digital I/O or Analog Input (A8) |
| 9 | Digital I/O or PWM or Analog Input (A9) |
| 10 | Digital I/O or PWM or Analog Input (A10) |
| 11 | Digital I/O or PWM |
| 12 | Digital I/O or Analog Input (A11) |
| 13 | Digital I/O or PWM, also connected to an LED |
| A0 | Digital I/O or Analog Input |
| A1 | Digital I/O or Analog Input |
| A2 | Digital I/O or Analog Input |
| A3 | Digital I/O or Analog Input |
| A4 | Digital I/O or Analog Input |
| A5 | Digital I/O or Analog Input |
| MOSI | SPI Master-Output-Slave-Input |
| MISO | SPI Master-Input-Slave-Output |
| SCK | SPI Clock |
| SS | SPI Chip Select or Digital I/O

_Note: SPI is enabled by default for nRF8001._
_The SS pin is not utilized by nRF8001 and can be used_
_as Digital I/O or for other SPI device._

## Documentation

http://redbearlab.com/blendmicro/