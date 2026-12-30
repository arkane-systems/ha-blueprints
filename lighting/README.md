# Lighting blueprints

All of these are automation blueprints, and each automation made from one covers one room.

## Room bright mode

[`room_bright_mode.yaml`](room_bright_mode.yaml)

While a toggle is on, turns off the room's Adaptive Lighting and sets its lights to bright, cool white. When the toggle goes off, Adaptive Lighting is turned back on.

Needs Home Assistant 2026.3 or later, the [Adaptive Lighting](https://github.com/basnijholt/adaptive-lighting) integration, and an `input_boolean` for the room's bright mode.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Farkane-systems%2Fha-blueprints%2Fblob%2Fmaster%2Flighting%2Froom_bright_mode.yaml)

## Adaptive Lighting re-apply on sub-switch re-enable

[`adaptive_lighting_reapply_on_reenable.yaml`](adaptive_lighting_reapply_on_reenable.yaml)

Turning the "adapt brightness" or "adapt color" switch back on does not by itself re-apply Adaptive Lighting. This does it straight away. It does nothing while the room's main Adaptive Lighting switch is off, and never turns lights on.

Needs Home Assistant 2024.10 or later and the [Adaptive Lighting](https://github.com/basnijholt/adaptive-lighting) integration.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Farkane-systems%2Fha-blueprints%2Fblob%2Fmaster%2Flighting%2Fadaptive_lighting_reapply_on_reenable.yaml)

## Room night light

[`room_night_light.yaml`](room_night_light.yaml)

While day mode is off, presence turns on an unlit room at a low brightness. When presence ends, the light is turned off again unless someone has turned it up.

Needs Home Assistant 2024.10 or later, a presence or occupancy sensor, and a day mode `input_boolean` (default: `input_boolean.day_mode`).

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Farkane-systems%2Fha-blueprints%2Fblob%2Fmaster%2Flighting%2Froom_night_light.yaml)
