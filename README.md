# Water tank automation

Home water-tank automation built on ESPHome and Home Assistant. Two NodeMCU (ESP8266) boards watch a rooftop tank and a borewell, and start and stop the pumps on tank level, with hard runtime limits that still work when Wi-Fi or Home Assistant is down.

> **Status:** this has been running at home for about a year and a half, and I've now open-sourced it. The first
> version powered the probes continuously and the common probe corroded quickly. Pulsing the supply (a short read
> every few seconds) fixed that, and I've made a few upgrades since: runtime limits and a cooldown on the pumps,
> pump current and voltage monitoring, and alerts. The code here is the current, working version.

![Home Assistant water dashboard](docs/images/dashboard.jpg)

## What it does

- **Tank level**: five probes (20/40/60/80/100%) are read through BC547 stages. The probe supply is pulsed (100 ms every 5 s) from a GPIO, so the probes sit un-powered most of the time, which cuts electrolytic corrosion.
- **Flow detection**: two more probes tell whether water is flowing from the borewell and through the main motor line.
- **Pump power**: an ADS1115 reads a CT clamp (current) and a ZMPT module (voltage), giving current, voltage and power for the bore motor.
- **Relays**: they press the existing borewell starter's start and stop buttons and switch the water motor.
- **Rules** (Home Assistant automations):
  - Water motor starts when its line shows flow and the tank is below 60%, and stops at 60% or when flow stops.
  - Bore starts at 00:00 and 12:00 when the tank is below 40%, and any time the tank is at 20% or lower.
  - Bore stops at 80%, or when it runs dry (current with no flow).
- **Safety on the ESP itself**: max runtime for the bore and the water motor, and a cooldown after each bore run (all adjustable from Home Assistant, 0 = off). A start inside the cooldown warns and is stopped. These run on the bore ESP, so they work with Wi-Fi down.
- **Alerts**: phone notification when an ESP goes offline, the current sensor drops out, or a limit trips or a stop fails.

## Hardware

- NodeMCU v2 x2: one at the tank, one at the borewell starter.
- ADS1115 ADC, SCT-style CT clamp, ZMPT101B voltage module.
- Relay board (3 channels), BC547 transistors, 10k / 4.7k / 330R resistors, LEDs.
- Raspberry Pi running Home Assistant and ESPHome in Docker.

![Hardware](docs/images/hardware.jpg)

### Tank ESP wiring

| Pin | Function |
|---|---|
| D0 / D2 / D5 / D6 / D7 | Level probes 20 / 40 / 60 / 80 / 100% |
| D3 | Borewell flow probe |
| D4 | Main motor flow probe |
| D1 | Gate for the probe supply (BC547 switching the common probe wire) |

Each probe stage is a BC547 that pulls its ESP input low when water bridges the probe to the common wire, so a `0` on a pin means wet.

![Schematic](docs/images/schematic.svg)

### Bore ESP wiring

ADS1115 on I2C with the CT clamp on A0 and the ZMPT on A2. Relays on D5 / D6 / D7 (bore start, bore stop, water motor).

## Safety note

This is a hobby build. The NodeMCU and the mains relays share one enclosure in my setup, which is not how it should be done. If you copy it, keep mains wiring and low-voltage electronics in separate compartments, fuse the mains side, use properly rated relays and clamps, and have a qualified electrician check anything that touches mains. You are responsible for your own installation.

## Setup

1. `cp esphome/secrets.example.yaml esphome/secrets.yaml` and fill it in.
2. Compile and flash with ESPHome: `esphome run esphome/tank-water-level.yaml` and `esphome run esphome/bore-motor.yaml`.
3. Copy the files in `homeassistant/` into your HA config (`automations.yaml`, `scripts.yaml`, the template sensor and dashboard from `configuration.yaml`, `water-dashboard.yaml`). Replace `notify.mobile_app_YOUR_PHONE` in `scripts.yaml` with your phone's notify service.
4. Entity IDs follow ESPHome's naming (`binary_sensor.tank_water_level_tank_level_20`, ...). Adjust if yours differ.
5. `esphome/tank-debug.yaml` is a bench build that keeps the probes powered and logs raw pin states, supply voltage and reset reason over USB.

Calibrate the voltage and current readings for your own clamp and module. Real parts read off.

## License

MIT
