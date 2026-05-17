# Echo Button Thing

A PCB replacement for the Echo Button allowing support for [Home Assistant](https://home-assistant.io) through [ESPHome](https://esphome.io).

## About

The aim of this project was to develop a full PCB replacement for the Amazon Echo Button (pictured below) allowing it to easily be connected and controlled through Home Assistant.

![Amazon Echo Button](docs/echo-button.jpg)

The replacement PCB features an [ESP32 C3 Mini](datasheets/ESP32-C3-MINI-1.pdf) which can be flashed with ESPHome, enabling full control from Home Assistant as well as an [WS2813B](datasheets/WS2813B-V5.pdf) RGB LED to illuminate the button.

This repository contains all KiCad and ESPHome project files in addition to the all supporting files (symbols, 3D models, and datasheets).

**NOTE:** The one major change compared to the original PCB is that the button is no longer battery powered. Instead, it requires constant power through USB-C and will require drilling a hole in the button's housing to make the connector accessible.

### Part Selection

Excluding the ESP32 and the WS2813B, the rest of the parts were selected based on their availability and pricing at [LCSC Electronics](https://lcsc.com) ([JLCPCB](https://jlcpcb.com)'s sister company and parts provider). Feel free to exchange any of the parts referenced in the schematic for what you or your favorite PCB fabricator has on hand. For my prototype boards, I used JLCPCB and their assembly service for the majority of the board/parts. A few parts I soldered myself using a reflow oven.

## Features

- ESP32 (with boot and reset buttons)
- Programmable RGB LED
- Button Detection
- USB-C Powered

## Software Requirements

- [KiCad v8+](https://kicad.org)
- [KiCad JLCPCB Tools](https://github.com/Bouni/kicad-jlcpcb-tools) (if planning on using JLCPCB)

## Schematic

![](docs/schematic.png)

## PCB

![](docs/3d-top-down.png)
![](docs/pcb-all-layers.png)
![](docs/pcb-front.png)
![](docs/pcb-back.png)

## Contributing

Pull requests are welcome. I'm mainly a software developer so any changes or suggestions are appreciated!

### Current TODOs

- [ ] Add a status LED for the ESP32
- [ ] Create a 3D printable enclosure which includes a slot for the USB-C connector

## License

This project is licensed under the [GNU GPL v3.0 License](https://choosealicense.com/licenses/gpl-3.0)
