# Waveshare Knob — LCARS for Home Assistant

ESPHome firmware for the **Waveshare ESP32-S3 Knob Touch LCD 1.8"**
(360×360 round touch display + rotary knob), styled as a Picard-blue
LCARS terminal for Home Assistant.

## Screenshots

| Clock (primary) | Temp | Light | Tool | Standby |
|---|---|---|---|---|
| ![Clock](docs/clock.png) | ![Temp](docs/temp.png) | ![Light](docs/light.png) | ![Tool](docs/tool.png) | ![Standby](docs/standby.png) |

## Screens

- **CLOCK** (primary) — date and 24-hour time. The left frame column
  holds the screen selections: **TEMP**, **LIGHT**, **TOOL**.
- **TEMP** — outside temperature from a Home Assistant weather entity.
  Display only; light control lives on the LIGHT screen.
- **LIGHT** — bedroom light: turn the knob or tap the slider to dim,
  OFF/ON pill buttons.
- **TOOL** — knob screen backlight: turn or tap the slider (persisted).
- **Standby** — after 60 s idle, a rotating command badge; backlight
  dims, any tap or turn wakes to the clock.

Child screens return via **BACK** in the first frame element.
Navigation is tap-only; turning the knob dims the light (or the
backlight on the TOOL screen).

Design follows classic LCARS guidelines: thick-to-thin frame with a
swept elbow, frame-spacing gaps segmenting every block, rounded caps
terminating bars, pill buttons for actions, one font family (Antonio)
in three sizes, five tints/shades of one blue/gray family, text in two
colours on black. The frame bleeds off the round display; the title
arm runs to the top edge so no straight line crosses the top.

Also exposed to Home Assistant: flash total, app partition, free heap
and free PSRAM sensors. Heat trims included: 160 MHz CPU, display
redraws only on change, idle backlight dim.

## Setup

1. Copy `waveshare-knob.yaml` and `command-badge.gif` into your
   ESPHome config folder (the GIF must sit beside the YAML).
2. Add the four secrets from `secrets.yaml.example` to your
   `secrets.yaml`: Wi-Fi SSID, Wi-Fi password, API encryption key,
   and the fallback hotspot password (8+ characters — WPA rejects
   shorter, and the config will not compile without it).
3. Edit the substitutions at the top of the YAML: your weather and
   light entity IDs, temperature unit, timezone.
4. First flash over USB (USB-A to USB-C cable works best; flip the
   plug 180° if no serial device appears), then OTA after that.
5. In Home Assistant: Settings → Devices & Services → ESPHome →
   the knob → Configure → enable **"Allow the device to perform
   Home Assistant actions"** (required for light control).

## Security notes

- All credentials are `!secret` references; nothing sensitive is in
  this repo. The fallback hotspot is password-protected — do not
  remove that password, an open AP with a captive portal is an
  invitation.
- The external encoder component is pinned to a specific commit,
  never a moving branch. Review before bumping the pin.
- OTA and the Home Assistant API are encrypted (shared API key).

## Notes

- Display rotation is set for the author's unit (`rotation: 90` with
  matching touch transform); adjust if yours is mounted differently.
- Optional battery: 3.7 V 102035 800 mAh LiPo, JST PH1.25 2-pin.
  Check polarity against the board markings before plugging in.

## Credits

Designed and built in collaboration with **Muse** (Meta's personal AI
agent) — layout, LCARS styling, firmware iterations, and the rotating
command badge animation were developed together in conversation.

Board pinout cross-checked against community ESPHome configs for the
Waveshare knob / JC3636K518C. LCARS is the Star Trek interface design
by Michael Okuda; this is a fan project, not affiliated with CBS/
Paramount.
