# N.E.R.D. 1 – HP Watermakers Controller

ESP32-S3 Touch Edition

Developed by CobrAm GmbH – Blue Gold Watermakers.

## Overview

Marine watermaker controller designed for conventional
reverse osmosis systems with independent feed and
high-pressure pumps.

## Hardware

- Waveshare ESP32-S3 Touch LCD 4.3B
- 800 x 480 touch display
- ESP32-S3-WROOM remote sensor node
- RS485 Modbus RTU four-channel relay board
- Internal NVS persistent storage

## Features

- Independent feed pump control
- High-pressure pump control
- High-pressure monitoring
- Permeate flow measurement
- TDS monitoring
- Automatic production by time or volume
- Freshwater flushing
- Operating hours and production counters
- Persistent settings and counters
- Alarm management

Runtime counters, production counters and automatic
production are based on high-pressure pump operation.

## RS485 configuration

- Baud rate: 9600
- Serial configuration: 8N1
- Sensor node Modbus ID: 1
- Relay board Modbus ID: 10

## Relay mapping

| Channel | Function |
|---------|----------|
| 0 | FEED PUMP |
| 1 | H.P. PUMP |
| 2 | FLUSH |
| 3 | TANK/TEST |

## Hardware installation

External 12 V DC relay coils without integrated
suppression must be fitted with a flyback diode.

Recommended diode: 1N4007 for suitable small DC relay coils.

Install directly across the coil terminals:
- Cathode (marked end) to positive
- Anode to negative

This prevents inductive switching interference
from generating false flowmeter pulses.

## Development environment

- Ubuntu
- Arduino IDE 2.3.8
- ESP32 Arduino Core 3.3.7
- ESP32S3 Dev Module
- LVGL 8
- CPU frequency: 240 MHz
- Flash: 16 MB
- Flash mode: DIO 80 MHz
- PSRAM: OPI PSRAM
- Partition: 16M Flash (3MB APP/9.9MB FATFS)

The existing validated library versions must be preserved.

## Companion project

NERD_1_HP_Watermakers_Controller_ESP32_S3_WROOM

## Version

1.0.0 – HP Standard baseline

## Copyright

Copyright (c) 2026 CobrAm GmbH.
All rights reserved for proprietary project code.
Third-party components retain their original licenses.

## Validated library versions

| Library | Version |
|---------|---------|
| ESP32_Display_Panel | 1.0.0 |
| esp-lib-utils | 0.1.2 |
| ESP32_IO_Expander | 1.0.1 |
| LVGL | 8.4.0 |
| Preferences | 3.3.7 |
| esptool | 5.1.0 |

Build successfully verified on December 5, 2026.
