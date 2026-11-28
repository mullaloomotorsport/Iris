# Iris - User Manual (customer edition)

Iris - CAN Infrared Temperature Sensor. Board v3.1, firmware v5.3.0. November 2026.

Values marked **TBD** are not confirmed yet.

## 1. What Iris is

Iris is a small infrared temperature sensor that you mount at a corner of the car, aimed at a brake disc or a tyre. It measures the surface temperature without touching it and sends the reading 50 times a second to the Sentinel hub over the car's CAN bus.

A full Sentinel installation has eight Iris sensors: one per tyre and one per brake. Each sensor is set to its position once, and it keeps that setting.

| Position | Tyre | Brake |
|---|---|---|
| Front left | `TIRE_FL` | `BRAKE_FL` |
| Front right | `TIRE_FR` | `BRAKE_FR` |
| Rear left | `TIRE_RL` | `BRAKE_RL` |
| Rear right | `TIRE_RR` | `BRAKE_RR` |

The position names are what you type into the sensor. They are fixed in the firmware, spelling included.

Sentinel powers the sensors, shows and logs the temperatures, and passes them on to the Orb pit wall.

Iris has no LED and no buttons. You check it through Sentinel.

## 2. Safety

- Iris v3.1 is a **prototype**. It has no certification of any kind. Use it as an information aid only, never as a safety system.
- Brakes, wheels and exhaust parts get hot enough to burn. Fit, aim and remove sensors only with the car stationary, the ignition off and the brakes cooled down.
- Route the cable away from wheels, steering, suspension and driveshafts through their full travel. Protect it with heat-resistant sleeving near the brakes.
- Keep the car stationary while updating sensor firmware. Sentinel refuses to start an update, and stops a running one, above 5 km/h.
- The v3.1 enclosure opens for development access and is not sealed. Keep it closed on the car. Its temperature, water and vibration limits are **TBD**.
- Iris runs from the 3.3 V supplied by Sentinel. Never connect it to the car's 12 V supply.

## 3. Mounting and aiming

1. Find a bracket position with a clear line of sight to the surface you want to measure. Nothing should block the view: no wheel spokes in front of a tyre sensor, and no brake cooling ducts or hoses.
2. **Tyre sensors:** aim at the tyre tread or sidewall, about 50-100 mm from the tyre. The best distance depends on the sensor's field of view, which is **TBD** for v3.1.
3. **Brake sensors:** aim at the brake disc face, through the wheel spokes if that is the only clear view.
4. Fix the enclosure so it cannot rotate or vibrate loose. Mounting points and fasteners for v3.1 are **TBD**.
5. Keep the sensor lens clean and unobstructed.

Sentinel corrects the readings for the surface's emissivity, separately for brakes and tyres. You do not set anything on the sensor.

Brake sensors run hot. At the 36-hour Collie race the sensor body on the brake positions reached about 120 °C, close to the infrared sensor's own limit. Give brake sensors as much distance and shielding from the disc as the line of sight allows.

## 4. Wiring to the Sentinel CAN bus

Each Iris has a 4-pin M8 bulkhead connector:

| Pin | Signal |
|---|---|
| 1 | 3.3 V supply in (from Sentinel) |
| 2 | GND |
| 3 | CAN_L |
| 4 | CAN_H |
| Shell | GND (shield) |

- All Iris sensors share one CAN bus with Sentinel, at 500 kbit/s.
- The bus needs a 120 Ω terminator at each end. Iris has no terminator; Sentinel has a switchable one. Bus layout and maximum cable lengths are **TBD**.
- The mating cable, its wire colours and its maximum length are **TBD**.

## 5. Setting the position

Every new or cleared sensor must be given its position before it sends anything. Until then it stays silent on the bus, so an unset sensor can never clash with another one.

The position is set once, on the bench, over the sensor's serial console. It survives power cycles and firmware updates. The serial adapter and its wiring are **TBD**: ask Mullaloo Motorsport Engineering for the setup procedure.

On the console (115200 baud, line ending Newline):

| Command | Effect |
|---|---|
| `role <NAME>` | Stores the position, for example `role BRAKE_FL`, and restarts the sensor |
| `info` | Shows the stored position and the firmware version |
| `role clear` | Erases the position; the sensor restarts and goes silent on the bus |

Write the position on the label on the board.

Give each position to only one sensor on the car. Two sensors set to the same position send on the same CAN ID and corrupt each other's readings.

## 6. First power-up checks

1. Power Sentinel with all sensors connected.
2. Each sensor waits up to about 3 seconds before it starts sending, so the eight sensors don't all start at once.
3. On the Sentinel display or web interface, each position should show a temperature close to the surface temperature. On a cold car that is close to ambient.
4. A position showing "---" means Sentinel has heard nothing from that sensor for 1.5 seconds. See section 9.

## 7. Reading values in Sentinel and Orb

