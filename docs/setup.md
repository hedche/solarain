# Setup — long form

See [SETUP.md](../SETUP.md) at the repo root for the short version. This page fills in extra detail.

## Installing ESPHome locally

```bash
pipx install esphome        # or: python3 -m pip install --user esphome
esphome version             # should be ≥ 2025.7.0
```

`esphome run firmware/solarain.yaml` compiles, flashes over USB, and opens a live log. If the device is already on Wi-Fi, pass `--device OTA` to push over the network instead.

## First-time Wi-Fi onboarding

If you haven't filled in `firmware/secrets.yaml` before flashing, the device will fall back to hosting its own access point:

- SSID `solarain-setup`
- password from `ap_password` in secrets (default `solarainsetup`)

Join it with a phone, navigate to `http://192.168.4.1`, and enter your home Wi-Fi credentials. The device reboots onto your network and registers itself with mDNS as `solarain.local`.

## Home Assistant

The ESPHome integration in HA (Settings → Devices & Services → ESPHome) auto-discovers any ESPHome device on the network. You'll be prompted for the API encryption key the first time — copy it from your local `firmware/secrets.yaml` (`api_encryption_key`).

Once added, every entity listed in `firmware/packages/sensors.yaml`, `weather.yaml`, and `irrigation.yaml` becomes visible under the device page.

Import the example Lovelace dashboard:

1. Settings → Dashboards → Add dashboard → Start with empty dashboard.
2. Edit → Raw configuration editor.
3. Paste the contents of `home-assistant/dashboard.yaml`.

## Updating firmware over the air

### From Home Assistant

HA's ESPHome integration exposes an Update entity. Point it at the GitHub release (`https://github.com/<your-fork>/solarain/releases/latest/download/<device>.ota.bin`) and HA will handle the push.

### From the device's own web UI

Visit `http://solarain.local` → **Firmware** tab → upload the `*.ota.bin` from the release. This route requires `ota.password` from your secrets.

### From a local build

```bash
esphome run firmware/solarain.yaml --device solarain.local
```

## Calibrating the tank

Measure once, when the tank is full and when it's empty (or at its lowest safe level):

- With the tank at its highest level, read `tank_distance` off the web UI. Set `tank_full_mm` to that value.
- Drain the tank to its lowest usable level, read `tank_distance` again, and set `tank_empty_mm` to that.
- `tank_capacity_l` is the nominal capacity printed on the tank.

Redeploy the firmware — the `tank_level_pct` and `tank_litres` template sensors will recalibrate automatically.

## Calibrating the flow meter

The YF-S201's nominal calibration is `pulses / 7.5 = L/min` (≈ 450 pulses per litre). For precise dosing, calibrate against a measured jug:

1. Note `water_delivered_zone_1_l` on the web UI.
2. Run the pump until exactly 10 L has drained into a bucket.
3. Note the new `water_delivered_zone_1_l`. If it reports `9.6 L` for a real `10 L`, multiply the `/ 7.5f` divisor in `firmware/packages/sensors.yaml` by `9.6 / 10.0 = 0.96`.
