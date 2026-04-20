# Bill of Materials

Approximate UK prices as of 2026-04. Links are to representative products, not endorsements.

## Core electronics (~£30)

| Qty | Part | Notes | Approx. |
|---|---|---|---|
| 1 | ESP32 DevKitC V4 | Or ESP32-S3-DevKitC — same firmware, swap pins if needed | £6 |
| 2 | INA219 breakout | Solder the `A0` jumper on one so they're at 0x40 and 0x41 | £3 ea |
| 1 | JSN-SR04T-2.0 | Waterproof ultrasonic, must be Mode 2 (UART) — bridge the R19 pad | £7 |
| 1 | 2-channel 5 V relay module | Opto-isolated, active-low inputs | £4 |
| 1 | LM2596 12 V → 5 V buck converter | Trim to exactly 5.0 V before connecting the ESP32 | £2 |
| 1 | Bi-directional level shifter (4-channel) | Or two resistor dividers for 5 V → 3.3 V on the JSN-SR04T TX | £2 |
| 1 | Waterproof enclosure + cable glands | IP65 minimum | £10 |
| — | Jumper wires, terminal blocks, heat-shrink | Call it a fiver of consumables | £5 |

## Flow & plumbing (~£15 per zone)

| Qty | Part | Notes | Approx. |
|---|---|---|---|
| 1–2 | YF-S201 hall-effect flow meter | ½" BSP, pulses ~450/L, 7.5 Hz per L/min | £4 ea |
| — | ½" BSP barbed fittings, hose clips | Match your hose diameter | £5 |
| — | 13 mm irrigation hose, dripper line / soaker | Length depends on your bed | £10 |
| 1 | Inline strainer | Between tank and pump inlet — protects the diaphragm | £5 |

## Power & water (user-dependent)

| Part | Notes |
|---|---|
| 2× 20 W 12 V solar panels | Or whatever you have. Firmware handles more than 20 W via the INA219's current range setting. |
| Solar charge controller | PWM ≥ 5 A is fine; MPPT (e.g. Victron 75/10) gets more watts in cloudy UK weather. |
| 12 V battery, ≥ 20 Ah | Lead-acid (cheap) or LiFePO₄ (lighter, better cycle life). Set `battery_chemistry` in substitutions.yaml. |
| 12 V diaphragm pump | SEAFLO 33-series is the usual cheap pick (~3 L/min @ 40 PSI). |
| Rain tank | Any size. You'll drill a hole in the lid for the JSN-SR04T. |

## Tools

- Soldering iron + solder
- Wire strippers
- Multimeter (strongly recommended for first-time commissioning)
- USB-C or micro-USB cable (matching your ESP32 board)
