# Iris - Changelog

Changes that matter to users of Iris, newest first.

## Firmware v5.3.0 (November 2026)

Paired with Sentinel v4.9.0 / v4.10.0. Built; waiting for its bench test.

- **Faster recovery from bus faults.** At the 36-hour Collie race, a bus-wide fault could leave every node quiet for minutes. From v5.3.0 each node recovers on its own within seconds, and keeps retrying for as long as it takes.
- **Node health readable from Sentinel.** Each node keeps a record of its starts, bus faults, recoveries and peak temperature, including how its previous run ended. Sentinel reads it over CAN, so problems at an event can be traced afterwards.
- **Extended brake range.** With Sentinel v4.10.0, brake readings now go to about 580-600 °C, past the infrared sensor's own limit, calibrated from race data.
- There is no v5.2.0.

## Firmware v5.1.0 (October 2026)

- Firmware update over the CAN bus from the Sentinel web interface, with a checked image, a self-test and automatic rollback (provisional: not yet validated on hardware).
- The position is set once over the serial console and stored on the node. It survives updates and re-flashing.
- Ran on all eight positions at the 36-hour Collie race (November 2026).

## Firmware v5.0 (June-July 2026)

- One firmware for all eight positions.
- Raw infrared frame sent by brake positions only.

## Board v3.1 (2026)

- New circuit board with the programming connector built into the board edge.
- 4-pin M8 bulkhead connector in place of the earlier pigtail cable.
- Prototype enclosure that opens for development access. The next version will be sealed and potted, and is planned as the last before release.

## Firmware v4 (March-May 2026)

- 50 readings a second, with automatic recovery from CAN and sensor faults.
- Raw infrared frame added for the brakes.
