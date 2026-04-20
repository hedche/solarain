# Solarain — Setup

A one-afternoon guide to getting Solarain running in your garden.

## 1. Hardware you need

### Electronics
- **ESP32 DevKitC V4** (or ESP32-S3) — the microcontroller.
- **2× INA219** current/voltage breakouts (I²C) — one for the solar feed, one for the battery. Solder the `A0` jumper on one of them so they sit at different I²C addresses (`0x40` and `0x41`).
- **JSN-SR04T-2.0** waterproof ultrasonic range finder — reads the water level in the tank.
- **2-channel 5 V relay board** with opto-isolated inputs — switches the 12 V pump(s).
- **12 V → 5 V buck converter** (LM2596 module) — powers the ESP32 from the battery.
- **Bi-directional level shifter** or two `10 kΩ + 20 kΩ` dividers — the JSN-SR04T talks 5 V UART, the ESP32 is 3.3 V.
- Breadboard, jumper wires, terminal blocks, project box with cable glands.

### Flow & plumbing
- **1× or 2× YF-S201** hall-effect flow meters (½" BSP, ~450 pulses/L) — one per zone.
- ½" BSP barbed fittings, 13 mm irrigation hose, dripper line or soaker hose for each bed.
- Inline strainer between tank and pump inlet.

### Power & water
- 2× 20 W, 12 V solar panels.
- Solar charge controller (PWM ≥ 5 A is fine; MPPT is better — e.g. Victron 75/10).
- 12 V battery, ≥ 20 Ah (lead-acid or LiFePO₄).
- 12 V diaphragm pump, e.g. SEAFLO 33 series (~3 L/min, 40 PSI).
- Rain tank with a sealable lid — you'll mount the ultrasonic sensor through the lid.

### Tools
- Soldering iron, heat-shrink, wire strippers.
- USB-C (or micro-USB) cable for the ESP32.
- **Multimeter** — strongly recommended for first-time bench testing.

---

## 2. Wire it up

Quick pin reference (full schematic in [docs/wiring.md](docs/wiring.md)):

| Sensor / actuator | ESP32 pin | Notes |
|---|---|---|
| INA219 #1 (solar), #2 (battery) | SDA `GPIO21`, SCL `GPIO22` | Shared I²C bus. Addresses `0x40` / `0x41`. |
| JSN-SR04T TX | `GPIO16` (RX2) | Via level shifter. Module must be in **Mode 2 (UART)** — solder the R19 jumper. |
| JSN-SR04T RX | `GPIO17` (TX2) | Via level shifter. |
| Relay zone 1 | `GPIO26` | Active-low (inverted in YAML). |
| Relay zone 2 | `GPIO27` | Active-low. |
| Flow meter zone 1 | `GPIO34` | Input-only, interrupt-capable. 10 kΩ pull-up to 3.3 V. |
| Flow meter zone 2 | `GPIO35` | Same. |

Power:
- Battery 12 V → buck → ESP32 `5V` and `GND`.
- **Never** power the relay coils or pumps from the ESP32 rail — they go straight to the battery 12 V.

---

## 3. Flash the firmware

Two options.

### Easy (browser-based, no tools)

1. Open the latest-release flasher page (published via GitHub Pages on each `v*` tag).
2. Plug the ESP32 into your computer with USB.
3. Click **Install** — ESP Web Tools handles the rest from Chrome or Edge.
4. When the captive portal appears, connect to the `solarain-setup` Wi-Fi and enter your home Wi-Fi credentials.

### Advanced (local build)

```bash
pipx install esphome
git clone https://github.com/<your-fork>/solarain.git
cd solarain

cp firmware/secrets.yaml.example firmware/secrets.yaml
# edit firmware/secrets.yaml — Wi-Fi SSID/password, OTA password
# edit firmware/substitutions.yaml — lat/lon, tank dims, zone volumes

esphome run firmware/solarain.yaml
```

---

## 4. Configure your garden

Open `firmware/substitutions.yaml` and set, at minimum:

- `latitude`, `longitude` — your coordinates (whole degrees is fine).
- `timezone` — e.g. `Europe/London`.
- `tank_capacity_l`, `tank_full_mm`, `tank_empty_mm` — measure from the sensor face to the water surface when the tank is full and when it's empty.
- `battery_chemistry` — `lead_acid` or `lifepo4`.
- `zone_1_name`, `zone_1_base_litres`, `zone_1_window_start`, `zone_1_window_end`.
- Same for `zone_2_*`.

Everything else has sensible UK-vegetable defaults — you can tune from the Home Assistant UI later without reflashing.

---

## 5. Connect to Home Assistant (optional)

1. Home Assistant's ESPHome integration will auto-discover the device on the network. Click **Configure → Add**.
2. In the ESPHome dashboard, you'll see every sensor, switch and number entity listed above.
3. Copy the contents of [`home-assistant/dashboard.yaml`](home-assistant/dashboard.yaml) into a new Lovelace dashboard to get the pre-built garden view (tank, battery, solar today, per-zone water delivered, manual override buttons).

---

## 6. Verify it's working

1. Visit `http://solarain.local` in a browser on the same Wi-Fi.
2. Tank %, battery voltage, solar watts, and both zone flow rates should be live.
3. Toggle `pump_zone_1` manually — you should hear the relay click, the pump should run, and `flow_zone_1_lpm` should climb within a couple of seconds.
4. Toggle it off — confirm the flow drops to zero.
5. Within 30 seconds of boot, `rain_next_12h_mm` and `et0_today_mm` should populate (Open-Meteo fetch).

---

## 7. Troubleshooting

| Symptom | Likely cause |
|---|---|
| No Wi-Fi / can't find `solarain.local` | Captive portal on `solarain-setup` SSID didn't finish — power-cycle and reconnect. |
| Tank reads `nan` or always 0 mm | JSN-SR04T isn't in Mode 2 — bridge the **R19** solder pad on the sensor's control board. |
| Flow meter stuck at 0 L/min while pump runs | Missing 10 kΩ pull-up to 3.3 V on GPIO34/35, or meter installed backwards (the arrow points in the direction of flow). |
| Relay clicks but pump doesn't run | 12 V isn't reaching the pump — relay common/NO swapped, or the battery fuse is blown. |
| Solar power always reads 0 W | INA219 shunt wired backwards, or you've got the two INA219 boards mapped to the wrong addresses — swap `solar_addr` / `battery_addr` in `substitutions.yaml`. |

For anything else, open an issue with the device log from `http://solarain.local/log`.
