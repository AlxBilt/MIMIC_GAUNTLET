# MIMIC_GAUNTLET
Programmable Automotive Integration Controller.

The Gauntlet — Acts as the main CAN control center and computer logic board for two opposing automotive system. A working foundation for creating custom automotive CAN interfaces, signal translators, and vehicle integration modules.

Essentially the Gauntlet is a PAIC - Programmable Automotive Integration Controller or "Payk."

A PAIC bridges the electrical, electronic, and communication systems of modern vehicles and custom powertrain applications. Designed to be modular, i.e, the ability to have the breakout boards easily removable. 

# Architecture fundamentally consist of:

Teensy 4.1, the "Mind Stone." 

3x CAN → network communication;

2x MCP4728 → programmable analog outputs;

BMP388 → pressure/barometric input;

ADG728 → 1 to 7 Analog switch;

MAX31856 → thermocouple/EGT;

CM728S → MIMIC custom cruise-control hardware interface;

PCA9306 → I²C voltage-domain/interface capability;

2x FM3520B → MIMIC custom breakout for additional vehicle interface capability;

                 ┌── CAN 1
                 ├── CAN 2
                 ├── CAN 3
                 ├── Analog
                 ├── I²C
                 ├── Pressure
                 ├── Thermocouple
                 ├── Control interfaces
                 └── Plug-in modules
                         │
                         ▼
                    ECHO / OSCAR firmware

## Overview

This repository may contain the official MIMIC GAUNTLET hardware designs that can be used with OSCAR_Punot-de-Partida (open source) firmware or the ECHO (a Fummins proprietary application) firmware. All designs have been made in Kicad 10.

*Additional Documentation such as 48 connector pin-out, how to-s- etc will be uploaded accordingly. 

## License

The designs are release under the [CERN Open Hardware License v2 Strong (CERN-OHL-S)](https://ohwr.org/cern_ohl_s_v2.txt). This license is similar to the GPL, however is designed specifically for hardware design files, including PCB layouts and schematics. As the 'strongly reciprocal' version of the CERN OHL is used, you may use, copy, modify and create variations of these designs freely, provided that any changes or variations are also released under this CERN-OHL-S.

## Where to Buy

Purchase at [H.M.E.](https://hmeenterprise.wixsite.com/mimic-sales) the only authorized dealer.