- **Sentinel** shows each corner's brake and tyre temperature on its display and web interface, and logs them to its CSV log.
- **Brake range:** with Sentinel v4.10.0 or later, brake readings go to about 580-600 °C, past the infrared sensor's own limit. At the top of that range Sentinel shows MAX (display) or "NNN+" (web): the real value may be higher.
- A sensor that stops sending is shown as "---" after 1.5 seconds and logged as −1.00. A sensor that is alive but cannot read its surface sends a "no valid reading" value instead; Sentinel then holds the last value or shows no temperature. A corner that stops changing is worth checking.
- **Orb** polls Sentinel once a second and shows the brake and tyre temperatures on the pit wall, with warning and critical alarms. When Sentinel has no value for a corner, Orb has none either.

## 8. Updating firmware over CAN

Status: **provisional**. Update over CAN works on both sides but has not yet been validated on hardware.

You need:

- Sentinel firmware v4.6.0 or later.
- Iris firmware v5.1.0 or later already on each sensor. Sensors on older firmware don't answer and show as "no reply"; contact Mullaloo Motorsport Engineering to update them.
- The car stationary.
- The Iris firmware file (`.bin`) supplied by Mullaloo Motorsport Engineering.

Steps:

1. Open the Sentinel web interface and find the **Sensor Node Firmware (CAN)** card.
2. Upload the Iris firmware file. Sentinel checks it before sending anything. Uploads need the same login as Sentinel's own firmware update.
3. Query the sensors. Each one reports its position and firmware version.
4. Update one position, or all of them. "All" updates the sensors one at a time and stops at the first one that fails, so a bad file never reaches a second corner.
5. While a sensor updates, its value shows "---". The sensor restarts into the new firmware and checks itself for up to 60 seconds. If that check fails, or the sensor resets during it, the sensor goes back to its previous firmware on its own.
6. Allow about 70 seconds per sensor, about 9 minutes for all eight.

If an update is interrupted, for example by moving the car or losing power, the sensor keeps its old firmware and is back to normal within 10 seconds. Start the update again.

## 9. Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| One position always "---" | No power, cable fault, or position not set | Check the M8 cable and connector. On the bench, an unset sensor prints `UNPROVISIONED` on its serial console |
| All positions "---" | Bus wiring, termination or supply fault | Check the 120 Ω terminators at both ends of the bus and the 3.3 V supply at the sensors |
| Two positions swap or jump between values | Two sensors set to the same position | Check each sensor with `info` and set it again with `role <NAME>` |
| A position shows no temperature, or stops changing, but is not "---" | The sensor is alive but has no valid reading | Check the lens and the infrared sensor module |
| Readings unexpectedly low | Dirty or damaged lens, wrong aim, or something in the way | Clean the lens, check the aim and the line of sight |
| Values drop out briefly, then return | CAN errors; the sensor recovers on its own | Check connectors, cable and termination |
| All positions "---" together, then all return together | A bus-wide fault | Update every sensor to v5.3.0, which recovers within seconds. Then read node health on Sentinel's node firmware card and send it to Mullaloo Motorsport Engineering |
| Brake reading shows MAX or "NNN+" | The brake is at the top of the extended range | Nothing: this is a reading at the ceiling, not a fault |
| Update shows "no reply" | Sensor firmware older than v5.1.0, or not powered | See section 8 |
| Update reports "ROLLED BACK" | The new firmware failed its self-check; the sensor is back on its previous firmware | Check the sensor's wiring and its infrared sensor, then try again |

## 10. Care

- Keep the lens clean and check it for damage before each event.
- Check that the M8 connectors are fully tightened and the cables are secured and undamaged.
- Keep the v3.1 enclosure closed on the car. The next version will be sealed and potted.
- Cleaning agents, storage conditions and service intervals are **TBD**.

## 11. Specifications

| Parameter | Value |
|---|---|
| Sensor | Melexis MLX90614 infrared thermometer |
| Update rate | 50 Hz |
| Brake range through Sentinel | To about 580-600 °C (Sentinel v4.10.0 or later) |
| Accuracy | **TBD** |
| Interface | CAN 2.0A, 11-bit IDs, 500 kbit/s. Frame layouts: [INTERFACE.md](INTERFACE.md) |
| CAN IDs | Tyres 0x451-0x454, brakes 0x455-0x458, brake raw data 0x4E1-0x4E4 |
| Supply | 3.3 V from Sentinel; current **TBD** |
| Connector | 4-pin M8 bulkhead |
| Indicators | None |
| Board / firmware | v3.1 / v5.3.0 |
| Firmware update | Over CAN from Sentinel v4.6.0 or later (provisional) |
| Environmental limits | **TBD** |

## Contact

Mullaloo Motorsport Engineering: [mullaloomotorsport.com](https://mullaloomotorsport.com), info@mullaloomotorsport.com

Copyright (c) 2026 Pietro Gambarin, Mullaloo Motorsport Engineering. All rights reserved, licence to be confirmed.
