# Fridge Button

An ESP32 + SG90 servo that physically presses your fridge's **Alarm off** button, triggered from Home Assistant.

## Why

During rolling blackouts the freezer warms up, and when power comes back many fridges beep non-stop until someone presses the alarm button. There's usually no setting to turn this off. This device presses the button for you, from your phone or from an automation.

No modding the fridge, no cutting wires: the servo sits on the panel and taps the button.

## Hardware

| Part | Notes |
|---|---|
| ESP32 DevKit (ESP32-WROOM-32) | any `esp32dev` board works |
| SG90 micro servo | |
| 3 jumper wires | |
| Mount | double-sided tape, a 3D-printed bracket, or a piece of plastic |

## Wiring

| SG90 wire | ESP32 pin |
|---|---|
| Brown (GND) | GND |
| Red (+5V) | VIN / 5V |
| Orange (signal) | GPIO18 |

Power the ESP32 from a USB charger. The SG90 runs fine off the board's 5V pin for short presses.

## Install

1. Install [ESPHome](https://esphome.io) (Device Builder in Docker, the add-on, or `pip install esphome`).
2. Copy `secrets.yaml.example` to `secrets.yaml` and fill in your Wi-Fi and keys.
3. Flash:
   ```bash
   esphome run fridge-button.yaml
   ```
4. Home Assistant discovers the device via the ESPHome integration. Paste the `api_key` when asked.

## Calibration

Every fridge panel is different, so the press angle is adjustable from Home Assistant:

1. Mount the servo so its arm rests just above the button.
2. Move **Servo position (test)** until the arm touches the button. Note the value.
3. Set **Press strength** a bit past that value (the button needs to actually click).
4. Hit **Press fridge button** to test. The value is saved on the device.

If the arm moves the wrong way, use negative values.

## Entities in Home Assistant

- `button` **Press fridge button**: press and release (600 ms)
- `number` **Press strength**: press angle, -100…100 %
- `number` **Servo position (test)**: move the servo manually

## Automation idea

Press the button automatically a few minutes after power returns, for example when a UPS or inverter sensor reports grid power is back:

```yaml
automation:
  - alias: Silence fridge after outage
    trigger:
      - platform: state
        entity_id: binary_sensor.grid_power   # your own sensor
        to: "on"
        for: "00:02:00"
    action:
      - service: button.press
        target:
          entity_id: button.fridge_button_press_fridge_button
```

Keep in mind: the alarm exists to warn you the freezer got warm. Check your food after long outages.

## Security

- Secrets live in `secrets.yaml`, which is git-ignored.
- The API is encrypted and OTA is password-protected.
- Don't expose the device to the internet. For remote access, use a VPN such as Tailscale.

## License

MIT
