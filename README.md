# ESP32 Keypad Access Control

A password entry system built with an ESP32. The user types a password on a 4x4 keypad and sees it on a 16x2 LCD. The ESP32 sends the password to a web server as JSON over Wi-Fi, and the server checks if it is correct.

This repository has the schematic, the PCB design and photos of the prototype. The firmware was written with ESP-IDF and is not included here.

## Prototype

The prototype was soldered by hand on perfboard, using an ESP32 development board.

| Front | Back |
|---|---|
| ![Front of the prototype](Images/prototype_front.jpg) | ![Wiring on the back](Images/prototype_back.jpg) |

## PCB design

The schematic and PCB were drawn in Altium Designer. The PCB puts the whole circuit on one board, so no development board is needed. The prototype in the photos does not use this PCB.

![3D view of the PCB](PCB/3D_View.jpg)

| Block | Parts |
|---|---|
| Controller | ESP32-WROOM-32D |
| USB | USB Type-C connector, CP2102N USB-to-UART |
| Power | AMS1117 regulator, 3.3 V |
| Programming | Auto reset and auto boot circuit, two push buttons |
| Input | 4x4 keypad |
| Display | 16x2 LCD through a PCF8574 I2C expander |
| Sound | Buzzer |

## Files

- `Schematic/`: schematics in PDF
- `PCB/`: 3D, top and bottom views of the PCB
- `Pcb.pdf`: PCB layout
- `Altium/`: Altium Designer source files
- `Images/`: photos of the prototype
