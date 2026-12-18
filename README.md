# Smart Blind Stick (Sensor Walking Stick) – Prototype

A prototype concept for a **smart walking stick for blind/low-vision users**. It detects obstacles ahead using an ultrasonic sensor and alerts the user through **vibration** (primary) and an optional **buzzer**.

> Prototype concept image: `images/prototype.svg` (fallback diagram).  
> If you generated a PNG concept image, save it as `images/prototype.png`.

![Prototype concept](images/prototype.svg)

## What it does (MVP)
- Detects obstacles in front (ultrasonic distance sensing).
- Alerts with vibration; buzzer optional (mode switch).
- Rechargeable battery with USB charging.
- Simple tactile controls (power, mode).
- Still works as a normal cane if electronics are off.

## Repo contents
- `docs/pinout-gpio.md` – **Full ATmega328P-AU pinout (every pin) + project GPIO mapping** and Arduino Nano mapping.
- `docs/custom-pcb.md` – Custom PCB design details (schematic blocks, connectors, layout rules, bring-up).
- `docs/bom.md` – Bill of materials (MVP + optional add-ons).
- `images/prototype.svg` – Prototype concept diagram.

## Quick specs (proposed)
| Item | Spec |
|---|---|
| MCU | ATmega328P-AU (Arduino-compatible) |
| Sensor | HC-SR04 (indoor) / JSN-SR04T waterproof (outdoor) |
| Alerts | Coin vibration motor (PWM) + 5V active buzzer |
| Power | 1x 18650 Li-ion, TP4056 charger, 5V boost (MT3608) |
| Controls | Power switch, mode switch |
| Detection range | ~2–200 cm (tunable in firmware) |

## How the alert behaves (suggested)
- **> 100 cm:** no alert
- **60–100 cm:** slow vibration pulse
- **30–60 cm:** faster vibration
- **< 30 cm:** continuous vibration (+ buzzer in loud mode)

## Safety notes
- Use a TP4056 module **with protection** (over-charge/discharge). Do not charge unattended.
- Insulate battery connections; add a fuse (e.g., 1A resettable) for safety.
- The cane must remain mechanically safe and usable without electronics.
- This is a prototype concept — test thoroughly before real-world use.

## License
MIT (see `LICENSE` if added).