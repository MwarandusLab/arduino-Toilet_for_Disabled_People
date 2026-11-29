# Toilet for Disabled People (Arduino)

An Arduino sketch for an **RFID-controlled accessible toilet** — a tagged user is recognised, and a stepper-driven mechanism actuates with buzzer and LED feedback.

---

## What it does

Waits for an RFID card (RC522). On a valid tag it drives a 4-wire stepper motor (door/flush mechanism) and gives status with a buzzer and red/green LEDs, with prompts on an I2C LCD.

## Tech stack

| | |
|---|---|
| MCU | Arduino |
| RFID | RC522 (`RFID` library, SPI) |
| Actuation | 4-wire stepper (pins 4–7) |
| Feedback | Buzzer, red/green LEDs, I2C LCD |

## Project structure

```
Toilet_for_Disabled_People.ino   RFID auth → stepper actuation + buzzer/LED/LCD feedback
```

## Getting started

1. Open in Arduino IDE; install the `RFID` and `LiquidCrystal_I2C` libraries.
2. Wire the RC522 (SPI), stepper on pins 4–7, buzzer and LEDs.
3. Enrol tag IDs, upload, and present a card.

---

© MwarandusLab. All rights reserved.
