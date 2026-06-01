# Distance Measurement System

An ultrasonic distance measurement system built on an Arduino UNO R4 WiFi for the
ELE2003M Mechatronics Systems assessment. It measures the distance to an object
without contact and displays the result on an I2C LCD.

## How it works

The Arduino sends a short trigger pulse to an HC-SR04 ultrasonic sensor, which emits
a 40 kHz burst and holds its echo pin high for the round-trip travel time of the
sound. The Arduino measures that time and converts it to a distance:

`distance (cm) = echo time (microseconds) / 58`

The measured distance is shown on a 16x2 I2C LCD.

## Hardware

- Arduino UNO R4 WiFi (Renesas RA4M1)
- HC-SR04 ultrasonic sensor
- I2C 1602 LCD (address 0x27)

## Wiring

| HC-SR04 > Board |
| VCC     > 5V    |
| Trig    > D3    |
| Echo    > D2    |
| GND     > GND   |

| LCD  > Board |
| VCC  > 5V    |
| GND  > GND   |
| SDA  > A4    |
| SCL  > A5    |

The UNO R4 is a 5V board, so the HC-SR04 Echo pin connects straight to a digital
input with no voltage divider.

## Library

- LiquidCrystal I2C by Frank de Brabander

`Wire` is part of the Arduino core and the HC-SR04 needs no library.

## Notes

- The LiquidCrystal_I2C library reports an AVR-versus-Renesas architecture warning
  at compile time. It compiles and runs correctly on the UNO R4.
- If the LCD stays blank, adjust the contrast pot on the backpack, and check the
  address is 0x27 rather than 0x3F.
