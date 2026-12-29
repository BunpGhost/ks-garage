# Garage cards

Kiosk Satellite native dashboard cards for a garage view (no code: manifest, license and card templates).

- **Charger bars** (`chargers`): the Jaguar and PHEV chargers as two power bars (0 to 3700 W) with the watts and a power switch for each Shelly.
- **Car** (`car`): a car card with the original art (I-PACE / PHEV), battery bar coloured by charge with the start and limit marks, charge status tag (Pronto / A carregar / Sem ligação), action chips and, for the Jaguar, the charging current slider (6–16 A) and the EVSE switch.

`kind` selects the car: `jag` (I-PACE, sensors `sensor.jag_battery`, `binary_sensor.jag_charging`, …) or `phev` (`sensor.phev_battery_2`, …). No code; needs Kiosk Satellite 2026.12.3 or newer. Art: `assets/ipace.png`, `assets/phev.png`.
