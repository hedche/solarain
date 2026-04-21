# Solarain

Solar-powered, rain-tank-fed, weather-aware irrigation for a UK vegetable garden — on an ESP32 running [ESPHome](https://esphome.io), integrated with Home Assistant out of the box.

Solarain monitors the water left in your rain tank, the charge in your 12 V battery, and the sun harvested by your panels, then waters your beds at the right time — early morning for leafy crops, scaled to the day's evapotranspiration, skipped when rain is forecast.

---

## Architecture

```mermaid
flowchart TB
  subgraph Power["Power path"]
    P[2× 20 W panels] --> CC[MPPT/PWM charge controller]
    CC -->|12 V| BAT[12 V battery]
    BAT -->|12 V| BUCK[5 V buck]
    BAT -->|12 V| RLY[Relay board]
    RLY --> PMP1[Pump · Zone 1]
    RLY --> PMP2[Pump · Zone 2]
    PMP1 --> FM1[YF-S201 flow meter]
    PMP2 --> FM2[YF-S201 flow meter]
    FM1 --> Z1[(Zone 1 bed)]
    FM2 --> Z2[(Zone 2 bed)]
    TANK[(Rain tank)] --> PMP1
    TANK --> PMP2
  end

  subgraph Sense["Sense path"]
    INA1[INA219 · solar]
    INA2[INA219 · battery]
    SONAR[JSN-SR04T in tank]
  end

  subgraph Net["Network"]
    HA[Home Assistant]
    BROKER[MQTT broker]
    OM[Open-Meteo forecast]
    BROWSER[Browser · http://solarain.local]
  end

  MCU[ESP32 · ESPHome]

  BUCK -->|5 V| MCU
  MCU -- GPIO --> RLY
  FM1 -. pulse .-> MCU
  FM2 -. pulse .-> MCU
  INA1 -. I2C .-> MCU
  INA2 -. I2C .-> MCU
  SONAR -. UART .-> MCU
  MCU <-->|native API| HA
  MCU <-->|MQTT| BROKER
  MCU -->|HTTPS| OM
  MCU -->|HTTP| BROWSER
```

**How it decides when to water (per zone, every 60 s):**

1. Is the scheduler on, and are we inside the zone's watering window?
2. Is the tank above its minimum level?
3. Is the battery above its minimum state-of-charge?
4. Has less than 3 mm of rain been forecast for the next 12 hours?
5. Did it rain less than 5 mm yesterday?
6. Has it been long enough since this zone was last watered?

If all checks pass, it computes a target volume in litres (base × clamped ET₀ ratio), opens the relay, and holds it open until the flow meter reports the target has been delivered — or the safety watchdog fires.

**Scheduler decision (per zone):**

```mermaid
flowchart TD
  START([Scheduler — every 60 s]) --> AUTO{Auto schedule\nenabled?}
  AUTO -->|no| SKIP([skip])
  AUTO -->|yes| WIN{Inside watering\nwindow?}
  WIN -->|no| SKIP
  WIN -->|yes| TANK{Tank level\n>= minimum?}
  TANK -->|no| SKIP
  TANK -->|yes| BAT{Battery SoC\n>= minimum?}
  BAT -->|no| SKIP
  BAT -->|yes| RNEXT{Forecast rain\nnext 12 h < 3 mm?}
  RNEXT -->|no| SKIP
  RNEXT -->|yes| RLAST{Yesterday rain\n< 5 mm?}
  RLAST -->|no| SKIP
  RLAST -->|yes| COOL{Cooldown\nexpired?}
  COOL -->|no| SKIP
  COOL -->|yes| CAP{Daily cap\nnot reached?}
  CAP -->|no| SKIP
  CAP -->|yes| SCALE["scale = clamp(ET0 / reference, 0.4, 1.8)"]
  SCALE --> TARGET[target = base_l x scale]
  TARGET --> ON([Turn pump on])
```

**Zone lifecycle:**

```mermaid
stateDiagram-v2
  [*] --> Idle

  Idle --> Watering : All 8 scheduler gates pass

  Watering --> Idle : Target volume reached
  Watering --> Idle : Watchdog fires (10 min)
  Watering --> Idle : Tank-low or battery-low alarm
  Watering --> Fault : No flow detected after 20 s

  Fault --> Idle : Dry-run alarm cleared in HA

  note right of Watering
    Supervisor checks every 2 s:
    watchdog, no-flow, target, alarms
  end note

  note left of Idle
    Scheduler checks every 60 s:
    window, resources, weather, cooldown
  end note
```

---

## Quickstart

See **[SETUP.md](SETUP.md)** for the full walkthrough. Short version:

1. Edit [`firmware/substitutions.yaml`](firmware/substitutions.yaml) — set your latitude, longitude, tank dimensions and per-zone litre targets.
2. Copy [`firmware/secrets.yaml.example`](firmware/secrets.yaml.example) to `firmware/secrets.yaml` and fill in Wi-Fi.
3. Flash via `pipx install esphome && esphome run firmware/solarain.yaml`, **or** open the GitHub Pages flasher page for the latest release.
4. (Optional) Home Assistant auto-discovers the device — click **Add** in the ESPHome integration and import [`home-assistant/dashboard.yaml`](home-assistant/dashboard.yaml) for a ready-made Lovelace card.

---

## Configuration reference

Every tunable lives in [`firmware/substitutions.yaml`](firmware/substitutions.yaml). Highlights:

| Substitution | Default | Purpose |
|---|---|---|
| `latitude`, `longitude` | `51.10`, `-2.98` | Your garden's coordinates (Open-Meteo lookup). |
| `timezone` | `Europe/London` | Used for scheduler windows and Open-Meteo. |
| `tank_capacity_l` | `1000` | Rain-tank capacity in litres. |
| `tank_empty_mm`, `tank_full_mm` | `1800`, `200` | Distance from sensor to water surface at empty/full. |
| `battery_chemistry` | `lead_acid` | Or `lifepo4` — selects the SoC curve. |
| `zone_1_name` | `"Zone 1 — leafy"` | Display name in HA and on-device UI. |
| `zone_1_base_litres` | `6.0` | Target volume per run (scaled by ET₀ ratio). |
| `zone_1_window_start`, `zone_1_window_end` | `06:00`, `07:30` | Allowed watering window. |
| `zone_1_min_interval_h` | `20` | Min hours between runs. |
| `zone_N_daily_cap_l` | `20` | Hard daily volume cap per zone. |
| `pump_max_on_s` | `600` | Watchdog: force-off if a pump runs longer than this. |

Zone 2 has the same block of substitutions (`zone_2_*`).

---

## Documentation

- [SETUP.md](SETUP.md) — minimal getting-started (hardware list, flash, configure, verify).
- [docs/bom.md](docs/bom.md) — bill of materials with links and approximate prices.
- [docs/wiring.md](docs/wiring.md) — pinout table and wiring schematic.
- [docs/scheduler.md](docs/scheduler.md) — decision logic and safety interlocks, in depth.
- [docs/setup.md](docs/setup.md) — long-form onboarding with screenshots.

---

## Why "Solarain"?

**Sol**ar + **rain** — the two inputs the system lives off.

## Contributing

PRs welcome. Please add new sensors or behaviours as packages under `firmware/packages/` and expose them as ESPHome entities so they auto-discover into Home Assistant. Keep `substitutions.yaml` the only file a downstream user has to edit.

## Licence

[MIT](LICENSE).
