# Custom ESP32-WROOM-32 Development Board

A custom ESP32-based development board designed using **KiCad**, integrating USB-C power input, USB-to-UART communication, voltage regulation, GPIO breakout headers, and programming controls.

## Project Overview

The goal of this project is to design a custom ESP32 development board similar to a commercial ESP32 DevKit, with our own schematic and PCB layout.

## Hardware Components

| Component      | Purpose                                |
| -------------- | -------------------------------------- |
| ESP32-WROOM-32 | Main microcontroller module            |
| CP2102N        | USB-to-UART communication              |
| AMS1117-3.3V   | 3.3V voltage regulation                |
| USB Type-C     | Power input and USB interface          |
| BOOT Button    | ESP32 programming mode                 |
| RESET Button   | Restart the ESP32                      |
| LEDs           | Power and status indication            |
| GPIO Headers   | External sensor and module connections |

## Design Software

- KiCad – Schematic and PCB design
- Git – Version control
- GitHub – Project hosting

## Project Structure

```text
Custom-ESP32-Development-Board/
│
├── ESP32_Custom_DevBoard.kicad_pro
├── ESP32_Custom_DevBoard.kicad_sch
├── ESP32_Custom_DevBoard.kicad_pcb
│
├── Gerber/
│   ├── Copper layers
│   ├── Solder mask layers
│   ├── Silkscreen layers
│   ├── Board outline
│   └── Drill files
│
├── README.md
└── .gitignore
```

## Features

- Custom ESP32-WROOM-32 development board
- USB Type-C power connection
- USB-to-serial programming interface
- 3.3V voltage regulator
- Dedicated BOOT and RESET buttons
- GPIO breakout headers
- Power and status LEDs
- Custom PCB layout

## Manufacturing

Gerber and Excellon drill files can be generated from KiCad for PCB fabrication.

## Project Status

- [x] Schematic design
- [x] Component footprint assignment
- [x] Electrical Rules Check (ERC) – 0 errors, 0 warnings
- [x] PCB layout
- [x] Design Rules Check (DRC) – 0 errors, 0 warninga

## Author

**Janarthanan JS**

Custom Embedded Systems and PCB Design Project.
