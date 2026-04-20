# Scheduler logic

The irrigation scheduler runs inside the ESP32, so the device keeps working if Home Assistant is down. HA is purely a dashboard — all decisions happen locally.

## Loop structure

Two background loops run in parallel (see `firmware/packages/irrigation.yaml`):

- **Scheduler loop (every 60 s)** — decides *whether* to start a zone.
- **Supervisor loop (every 2 s)** — decides *when to stop* a running zone and enforces safety interlocks.

## Scheduler loop

For each zone, the scheduler checks in order:

1. **Auto mode on?** — `auto_schedule_enabled` switch (HA-visible kill switch).
2. **Inside the watering window?** — `zone_N_window_start` ≤ now ≤ `zone_N_window_end`.
3. **Tank level OK?** — `tank_level_pct ≥ tank_min_pct` (default 15 %).
4. **Battery OK?** — `battery_soc_pct ≥ battery_min_soc_pct` (default 40 %).
5. **Rain forecast gate** — `rain_next_12h_mm < rain_skip_next_12h_mm` (default 3 mm).
6. **Recent rain gate** — `rain_last_24h_mm < rain_skip_last_24h_mm` (default 5 mm).
7. **Cooldown** — `now − last_watered_zone_N ≥ zone_N_min_interval_h`.
8. **Daily cap not hit** — `water_delivered_zone_N_l < zone_N_daily_cap_l`.

If every check passes, the scheduler computes a **target volume** in litres:

```
et0_scale = clamp(et0_today_mm / et0_reference_mm, et0_scale_min, et0_scale_max)
target_l  = zone_N_base_litres × et0_scale
```

`et0_reference_mm` defaults to `3.5` mm — roughly a UK growing-season average daily ET₀. On a hot dry day ET₀ runs 5+ mm and the system gives more water; on an overcast day it gives less. `et0_scale_min` / `et0_scale_max` bracket the multiplier so we never wildly over- or under-deliver on an extreme forecast.

The relay turns on, the starting value of `water_delivered_zone_N_l` is stashed in a global, and control passes to the supervisor loop.

## Supervisor loop

Every 2 s, for each zone whose pump is on, the supervisor:

- Shuts off if the **hard watchdog** hits (`pump_max_on_s`, default 600 s).
- Shuts off and raises the `dry_run_alarm` if the pump has been on for more than 20 s and the flow meter still reads `< 0.3 L/min` (pump fault, intake blocked, or tank genuinely dry).
- Shuts off when `water_delivered_zone_N_l - start ≥ target_l` (normal completion).
- Shuts off immediately if `tank_low_alarm` or `battery_low_alarm` go true, regardless of who turned the pump on (including manual override in HA).

`on_turn_off` on the relay stamps `zone_N_last_watered_ts` in persisted storage, so the cooldown survives reboots.

## Tuning from Home Assistant

Every threshold is a `number` entity in HA — no reflash required to adjust:

- `tank_min_pct`, `battery_min_soc_pct`
- `rain_skip_next_12h_mm`, `rain_skip_last_24h_mm`
- `et0_reference_mm`, `et0_scale_min`, `et0_scale_max`
- `zone_N_base_litres`, `zone_N_min_interval_h`, `zone_N_daily_cap_l`

Watering windows (`zone_N_window_start`, `zone_N_window_end`) and `pump_max_on_s` are compile-time substitutions — change them in `firmware/substitutions.yaml` and redeploy via OTA.
