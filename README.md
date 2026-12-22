# Fridge Button

An ESP32 + SG90 servo that physically presses your fridge's **Alarm off** button, triggered from Home Assistant.

## The story

Rolling blackouts are a normal part of life where I live, sometimes several times a day.

Every time the power goes out, the freezer warms up a bit. When the power comes back, my Electrolux notices the temperature and starts beeping. And it doesn't stop until someone walks over and presses **Alarm off**. At 3 a.m. too.

There's no setting to disable it. The only "official" fix is to cut the buzzer wire on the control board, and I didn't want to void the warranty or lose the alarm completely.

So instead of touching the fridge's electronics, I built a tiny robot finger that presses the button for me.

## How it works

```
Home Assistant  ──Wi-Fi──>  ESP32  ──PWM──>  SG90 servo  ──>  presses "Alarm off"
 (button / automation)      (ESPHome)        (taped to the panel)
```

1. The SG90 servo is taped to the fridge panel, with its arm resting just above the **Alarm off** button.
2. The ESP32 runs ESPHome and shows up in Home Assistant as a button called **Press fridge button**.
3. When the button is pressed in Home Assistant, from the phone or from an automation, the ESP32 rotates the servo.
4. The servo arm pushes the fridge button, holds it for 600 ms, and returns to its resting position.
5. The beeping stops. 🎉

The servo is released right after each move, so it doesn't buzz or heat up while idle. No modding, no cut wires, and it comes off in a minute.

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
