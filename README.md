# Z-Rated: ESPHome + LVGL Wall Panel for the Waveshare 4.3" Display

An ESPHome configuration for the Waveshare ESP32-S3-Touch-LCD-4.3B (800x480 touchscreen), turning it into a room control panel for Home Assistant: lights, shades, ceiling fans, thermostat, media player with album art, weather, quick automations, and a burn-in-safe sleep screen.

The configuration is split in two. One shared file, `zrated-base.yaml`, holds everything. Each panel has a small local YAML that pulls the base from this repo and overrides only what differs in that room.

<img width="1092" height="1106" alt="contact-sheet" src="https://github.com/user-attachments/assets/ac4e7fe1-fa0b-4cac-847c-3236089c70ac" />

*Layout mockups with sample data. The sleep screen palette and gear positions change every time it appears.*

## Features

- **Lights**: 6 lights with state feedback. Tap for the main light, double tap for the whole room, hold for a brightness sidebar.
- **Shades and fans**: 3 motorized shades and 3 ceiling fans, each with an edge menu (Open / Stop / Close, High / Medium / Low / Off).
- **Thermostat**: setpoint arc, heat / cool / off, HVAC fan button, and utility readouts (amps, chiller temperature, dehumidifier).
- **Media**: album art, volume, play / pause, and three Sonos source presets. A rotary encoder on the panel controls volume.
- **Weather and status**: time, date, current conditions, tide, and status icons (Home Assistant link, ISP, Bluetooth presence, lights on, heating or cooling).
- **Automations**: four one-tap buttons for scripts, scenes and switches.
- **Notifications**: Home Assistant can push an on-screen alert with a chime from the piezo speaker.
- **Dim and sleep**: the backlight dims, then a clock screen with slowly turning vector gears takes over. Colors, size and position reshuffle each time to avoid burn-in.

## Hardware

| Part | Notes |
|---|---|
| Display | Waveshare ESP32-S3-Touch-LCD-4.3B, 800x480 RGB, GT911 touch |
| MCU | ESP32-S3 with octal PSRAM |
| Expander | CH422G drives the display reset, enable and touch reset pins |
| Power | 5 V, 2 A or better |
| Optional | Rotary encoder with push button, passive piezo speaker (wired to the SD card header, see below) |

### Pins

| Function | Pin |
|---|---|
| I2C SDA / SCL | GPIO8 / GPIO9 |
| Touch interrupt | GPIO4 |
| Display reset / enable / touch reset | CH422G pins 3 / 2 / 1 |
| Backlight PWM | GPIO44 (needs a jumper, see below) |
| Encoder A / B | GPIO11 / GPIO12 |
| Encoder button | CH422G EXIO4 |
| Piezo speaker | GPIO13 |

### Backlight dimming

Brightness control needs a jumper wire from the test pad marked `BL` to a free data pin, GPIO44 in this configuration (the fifth pin down on the right side of the ESP32).

