# embinotec-esphome-ir_blaster

[![CI](https://github.com/embinotec/embinotec-esphome-ir_blaster/actions/workflows/ci.yml/badge.svg)](https://github.com/embinotec/embinotec-esphome-ir_blaster/actions/workflows/ci.yml)
[![Made for ESPHome](https://img.shields.io/badge/Made%20for-ESPHome-blue?logo=esphome)](https://esphome.io/guides/made_for_esphome/)
[![ESPHome Version](https://img.shields.io/badge/ESPHome-%E2%89%A52026.8.0-green)](https://esphome.io/changelog/)
[![License](https://img.shields.io/github/license/embinotec/embinotec-esphome-ir_blaster)](LICENSE.md)
[![GitHub Pages](https://img.shields.io/website?url=https%3A%2F%2Fembinotec.github.io%2Fembinotec-esphome-ir_blaster%2F&label=GitHub%20Pages&up_message=online&down_message=offline)](https://embinotec.github.io/embinotec-esphome-ir_blaster/)

![Made for ESPHome](https://esphome.io/images/made-for-esphome-black-on-white.svg)

embinotec ir blaster is the missing link between old infrared devices and modern smart home.
The blaster decodes all kind of ir singals and protocols based on 38 kHz.
With 5 high power IR LEDs the blaster sends strong singals in a 180 degrees sphere to reach every receiver in the room.
By using the interal SHT40 temperature and humitidy sensor you could easily automate your rooms climate.
A status LED indicates the devies health status.

![ir-blaster](./assets/images/Marketing_008.png)

![ir-blaster-callouts](./assets/images/ir_blaster-Callouts.png)

| callout | Beschreibung |
|---|---|
| A | ir-blaster |
| B | USB-C connector |
| C | LED Indicator |
| D | Temperatur- und Feuchtigkeitssensor |

Hardware is avaialbe at [embinotec shop](https://www.embinotec.de/produkte/ir-blaster)

## Install

### esphome device

Besides the preconfigure device setup in section `Fallback wifi` you have two possibilities to setup your device in your own esphome instance.

1. Copy the tododisplay.yaml into your ´esphome/config/´ folder. OR
2. Setup a new device in your esphome builder and import the tododisplay.yaml as configuration. OR
3. Add a new plain ESP32s3 generic device in esphome build and add `dashboard_import: https://github.com/embinotec/embinotec-esphome-ir_blaster/blob/master/embinotec-esphome-ir_blaster.yaml`

### Fallback wifi

Display will be deliverted preconfigured. Scan your wifi area for a device called todo_display. Connect to the wifi with password `embinotec`. Set your wifi credentials in the captive portal.

### Setting up the template in HomeAssistant

- Use the folloging encryption key `LYUHjGeXYpZ4oLd0ojovX1Qpmt+6K8a92LrnaHzEdQ8=`

- ATTENTION: Make sure that esphome device is able to be able to change the list. 
