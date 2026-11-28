# Iris - CAN Infrared Temperature Sensor

Iris is a small infrared temperature sensor node for motorsport. One Iris sits at each corner of the car, aimed at a brake disc or a tyre, measures its surface temperature without contact, and reports it 50 times a second on the car's CAN bus. A full installation uses eight: one per tyre and one per brake.

Iris is part of the Mullaloo Motorsport Engineering (MME) in-car system. It feeds the **Sentinel** in-car hub, which powers the nodes, shows and logs the temperatures, and passes them to the **Orb** pit wall.

![Iris v3.1 in its prototype enclosure](photos/iris_v3.1_enclosure.jpg)

## Headline specification

| Parameter | Value |
|---|---|
| Sensor | Melexis MLX90614 infrared thermometer (non-contact) |
| Update rate | 50 Hz per node |
| Interface | CAN 2.0A, 11-bit standard IDs, 500 kbit/s. No higher-layer protocol (not J1939) |
| CAN IDs | Tyres 0x451-0x454, brakes 0x455-0x458, brake raw infrared data 0x4E1-0x4E4 |
| Brake range through Sentinel | To about 580-600 °C (Sentinel v4.10.0 and later) |
| Supply | 3.3 V from Sentinel over the sensor cable |
| Connector | 4-pin M8 bulkhead: 3.3 V, GND, CAN_L, CAN_H |
| Indicators | None, by design |
| Positions | One firmware for all eight positions; the position is set once and stored on the node. An unset node stays silent on the bus |
| Diagnostics | Status byte and rolling sequence number in every frame; node health counters readable over CAN by Sentinel |
| Firmware update | Over the CAN bus from the Sentinel web interface, with automatic rollback (provisional, not yet validated on hardware) |

Accuracy, current draw and environmental ratings are still to be confirmed and are not published yet.

The CAN frame layouts are in [INTERFACE.md](INTERFACE.md), so any device on the bus that knows the ID map can read Iris.

## Photos

| | |
|---|---|
| ![Iris v3.1 assembly, side view](photos/iris_v3.1_assembly_side.jpg) | ![Iris v3.1 board, label side, next to the infrared sensor module](photos/iris_v3.1_label_side.jpg) |
| Board, M8 connector and infrared sensor module, assembled | Label side of the v3.1 board, next to the infrared sensor module |
| ![Iris v3.1 board, component side, next to the infrared sensor module](photos/iris_v3.1_component_side.jpg) | |
| Component side of the v3.1 board: ESP32-C3 and CAN transceiver | |

## Inside Iris

```mermaid
flowchart LR
    subgraph Iris["Iris node"]
        IR[Infrared thermometer<br/>Melexis MLX90614] -->|I2C| MCU[MCU<br/>Espressif ESP32-C3<br/>built-in TWAI CAN controller]
        MCU -->|TWAI| XCVR[CAN transceiver<br/>TI TCAN3413]
        XCVR --> ESD[CAN ESD protection<br/>TI ESD2CAN24]
    end
    ESD -->|"CAN bus, 500 kbit/s<br/>M8 4-pin cable"| HUB[Sentinel hub<br/>MCU]
    HUB -.->|3.3 V supply| Iris
```

A reading travels from left to right. The MLX90614 measures the surface temperature and the ESP32-C3 reads it over I2C. The ESP32-C3's built-in CAN controller (TWAI) frames it, and the CAN transceiver puts it on the bus. Sentinel's MCU receives it at the other end of the cable. Sentinel also supplies the node's 3.3 V over the same cable, so the node needs no regulator. There is no LED and no CAN terminator on the node.

## Status

**Prototype, board v3.1.** The v3.1 enclosure opens for development access. The next version will be sealed and potted in thermally insulating epoxy resin, and is planned as the last before release.

Field-tested on all eight positions at the 36-hour Collie endurance race (November 2026). The lessons from that race are in firmware v5.3.0: see the [changelog](CHANGELOG.md).

## How Iris fits in

```mermaid
flowchart LR
    T[4 x Iris<br/>tyres] -->|CAN 500 kbit/s| S[Sentinel<br/>in-car hub]
    B[4 x Iris<br/>brakes] -->|CAN 500 kbit/s| S
    S -->|Wi-Fi| O[Orb<br/>pit wall]
```

## Documentation

| Document | Contents |
|---|---|
| [User manual](USER_MANUAL.md) | Mounting, wiring, setting the position, reading values, firmware updates, troubleshooting |
| [CAN interface](INTERFACE.md) | CAN IDs and frame layouts, for integrators |
| [Changelog](CHANGELOG.md) | Firmware and board changes |

## Engineering repository

This is a public showcase. The engineering repository (design files, firmware source and test data) is private, and is available to investors and partners under NDA. Ask through the contact below.

## Contact

Mullaloo Motorsport Engineering: [mullaloomotorsport.com](https://mullaloomotorsport.com), info@mullaloomotorsport.com

## Licence

Copyright (c) 2026 Pietro Gambarin, Mullaloo Motorsport Engineering. All rights reserved, licence to be confirmed.

Earlier revisions of Iris documentation and hardware files that were published under CERN-OHL-S-2.0 or CC BY 4.0 stay under those licences.

This repository is published automatically from the private engineering repository on each release. Please don't open pull requests here: use the contact above.
