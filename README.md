# Apple Health Dashboard

A Home Assistant dashboard card for your **Apple Health** data. It turns the Health sensors from the Home Assistant **iPhone Companion app** into one page you can read at a glance: readiness, activity rings, sleep, heart and breathing, goals, and a big trend graph with highs, lows and averages.

> **Apple Health only.** This card needs an iPhone running the Home Assistant Companion app with its Apple Health sensors turned on. It does not work with Android, Fitbit or Garmin data.

![Apple Health Dashboard, light theme](https://raw.githubusercontent.com/pesicard/apple-health-dashboard/main/images/light.png)

## What you get

- **Readiness score** from HRV, resting heart rate and sleep, compared with your own 30-day normal. Works with any Apple Watch.
- **Rings, sleep and fitness** at the top, with sleep stages and VO₂ max.
- **A card for every metric**, with a colored ring: green = in range, red = out of range, yellow = no target. Cards with a goal get a tick dial showing how close you are.
- **One big trend graph** (7 days, 30 days, 90 days or 1 year) with the target band, daily low–high, average line, and the high and low labeled with their dates.
- **Plain-English "What is this?"** for every metric: what it is, what's good, what makes it better or worse.
- **Blood pressure**, if you log it in Apple Health: one tile showing your latest reading (like 120/77) with its category (Normal, Elevated, Stage 1, Stage 2), plus systolic and diastolic trend graphs. Readings are converted to mmHg automatically.
- **Bed and wake (beta, optional):** if you have a presence sensor in your bedroom, see when you went into the room, when you left, and how much of that time you were asleep. Off unless you turn it on.
- **Optional bedroom sensors:** add a temperature and/or CO₂ sensor to see how your room affected your sleep.
- Light and dark themes follow your Home Assistant theme.

![Apple Health Dashboard, dark theme](https://raw.githubusercontent.com/pesicard/apple-health-dashboard/main/images/dark.png)

**New in v1.3:** blood pressure, and an optional Bed and wake panel for people with a bedroom presence sensor.

**New in v1.2:** a softer trend graph — a smooth pink-to-lavender curve, a faint target zone, ringed dots and a glowing marker for the latest day.

![Sleep trend graph, sample data](https://raw.githubusercontent.com/pesicard/apple-health-dashboard/main/images/trend.svg)

## Requirements

- Home Assistant 2024.1 or newer.
- The [Home Assistant Companion app](https://companion.home-assistant.io/) on your iPhone, with its Apple Health sensors turned on. Your sensors will look like `sensor.<phone>_heart_rate`, `sensor.<phone>_sleep_duration`, `sensor.<phone>_health_steps`.
- An Apple Watch gives the most data (heart rate, HRV, sleep stages, blood oxygen). Without one, cards for missing sensors are simply hidden.
- The recorder must keep long-term statistics for these sensors (the default).

## Install

### Home Assistant 2026.11 and newer (Marketplace)

1. Go to **Settings → Marketplace** and search for **Apple Health Dashboard**.
2. Select **Install**, then reload your browser.

### Older Home Assistant (HACS)

1. Open **HACS** and search for **Apple Health Dashboard**.
2. Download it, then reload your browser.

### Manual

1. Download `apple-health-dashboard.js` from the [latest release](../../releases/latest).
2. Copy it to `config/www/`.
3. Add it under **Settings → Dashboards → ⋮ → Resources** as `/local/apple-health-dashboard.js`, type **JavaScript module**.

## Add the card

```yaml
type: custom:apple-health-dashboard
phone: my_iphone            # required: the start of your Health sensor names
name: Alex                  # optional: shown in the greeting
bedroom_temperature: sensor.bedroom_temperature   # optional
bedroom_co2: sensor.bedroom_co2                   # optional
bed_wake: true                                    # optional: turn on the Bed and wake panel
presence_sensor: binary_sensor.bedroom_presence   # needed when bed_wake is true
```

The card is designed to fill a full-width dashboard view (for example a **Panel** or **Sections** view).

### Options

| Option | Required | Default | What it does |
| --- | --- | --- | --- |
| `phone` | Yes | — | Your iPhone's name as it appears in its sensors. For `sensor.my_iphone_heart_rate`, use `my_iphone`. |
| `name` | No | none | Your name for the greeting ("Good morning, Alex"). |
| `bedroom_temperature` | No | none | A bedroom temperature sensor (°F or °C). |
| `bedroom_co2` | No | none | A bedroom CO₂ sensor in ppm. |
| `bed_wake` | No | `false` | Set to `true` to show the Bed and wake panel. Set to `false` (or leave it out) to hide it. |
| `presence_sensor` | Only with `bed_wake` | none | A presence or occupancy sensor in your bedroom (`binary_sensor.…`). |
| `steps_goal` | No | `7000` | Daily steps goal. |
| `move_goal` | No | `300` | Daily active calories goal (kcal). |
| `exercise_goal` | No | `30` | Daily exercise minutes goal. |
| `sleep_goal` | No | `420` | Nightly sleep goal in minutes (420 = 7 hours). |

**Optional style:** create a toggle helper named `input_boolean.steampunk_style` and turn it on for a brass-and-gears look. Headings use the Cinzel font if it's installed on your device, otherwise Georgia. The card never loads fonts or anything else from the internet.

## Bed and wake (beta)

Turn it on with `bed_wake: true` and point `presence_sensor` at a sensor in your bedroom. Each night gets one row: when you walked in, when you left, and a bar showing time asleep against time in the room, with your sleep goal marked.

- It is **off by default**. To turn it off again, set `bed_wake: false` or remove the line.
- **Any presence or occupancy sensor works**, as long as it is a `binary_sensor` that stays on while you are in the room, including while you lie still. A plain motion sensor that switches off when you stop moving will not work well.
- History goes back as far as your Home Assistant recorder keeps (10 days by default).
- This is new. If something looks wrong, please open an issue.

### The sensor I use

I built mine. It is a millimeter-wave radar, which can tell a person is there even when they are asleep and not moving.

| Part | Brand and model |
| --- | --- |
| Radar | Hi-Link **HLK-LD2410** 24 GHz presence radar (the B or C version; mine runs firmware 2.44) |
| Board | Espressif **ESP32** development board (the generic `esp32dev` type, such as an ESP32-DevKitC with a WROOM-32 module) |
| Firmware | [ESPHome](https://esphome.io/), using its built-in `ld2410` component |

The radar connects to the board with four wires: 5V, ground, and the two serial lines (radar TX to board RX, radar RX to board TX). ESPHome then gives you a `presence` binary sensor in Home Assistant; use that one for `presence_sensor`.

One setting matters: raise the radar's **hold time** (called "timeout" in ESPHome) to about 120 seconds. The factory default is 5 seconds, which makes the sensor flicker off while you are lying still.

## Not medical advice

This card shows wellness data for your own information. It is not a medical device and does not diagnose anything. Blood pressure categories follow the American Heart Association's published ranges. Targets are general guidelines; talk to your doctor about your own numbers.

## Problems or ideas

Open an [issue](../../issues) with a screenshot and your Home Assistant version.
