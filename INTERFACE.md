# Iris - CAN Interface

Iris firmware v5.3.0, board v3.1. This document gives the CAN IDs and frame layouts an integrator needs to read Iris on a CAN bus.

## Bus

| Parameter | Value |
|---|---|
| Standard | CAN 2.0A, 11-bit standard identifiers |
| Bit rate | 500 kbit/s |
| Higher-layer protocol | None. Iris does not use SAE J1939: no PGNs, source addresses or address claim |
| Termination | 120 Ω at each end of the bus. Iris has no terminator; Sentinel has a switchable one |
| Telemetry rate | One frame per ID every 20 ms (50 Hz) |

## IDs

Each node is set to one of eight positions. The position fixes its IDs.

| Position | Temperature frame | Raw infrared frame |
|---|---|---|
| Tyre front left (`TIRE_FL`) | 0x451 | - |
| Tyre front right (`TIRE_FR`) | 0x452 | - |
| Tyre rear left (`TIRE_RL`) | 0x453 | - |
| Tyre rear right (`TIRE_RR`) | 0x454 | - |
| Brake front left (`BRAKE_FL`) | 0x455 | 0x4E1 |
| Brake front right (`BRAKE_FR`) | 0x456 | 0x4E2 |
| Brake rear left (`BRAKE_RL`) | 0x457 | 0x4E3 |
| Brake rear right (`BRAKE_RR`) | 0x458 | 0x4E4 |

IDs 0x6A0-0x6B7 are reserved for Sentinel-to-Iris service traffic (firmware update and diagnostics). Don't use them for other devices on the same bus.

A node that has not been given a position sends nothing.

## Temperature frame

IDs 0x451-0x458, DLC 4, all positions.

| Byte | Content | Encoding |
|---|---|---|
| 0 | Object temperature, high byte | 16-bit big-endian, °C × 100 |
| 1 | Object temperature, low byte | 0x7FFF = node alive, no valid reading |
| 2 | Status | bits 7:4 node state, bits 3:0 consecutive transmit failures (0-15) |
| 3 | Sequence | rolling counter 0-255, one step per frame sent |

Decode bytes 0-1 as **unsigned** and divide by 100. Readings above 327.67 °C are sent above 0x7FFF, so decoding as signed gives wrong negative values. 0x7FFF itself means no valid reading.

Node state (byte 2, bits 7:4):

| Value | State | Meaning |
|---|---|---|
| 0 | INIT | Just started |
| 1 | HEALTHY | Normal |
| 2 | DEGRADED | The node is seeing CAN transmit errors |
| 3 | CRITICAL | The node is seeing heavy CAN transmit errors |

The temperature is the surface temperature as the sensor reads it, with no emissivity correction. Sentinel applies the correction for brakes and tyres.

## Raw infrared frame

IDs 0x4E1-0x4E4, DLC 4, brake positions only, sent in the same cycle as the temperature frame.

| Bytes | Content | Encoding |
|---|---|---|
| 0-1 | Raw infrared (thermopile) reading | 16-bit big-endian unsigned, 0-32767 |
| 2-3 | Sensor body (ambient) reading | 16-bit big-endian unsigned; ambient in kelvin = value × 0.02 |

Sentinel v4.10.0 and later use this frame to extend the brake reading above the infrared sensor's own object-temperature limit. At 32767 the raw reading is at its ceiling.

## Connector

4-pin M8 bulkhead on the node:

| Pin | Signal |
|---|---|
| 1 | 3.3 V supply in (from Sentinel) |
| 2 | GND |
| 3 | CAN_L |
| 4 | CAN_H |
| Shell | GND (shield) |

Never connect Iris to the car's 12 V supply.

Copyright (c) 2026 Pietro Gambarin, Mullaloo Motorsport Engineering. All rights reserved, licence to be confirmed.
