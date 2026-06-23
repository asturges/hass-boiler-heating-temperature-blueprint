# Boiler Heating Temperature (Home Assistant Blueprint)

A Home Assistant automation blueprint that sets the boiler heating temperature based on hot water demand.

## What it does

- Sets the boiler heating setpoint to your **HW temperature** when either the hot water switch or HW input sensor is **on**.
- Reverts the setpoint to your **compensation flow temperature** when **both** are off.
- Re-applies the correct setpoint on **Home Assistant startup** (after a 60-second delay to allow entities to come online).

## Requirements

- A switch entity controlling hot water demand (e.g. immersion heater relay).
- A binary sensor indicating hot water input/demand.
- A `number` entity for the boiler heating temperature setpoint.
- An `input_number` helper holding the desired HW heating temperature.
- A sensor reporting the compensation/heating flow temperature for normal heating mode.

## Installation

1. Copy [`boiler_heating_temperature.yaml`](./boiler_heating_temperature.yaml) into your Home Assistant config folder at:
   ```
   config/blueprints/automation/<your_username>/boiler_heating_temperature.yaml
   ```
2. In Home Assistant, go to **Settings → Automations & Scenes → Blueprints**, and confirm the blueprint appears (or reload blueprints if it doesn't show up).
3. Click **Create Automation** from the blueprint.

Alternatively, if this repository is public, you can import it directly via **Settings → Automations & Scenes → Blueprints → Import Blueprint**, using the raw GitHub URL of `boiler_heating_temperature.yaml`.

## Configuration

| Input | Description |
|---|---|
| `hot_water_switch` | Switch entity that controls hot water demand |
| `hw_input_sensor` | Binary sensor indicating hot water input/demand |
| `boiler_heating_temperature` | Number entity for the boiler heating setpoint |
| `hw_temp` | `input_number` helper holding the HW heating temperature |
| `flow_temp_sensor` | Sensor reporting the compensation/heating flow temperature |

## Notes

- On startup, the automation waits 60 seconds before setting the temperature so that dependent entities have time to become available.
- State-change triggers run immediately with no delay.

## License

MIT — see [LICENSE](./LICENSE).
