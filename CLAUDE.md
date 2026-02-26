# CLAUDE.md — UltimateSensor Codebase Guide

## Project Overview

UltimateSensor is an **ESP32-based IoT environmental and motion sensor device** built with [ESPHome](https://esphome.io/). It integrates seamlessly with Home Assistant and operates entirely locally — no cloud connectivity required. The device supports both WiFi and Ethernet (PoE) connectivity, and comes in two sensor configurations: Basic (no particulate matter sensor) and Complete (includes PM sensor).

**Current version:** Software v1.1 | Hardware V1

---

## Repository Structure

```
ultimatesensor/
├── README.md                                      # Product overview and setup guide
├── CLAUDE.md                                      # This file
├── images/
│   └── ultimatesensor-inaction-shop.png           # Product image
└── ultimatesensor-v1/                             # Version 1 configurations and firmware
    ├── bin/                                        # Pre-compiled firmware binaries (.bin)
    │   ├── ultimatesensor-wifi-basic-softwarev1.1.bin
    │   ├── ultimatesensor-wifi-complete-softwarev1.1.bin
    │   ├── ultimatesensor-ethernet-basic-softwarev1.1.bin
    │   └── ultimatesensor-ethernet-complete-softwarev1.1.bin
    ├── ultimatesensor-wifi-basic.yaml              # WiFi, no PM sensor
    ├── ultimatesensor-wifi-complete.yaml           # WiFi, with PM sensor
    ├── ultimatesensor-ethernet-basic.yaml          # Ethernet/PoE, no PM sensor
    └── ultimatesensor-ethernet-complete.yaml       # Ethernet/PoE, with PM sensor
```

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Microcontroller | ESP32 (esp32dev board) |
| Firmware framework | ESPHome |
| Configuration language | YAML |
| Inline logic | C++ lambdas (embedded in YAML) |
| Communication protocol | Home Assistant native API |
| OTA updates | ESPHome OTA |
| Web interface | ESPHome built-in web server (port 80) |
| Version control | Git |

There are **no separate source files** — all logic is embedded as inline C++ lambdas inside the YAML configuration files.

---

## Configuration Variants

Four YAML files cover the matrix of connectivity × sensor capability:

| File | Connectivity | PM Sensor | Hardware Version |
|------|-------------|-----------|-----------------|
| `ultimatesensor-wifi-basic.yaml` | WiFi | No | V1-Basic |
| `ultimatesensor-wifi-complete.yaml` | WiFi | Yes | V1-Complete |
| `ultimatesensor-ethernet-basic.yaml` | Ethernet/PoE | No | V1-Basic |
| `ultimatesensor-ethernet-complete.yaml` | Ethernet/PoE | Yes | V1-Complete |

All four files are structurally identical except for:
1. The `ethernet:` vs `wifi:` configuration block
2. Presence/absence of the SPS30 particulate matter sensor block
3. The `substitutions` section values (`ultimatesensor_hardware_version`, `ultimatesensor_connection_type`)
4. The `dashboard_import.package_import_url` pointing to the correct file

**When adding a feature, it must be replicated across all four YAML files** unless it is explicitly connectivity- or PM-sensor-specific.

---

## Hardware Components and GPIO Map

### Connectivity

**WiFi variant:**
```yaml
wifi:
  ap:                   # Fallback hotspot if WiFi fails
    ssid: ultimatesensor
    password: ultimatesensor
captive_portal:         # Captive portal for initial setup
```

**Ethernet variant:**
```yaml
ethernet:
  type: LAN8720
  mdc_pin: GPIO23
  mdio_pin: GPIO18
  clk_mode: GPIO17_OUT
  phy_addr: 1
  power_pin: GPIO16
```

### GPIO Pin Assignment

| GPIO | Function | Notes |
|------|----------|-------|
| GPIO02 | UART RX (LD2450 mmWave) | Input, pullup |
| GPIO04 | I2C SCL | All I2C sensors share this bus |
| GPIO05 | I2C SDA | All I2C sensors share this bus |
| GPIO13 | WS2812B RGB LED | NeoPixel, 1 LED, GRB type, WS2811 variant |
| GPIO14 | Status LED | ESP built-in status indicator |
| GPIO15 | UART TX (LD2450 mmWave) | Input, pullup |
| GPIO16 | Ethernet power pin | Ethernet variant only |
| GPIO17 | Ethernet CLK | Ethernet variant only (GPIO17_OUT) |
| GPIO18 | Ethernet MDIO | Ethernet variant only |
| GPIO23 | Ethernet MDC | Ethernet variant only |
| GPIO34 | PIR sensor | GPIO input, motion detection |

### I2C Sensors (bus_a: SDA=GPIO05, SCL=GPIO04)

| Sensor | I2C Address | Measurement |
|--------|-------------|-------------|
| SCD41 (SCD4x) | Auto-detected | CO2 (ppm), Temperature (°C), Humidity (%) |
| BH1750 | 0x23 | Illuminance (lux) |
| SGP4x | Auto-detected | VOC Index, NOx Index |
| SSD1306 OLED | 0x3C | 128×64 display |
| SPS30 | 0x69 | Particulate Matter (Complete variant only) |

### UART Sensor

| Sensor | Baud Rate | TX | RX | Delimiter |
|--------|-----------|----|----|-----------|
| LD2450 mmWave | 256000 | GPIO15 | GPIO02 | `[0x55, 0xCC]` |

---

## Sensor Configuration Details

### SCD41 (CO2 + Temperature + Humidity)
- Update interval: 30 seconds
- Measurement mode: `low_power_periodic`
- IDs: `scd41_co2`, `scd41_temperature`, `scd41_humidity`

### BH1750 (Illuminance)
- Update interval: 60 seconds
- ID: `illuminance`

### SGP4x (VOC + NOx)
- No explicit update interval (uses SGP4x default)
- Outputs: `VOC Index`, `NOx Index`

### SPS30 (Particulate Matter — Complete variant only)
- Update interval: 120 seconds
- I2C address: 0x69
- Outputs: PM 1.0, 2.5, 4.0, 10.0 (weight concentration µg/m³) and number concentrations (#/cm³) for 0.5, 1.0, 2.5, 4.0, 10.0 µm, plus typical particle size

### SSD1306 OLED Display
- 128×64 pixels, I2C at 0x3C, contrast 40%
- Displays: CO2 (large), Temperature, Humidity, Illuminance, PIR status
- Uses Roboto font at three sizes (10, 15, 40)
- Rendered via C++ lambda in the `display:` block

### PIR Sensor (GPIO34)
- Binary sensor, device class: `motion`
- `delayed_off: 1s` filter applied

---

## LD2450 mmWave Sensor — Binary Protocol

The LD2450 sends packets over UART (256000 baud). Packets are delimited by `[0x55, 0xCC]`. The device processes up to 3 simultaneous targets (people).

### Packet Structure

Each packet contains 3 target slots. For each target, 8 bytes encode:

| Bytes | Field | Encoding |
|-------|-------|---------|
| [4:5] | X coordinate | Little-endian signed 16-bit, mm. MSB bit 7 = sign (1=positive, 0=negative). X is then negated for display. |
| [6:7] | Y coordinate | Little-endian signed 16-bit, mm. MSB bit 7 = sign (1=positive, 0=negative). |
| [8:9] | Speed | Little-endian signed 16-bit. MSB bit 7 = sign. Divided by 100 → m/s. |
| [10:11] | Distance resolution | Little-endian unsigned 16-bit, mm. |

Targets 2 and 3 follow at byte offsets +8 and +16.

### Coordinate Transform

```
angle = atan2(y, x) * (180 / π)
distance = sqrt(x² + y²)
```

Target 1 angle is adjusted by −90° to align with display orientation.

### Rate Limiting

Updates are throttled to at most once per 1000 ms using the `mmwave_update_time` global variable (type: `unsigned long`).

### Max Distance Filtering

If a target's distance exceeds the configurable `Max Distance` (in cm, converted to mm by ×10), all values for that target are published as 0.

---

## Zone Detection

Four configurable rectangular zones are defined by X/Y coordinate bounds:

| Parameter | ID | Range | Default (Zone 1) |
|-----------|----|-------|-----------------|
| Begin X | `zone{N}_begin_x` | −4000 to 4000 mm | −4000 |
| End X | `zone{N}_end_x` | −4000 to 4000 mm | 4000 |
| Begin Y | `zone{N}_begin_y` | 0 to 6000 mm | 0 |
| End Y | `zone{N}_end_y` | 0 to 6000 mm | 6000 |
| Off Delay | `zone_{N}_off_delay` | 0–600 s | 15 |

Zones 2, 3, and 4 are disabled by default. Zone occupancy is determined per update cycle by checking each active target's position against zone bounds.

**Target active** = target distance != 0
**Zone occupancy** = any active target falls within zone bounds (with configurable `delayed_off`)

---

## Configurable Runtime Parameters

All settings persist across reboots (`restore_value: True`) and are adjustable from Home Assistant.

| Name | ID | Range | Default | Unit |
|------|----|-------|---------|------|
| Occupancy Off Delay | `off_delay` | 0–600 | 15 | seconds |
| Max Distance | `maxx_distance` | 0–600 | 600 | cm |
| Zone 1–4 Begin/End X | `zone{N}_{begin,end}_x` | −4000–4000 | See above | mm |
| Zone 1–4 Begin/End Y | `zone{N}_{begin,end}_y` | 0–6000 | See above | mm |
| Zone 1–4 Off Delay | `zone_{N}_off_delay` | 0–600 | 15 | seconds |

---

## Home Assistant Entities

### Sensors
- `SCD41 CO2` (ppm), `SCD41 Temperature` (°C), `SCD41 Humidity` (%)
- `BH1750 Illuminance` (lux)
- `VOC Index`, `NOx Index`
- `PM <Xµm Weight concentration` × 4, `PM <Xµm Number concentration` × 5, `Typical Particle size` (Complete only)
- `Target {1-3} X`, `Y`, `Speed`, `Resolution`, `Distance`, `Angle`
- `Zone {1-4} Target Count`

### Binary Sensors
- `PIR Sensor` (motion)
- `Occupancy` (overall mmWave occupancy, with `off_delay`)
- `Zone {1-4} Occupancy`
- `Target {1-3} Active`

### Number Controls
- Occupancy Off Delay, Max Distance, Zone 1–4 bounds and off delays

### Buttons
- `Restart UltimateSensor`

### Text Sensors
- `IP address`, `Connected SSID`, `Connected BSSID` (WiFi variants)
- `ESPHome Version`, `Software Version`, `Hardware Version`, `Connection type`

---

## Development Workflow

### Prerequisites
- [ESPHome](https://esphome.io/guides/getting_started_command_line) installed (`pip install esphome`)
- Access to the device over the network (IP address or mDNS hostname)

### Validating a Configuration Change

```bash
esphome config ultimatesensor-v1/ultimatesensor-wifi-complete.yaml
```

Validates the YAML without compiling. Catches syntax errors and unknown platform references.

### Compiling Firmware

```bash
esphome compile ultimatesensor-v1/ultimatesensor-wifi-complete.yaml
```

Produces a `.bin` file under `.esphome/build/ultimatesensor/.pioenvs/ultimatesensor/firmware.bin`.

### Deploying via OTA

```bash
esphome run ultimatesensor-v1/ultimatesensor-wifi-complete.yaml
```

Compiles and uploads to the device over the network. The device's IP or hostname must be reachable.

### Initial Flash (USB)

For first-time flashing before OTA is available:

```bash
esphome upload ultimatesensor-v1/ultimatesensor-wifi-complete.yaml --device /dev/ttyUSB0
```

Or use the web flasher at https://web.esphome.io/ with the pre-built `.bin` files from `ultimatesensor-v1/bin/`.

### Updating Bin Files

After a successful firmware change, recompile and copy the output `.bin` to `ultimatesensor-v1/bin/` with the appropriate versioned filename:

```
ultimatesensor-{connectivity}-{variant}-softwarev{version}.bin
```

---

## Key Conventions

### YAML Style
- Use `True`/`False` (capitalized) for boolean values — this is the convention used throughout all files
- Sensor IDs use `snake_case` (e.g., `scd41_co2`, `zone1_begin_x`)
- Sensor names use title case with spaces (e.g., `"SCD41 CO2"`, `"Zone 1 Begin X"`)
- Inline C++ lambdas use `|-` block scalar syntax

### Substitutions
All four YAML files use `substitutions:` at the top for version and variant identification:

```yaml
substitutions:
  device_name: ultimatesensor
  friendly_name: "UltimateSensor"
  ultimatesensor_software_version: "1.1"
  ultimatesensor_hardware_version: "V1-Basic"   # or "V1-Complete"
  ultimatesensor_connection_type: "WiFi"         # or "Ethernet"
```

Increment `ultimatesensor_software_version` in all four files when releasing a new firmware version.

### Sensor Template IDs
When adding template sensors for a new feature:
- Use descriptive IDs matching the naming pattern: `target{N}_x`, `zone{N}_occupancy`
- Always set `state_class: measurement` for numeric sensors
- Always set appropriate `device_class` where applicable (distance, speed, motion, occupancy)
- Disable non-essential sensors with `disabled_by_default: true`

### C++ Lambda Conventions
- Rate-limit expensive operations using the `mmwave_update_time` global pattern
- Always check `has_state()` before reading sensor values in display lambdas
- Publish 0 (not NaN) when a target is inactive or out of range

### Cross-File Consistency
Changes to sensor definitions, zone logic, or control parameters **must be applied to all four YAML files**. The files are not DRY by design — ESPHome does not support shared includes in this project.

---

## Known Issues / Notes

- The `ota:` block has a leading space before `ota:` in all files (indentation quirk) — this is present in all files and currently works; do not "fix" indentation without testing
- WiFi credentials in the WiFi YAML files are commented out — users provide them during ESPHome dashboard setup using secrets
- The LD2450 binary parsing uses a custom implementation (not the built-in `ld2450` ESPHome component, which was introduced later) — the UART `debug` sequence approach parses the raw packet bytes directly
- Zone 2, 3, and 4 number controls have no `initial_value` set (unlike Zone 1) — they will default to 0 until configured by the user

---

## License

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) — Attribution-NonCommercial. Commercial use is not permitted.
