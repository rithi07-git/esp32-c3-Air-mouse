# ESP32-C3 Bluetooth Air Mouse

A wireless mouse controlled by hand motion, using an ESP32-C3 Mini and an MPU6500 gyroscope.

![Wiring diagram](docs/wiring.png)

## Parts
- ESP32-C3 Mini (diagram shows the SuperMini layout; follow your board's printed pin labels)
- MPU6500 module (MPU6050 also works)
- 2 push buttons
- Jumper wires, USB cable

## Wiring
| ESP32-C3 | Connects to |
|---|---|
| 3.3V | MPU6500 VCC |
| GND | MPU6500 GND, one terminal of each button |
| GPIO 6 | MPU6500 SDA |
| GPIO 7 | MPU6500 SCL |
| GPIO 4 | Left button (B1), other terminal |
| GPIO 5 | Right button (B2), other terminal |

## Setup
1. In Arduino IDE, install the **esp32** board package (3.x).
2. Install **HijelHID_BLEMouse** and **NimBLE-Arduino** from Library Manager.
3. Select **ESP32C3 Dev Module** and set **USB CDC On Boot: Enabled**.
4. Upload `AirMouse/AirMouse.ino`.
5. Keep the mouse still while it calibrates, then pair with **ESP32 Air Mouse**.

## Controls
| Action | Result |
|---|---|
| Move your hand | Move cursor |
| Tap B1 / B2 | Left / right click |
| Hold B1 and move | Drag |
| Press both together and hold, tilt | Scroll; return to level to stop |

## Tuning (top of the sketch)
| Problem | Change |
|---|---|
| Cursor too slow or fast | `CURSOR_SPEED` |
| Hard to aim at small items | Lower `SLOW_GAIN` |
| Cursor shaky | Raise `SMOOTHING` or `DEADZONE` |
| Wrong direction | `INVERT_X`, `INVERT_Y`, `INVERT_SCROLL` |
| Scroll too slow or fast | `SCROLL_RATE` |

## Battery power (optional)
![Battery wiring diagram](docs/wiring_battery.png)

| From | To |
|---|---|
| Battery + / − | TP4056 B+ / B− |
| TP4056 OUT+ | Switch, then ESP32-C3 5V pin |
| TP4056 OUT− | ESP32-C3 GND |

- Use a TP4056 module **with protection** (it has OUT+ and OUT− pads).
- Turn the switch **off** before plugging USB into the ESP32, so USB 5V cannot reach the battery.
- Charge through the TP4056's USB port with the switch off.
- Many TP4056 modules charge at 1A. Use a cell rated for that (usually 1000mAh or more), or lower the module's charge current.
- Never connect the battery to the 3.3V pin.
