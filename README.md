# Clack Reader v4

ESPHome firmware and Home Assistant configuration for monitoring and controlling Clack softener valves.

## Supported hardware

- Clack WS PI / disc valve systems
- Ecosoft LESS systems
- M5Stack Atom S3 Lite
- VL53L0X or VL53L1X TOF salt-level sensor
- Clack water flow meter
- INA3221 power monitoring
- Optional chlorinator relay
- Optional TDS probe

## Installation

1. Copy `esphome/clack.yaml` to an ESPHome device configuration.
2. Copy `esphome/secrets.example.yaml` to `esphome/secrets.yaml` and replace every placeholder. Generate the shared API/OTA key with `openssl rand -base64 32`.
3. Select the language package in `clack.yaml`.
4. Select `.tof1.yaml` or `.tof2.yaml`.
5. Unplug the TOF sensor before changing power if previously experiencing reset loops.
6. Compile and flash through ESPHome.
7. Import the matching dashboard YAML and utility meter configuration from `homeassistant/`.

The external TOF component commit is pinned. When local package changes are published, pin `ref` to the reviewed commit for reproducible deployments, or intentionally track `main`.

## Configuration

- `clack_set_pulse_per_liters` must be greater than zero. The default is 28.60 pulses per liter.
- `clack_capacity_liters` and the capacity/resinclean day values must remain above zero.
- `clack_saltlevel_height_max` must remain above `clack_saltlevel_height_min`.
- Use only one TOF package.
- Enable `.tds.yaml` only when the TDS probe and Dallas temperature sensor are physically connected.
- TDS pins and the Dallas sensor address can be configured with `tds_one_wire_pin`, `tds_adc_pin`, and `tds_temperature_address`.
- US flow and capacity controls are available as GPM, gallons-left, pulses-per-gallon, and gallons-capacity entities.
- `Cycle diagnostics` provides the active state, fault text, and last motor-pulse timestamp.
- Use `Reset cycle fault`, `Reset water meter`, or the existing stop button to recover after a test or fault.
- Configure your own Home Assistant notification service in `homeassistant/clack_en.yaml` or `homeassistant/clack_nl.yaml`.

## Safety behavior

The firmware resets regeneration state and turns off the chlorinator relay after a reboot. Motor-pulse timeouts enter a `Fault` state and stop all cycle scripts. The stop button also stops the chlorinator timer and disables the relay.

Regeneration fault details are exposed as `Cycle error`. The Lovelace files include the cycle state, and the sample Home Assistant automations notify on `Fault`.

## Development

Validate and compile locally:

```bash
python3 -m pip install esphome
esphome compile esphome/clack.yaml
```

GitHub Actions also runs ESPHome compilation for pull requests and pushes.

## Hardware warning

Connect the TOF sensor I2C cable before applying power. Incorrect wiring or a sensor connected after power can cause a boot/reset loop.