- [ESP32-S3-Touch-LCD-4.3B schematic](https://github.com/user-attachments/files/24413545/ESP32-S3-Touch-LCD-4.3B-Sch.pdf)

<img width="538" height="336" alt="lcd-backlight" src="https://github.com/user-attachments/assets/5b1ddaae-8eb4-4512-986b-983699565fa4" />

<img width="4032" height="3024" alt="board-mod" src="https://github.com/user-attachments/assets/97e4fd40-a0d3-4c3c-ba24-c402adeecbfd" />



### Encoder and speaker wiring (SD card header)

The unused SD card slot gives access to enough pins for both.

| SD pin | Use |
|---|---|
| 8 | not used |
| 7 | piezo + (GPIO13) |
| 6 | GND: encoder C, encoder button, piezo - |
| 5 | encoder B (GPIO12) |
| 4 | not used |
| 3 | encoder A (GPIO11) |
| 2 | encoder button (EXIO4 on the CH422G) |
| 1 | not used |

The piezo needs a real PWM-capable pin, which is why the encoder button moved to the CH422G expander.

## Files

| File | Purpose |
|---|---|
| `zrated-base.yaml` | Shared configuration for every panel. Pulled in by each panel's local YAML. |
| `zrated-office.yaml` | Example local file for one panel: only the room-specific overrides. |
| `zrated-full.yaml`, `zrated-no-encoder.yaml` | Older standalone configurations that do not use the base file. They have not been updated with the newer features and are kept for reference. |
| `logo.bmp`, `blank_album.bmp` | Boot logo and default album art (200x200 BMP). Copy both into `custom/`. |
| `docs/contact-sheet.png` | The screen overview above. |

Your ESPHome folder needs:

```
esphome/
├── zrated-office.yaml                # your local file for this panel
├── secrets.yaml
└── custom/
    ├── logo.bmp
    ├── blank_album.bmp
    └── MaterialDesignIconsDesktop.ttf
```

Download the icon font from [Material Design Icons](https://github.com/Templarian/MaterialDesign-Font). The Roboto fonts are fetched from Google Fonts during the build, so the build machine needs internet access.

## Setup

### 1. Secrets

`secrets.yaml`:

```yaml
wifi_ssid: "YourWiFiSSID"
wifi_password: "YourWiFiPassword"
api_key: "your-base64-api-encryption-key"
ota_password: "YourOTAPassword"
ap_password: "YourFallbackAPPassword"
```

ESPHome cannot read secrets inside a remote package, so `wifi:`, `ota:` and the API encryption key stay in each panel's local file.

### 2. Local file for each panel

```yaml
packages:
  remote_package:
    url: https://github.com/zembrzycki/zrated-scene-controller
    ref: main
    files:
      - zrated-base.yaml
    refresh: 300s

# Only what differs for this room. Anything you leave out uses the
# default defined in zrated-base.yaml.
substitutions:
  ble_presence_area: "Office"
  quick_btn_01_entity: "cover.somfy_office"
  quick_btn_02_entity: "light.office_lamp"

esphome:
  name: zrated-office

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  fast_connect: true
  ap:
    password: !secret ap_password

api:
  encryption:
    key: !secret api_key

ota:
  - platform: esphome
    password: !secret ota_password
```

The shared file already contains the `api:` event hooks (the "HA disconnected" indicator and the `notification_show` service). Your local `api:` block only needs the encryption key. Do not define `notification_show` again locally, or the build fails on a duplicate service name.

Panels pull `zrated-base.yaml` from `main`, so a change pushed here reaches every panel on its next build. Test on one panel first.

### 3. Substitutions

All defaults live at the top of `zrated-base.yaml`. Override any of them in a panel's local `substitutions:` block.

| Group | Keys |
|---|---|
| Home Assistant | `ha_base_url`, `esphome_image_url_entity` |
| Presence and network | `ble_presence_device`, `ble_presence_area`, `router_isp` |
| Lights | `light_entity_01..06` (main light), `light_group_01..06` (whole room), `light_name_01..06` |
| Shades | `cover_entity_01..03`, `cover_name_01..03` |
| Fans | `fan_entity_01..03`, `fan_name_01..03` |
| Climate | `climate_entity_01`, `hvac_fan_switch`, `hvac_current`, `hvac_chiller`, `hvac_dehumidifier`, `total_amps`, `climate_min_f`, `climate_max_f` |
| Weather | `weather_entity`, `barometric_pressure_trend`, `noaa_tides`, `outdoor_temperature` |
| Media | `media_player_entity`, `sonos_volume_up`, `sonos_volume_down`, `sonos_source_01..03`, `sonos_name_01..03` |
| Automations | `automation_script_01..04` / `automation_switch_02`, `automation_name_01..04` |
| Footer quick buttons | `quick_btn_01..03` with `_entity`, `_type` and `_icon` |
| Notification chime | `notification_chime`, `notification_chime_bongs` |
| Touch timing | `double_tap_ms` (double-tap window, default 250), `dimmer_timeout` (menu auto-close, default 8s) |
| Sleep screen | `gear_module_min`, `gear_module_max`, `gear_clock_clear`, `gear_speed_min`, `gear_speed_max`, `gear_tick` |

## Pages and navigation

Swipe left or right, or use the footer: previous, three quick buttons, home, next. Pages wrap around.

| Page | What it shows |
|---|---|
| Home | Time, date, weather, tide, pressure, wind, status icons, current amps |
| Media | 200x200 album art, title, album, artist, volume, play / pause, three Sonos presets |
| Thermostat | Setpoint arc, plus and minus, heat / cool / off, HVAC fan, amps, chiller, dehumidifier |
| Automations | Four action buttons |
| Blinds and Fans | Three shades and three ceiling fans |
| Lights | Six lights |

## Gestures

| Control | Tap | Double tap | Hold |
|---|---|---|---|
| Light | Toggle the main light | Toggle the whole room | Brightness sidebar (dimmable lights only) |
| Shade | Open / close | Stop | Menu: Open, Stop, Close |
| Fan | On / off | | Menu: High, Medium, Low, Off |

- A tap on a light or shade acts after the double-tap window (250 ms by default), so a double tap does not also trigger the tap action. Change it with `double_tap_ms`.
- The sidebars and menus appear on the right edge, close on a tap outside, and close themselves after `dimmer_timeout`.
- In a menu the current state is shown in amber: the fan's speed, or the shade's open or closed state. The shade's Stop is an action and is never highlighted.
- Fans have three speeds, so the menu sends 33, 66 and 100 percent.

## Dim and sleep

After the dim timeout the backlight drops to the dim level. After the sleep timeout a clock screen with two interlocking vector gears appears. Gear size, position, speed, direction and a dark, muted color scheme are chosen at random each time it starts. Touch anywhere to wake.

Adjustable from Home Assistant:

| Entity | Range | Default |
|---|---|---|
| Timeout Dimming | 0 to 60 min (0 disables) | 2 |
| Timeout Sleep | 0 to 60 min, counted after dimming | 5 |
| Display Brightness | 1 to 100 % | 100 |
| Display Dimming | 1 to 100 % | 5 |
| Display Sleep Mode | switch | off |

## Notifications

Set the **Notification Label** and **Notification Message** text entities, then press **Show Notification** or call the `notification_show` service. The panel plays the chime, wakes if asleep, closes any open menu and shows the alert. **Test Notification Chime** plays the sound alone.

## Album art

Album art works with the [Media Album Art Converter](https://github.com/zembrzycki/convert-media-album-art) Home Assistant integration:

1. The integration converts the current album art to a BMP that the panel can display.
2. It exposes a sensor with the resolved image URL (set with `esphome_image_url_entity`).
3. The panel watches that sensor, downloads the new image and shows it.

`ha_base_url` is only the compile-time fallback; the live URL comes from the sensor.

## Building

- Developed against ESPHome 2026.11 with LVGL 9.6. It uses the LVGL 9.6 per-flag setters such as `lv_obj_set_hidden`, so it builds without LVGL deprecation warnings.
- If a local panel file still has its own lambdas with `lv_obj_add_flag`, `lv_obj_clear_flag`, `lv_scr_act` or `lv_indev_get_act`, update them: those names are deprecated or renamed in LVGL 9.

## License

This project is provided as-is for personal use. Feel free to modify and adapt it to your needs.

## Related projects

- [Media Album Art Converter](https://github.com/zembrzycki/convert-media-album-art): Home Assistant integration for album art conversion
- [LCD Desk Stand](https://github.com/zembrzycki/waveshare-scene-controller): 3D printable desk stand and enclosure

  <img width="4032" height="3024" alt="enclosure" src="https://github.com/user-attachments/assets/611c3bbe-2180-42da-aa78-ea5633262ca3" />

