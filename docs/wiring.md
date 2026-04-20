# Wiring

## Pinout

| Pin | Direction | Connected to | Notes |
|---|---|---|---|
| `GPIO21` | I²C SDA | INA219 #1 SDA, INA219 #2 SDA | |
| `GPIO22` | I²C SCL | INA219 #1 SCL, INA219 #2 SCL | |
| `GPIO16` | UART RX2 | JSN-SR04T TX (via 5 V→3.3 V level shifter or `10k/20k` divider) | Must be in Mode 2 (UART) — bridge the R19 pad. |
| `GPIO17` | UART TX2 | JSN-SR04T RX (via level shifter) | |
| `GPIO26` | Output | Relay IN1 | Active-low (configured `inverted: true`). |
| `GPIO27` | Output | Relay IN2 | Active-low. |
| `GPIO34` | Input-only | YF-S201 zone 1 signal | 10 kΩ pull-up to 3.3 V required. |
| `GPIO35` | Input-only | YF-S201 zone 2 signal | Same. |
| `5V`    | Power | Relay board VCC, INA219 VS, JSN-SR04T VCC (via 5 V rail), flow-meter pull-ups (via 3.3V) | |
| `3V3`   | Power | Flow-meter pull-ups only | |
| `GND`   | — | Common ground | All modules must share ground with the ESP32 and the 12 V battery negative. |

## Power flow

```
Battery 12V+ ─┬─► Charge controller load output
              │
              ├─► LM2596 buck (trim to 5.0 V) ─► ESP32 5V pin
              │                              ─► Relay board VCC
              │
              └─► Relay COM pin (one per zone)
                  Relay NO pin ─► Pump +
                  Pump − ──────► Battery 12V−
```

The ESP32 must **never** source the pump current. The 12 V rail goes from the battery → through the relay contacts → to the pump. The ESP32 only drives the relay coil on the control side.

## JSN-SR04T mode selection

The JSN-SR04T ships in Mode 1 (continuous serial) by default. For ESPHome's `jsn_sr04t` platform, you need **Mode 2 (triggered serial)**:

1. Turn the module over.
2. Find the two solder pads labelled `R19` (or `mode`).
3. Bridge them with a small blob of solder.

If `tank_distance` publishes `nan` or always reads zero, this pad is the first thing to check.

## Level shifting

The JSN-SR04T's TX pin sits at 5 V idle, which the ESP32 tolerates briefly but is not rated for long-term. Two options:

- **Proper:** a 4-channel bi-directional level shifter (BSS138-based), 5 V side → sensor, 3.3 V side → ESP32.
- **Good enough:** a resistor divider on the 5 V → 3.3 V direction only. `10 kΩ` from sensor TX to ESP32 RX, `20 kΩ` from ESP32 RX to GND. Sensor RX is driven directly from the 3.3 V ESP32 TX and is happy with that level.

## Flow meters

The YF-S201 has three wires: `+5V` red, `GND` black, `signal` yellow. The signal line is open-collector — it needs a pull-up. Wire it like this:

```
YF-S201 signal ──┬── ESP32 GPIO34 (or 35)
                 │
               10 kΩ
                 │
                3.3V
```

Mount it with the flow-direction arrow pointing away from the pump, into the irrigation hose.
