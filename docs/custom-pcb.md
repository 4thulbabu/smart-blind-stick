# Custom PCB Design (Smart Blind Stick)

This document describes a custom PCB for the smart blind stick. Two build options:
- **Option A (recommended for prototype):** PCB carrier/breakout for an **Arduino Nano module** + connectors + motor driver + power. Easiest.
- **Option B (custom single-board):** **ATmega328P-AU** on-board with crystal, programming headers, power, and drivers. Fully custom.

The pin mapping in `pinout-gpio.md` applies to both.

---

## 1) System block diagram (logical)

```
[18650 Li-ion] -> [TP4056 Charger/Protect] -> [Power Switch] -> [MT3608 5V Boost] -> +5V Rail
                                                              -> [Battery Divider] -> MCU A0

[Ultrasonic Sensor HC-SR04/JSN-SR04T] <-> MCU (D2 TRIG, D3 ECHO)
[Mode Switch] -> MCU D6 (pull-up)
[MCU D5 PWM] -> [MOSFET Driver] -> [Vibration Motor] (with flyback diode)
[MCU D4] -> [Buzzer]
[MCU D8] -> [Status LED]
[UART Header] <-> MCU (RX/TX/DTR)  (programming/debug)
[ISP Header]  <-> MCU (MOSI/MISO/SCK/RESET/VCC/GND)
[I2C Header]  <-> MCU (SDA/SCL) (expansion)
```

---

## 2) Schematic blocks (what to draw in your EDA tool)

### Block A – MCU (ATmega328P-AU) [Option B]
- ATmega328P-AU (U1)
- VCC (pin 4,6) -> +5V, GND (pin 3,5,21) -> GND
- AVCC (pin 18) -> +5V through 10uH ferrite bead; 100nF to GND
- AREF (pin 20) -> 100nF to GND
- 100nF decoupling caps close to pin 4 and pin 18
- 16MHz crystal (Y1) across PB6 (pin 7) and PB7 (pin 8)
- 22pF from each crystal leg to GND
- 10k pull-up from RESET (pin 29 / PC6) to +5V
- Reset tactile button from RESET to GND
- Optional: 100nF series cap from DTR (FTDI header) to RESET for auto-reset programming

### Block B – Power
- Battery connector J2 (JST-PH) -> TP4056 B+/B-
- TP4056 OUT+ -> Power switch SW1 -> MT3608 VIN+ (or direct 5V rail if using 5V power bank module)
- MT3608 VOUT+ -> +5V rail, common GND
- 100uF bulk cap on +5V rail
- 1A polyfuse in series with battery positive (recommended)
- Battery sense divider: 100k from BAT+ to A0 node, 100k from A0 node to GND (ratio 1/2). Add 100nF from A0 to GND for filtering.

### Block C – Ultrasonic sensor connector
- J1 4-pin header: `VCC, TRIG, ECHO, GND`
- TRIG <- PD2
- ECHO -> PD3 (direct at 5V; include optional footprint for divider resistors R7/R8 if 3.3V MCU variant used)
- VCC -> +5V, GND -> GND

### Block D – Vibration motor driver
- Q1 AO3400 (N-MOSFET), SOT-23
- Gate <- PD5 through 1k resistor (R3); 100k pull-down gate-to-GND (optional, prevents floating at boot)
- Drain -> motor (-); motor (+) -> +5V
- D1 SS14 flyback diode across motor (cathode to +5V)
- M1 coin vibration motor (2 pads/wires)

### Block E – Buzzer
- BZ1 5V active buzzer: (+) -> +5V switched or directly driven
- Simple: BZ1 (-) to NPN collector (S8050), emitter GND, base <- PD4 via 1k; or use a small MOSFET like AO3400.
- Alternatively (low-current buzzer): drive directly from PD4 with a 100Ω series resistor (check buzzer current; safer to use transistor).

### Block F – Switches & indicators
- SW1 power switch in battery/boost line
- SW2 mode switch: one side to PD6, other to GND (use MCU internal pull-up)
- LED1 status: PD8 -> 330Ω -> LED -> GND

### Block G – Connectors
- J3 UART/FTDI 1x6: `DTR, RXD, TXD, VCC, CTS/GND, GND` (match common FTDI adapter)
- J4 ISP 2x3: `MISO, VCC, SCK, MOSI, RESET, GND`
- J5 I2C 1x4: `VCC, GND, SDA, SCL`
- J6 (optional) 2nd ultrasonic 4-pin header

---

## 3) Suggested netlist summary (key nets)
| Net | Connects |
|---|---|
| +5V | Boost OUT+, MCU VCC/AVCC, sensor VCC, buzzer+, motor+, pull-ups, headers |
| GND | Common ground all modules |
| BAT+ | Battery + to TP4056 B+, fuse, divider top |
| TRIG | PD2 -> J1 pin 2 |
| ECHO | J1 pin 3 -> PD3 |
| MOTOR_PWM | PD5 -> R3 -> Q1 gate |
| BUZZER_EN | PD4 -> Q2 base/gate |
| MODE_SW | PD6 -> SW2 -> GND |
| BAT_SENSE | Divider midpoint -> PC0 |
| SDA/SCL | PC4/PC5 -> J5 |
| RESET | PC6 -> 10k -> +5V, SW3 to GND, ISP pin 5, DTR cap |
| TXD/RXD | PD1/PD0 -> FTDI header |

---

## 4) PCB layout guidelines
- **Board size (suggested):** 45mm x 30mm (fits small handle enclosure). 2-layer PCB is enough.
- **Placement:** keep boost converter and motor driver away from analog/sensor traces; place MCU central.
- **Decoupling:** 100nF caps as close as possible to MCU VCC/AVCC pins.
- **Ground:** solid ground pour on bottom layer; stitch with vias.
- **Power traces:** >= 0.8mm for battery/5V/motor lines; 0.3mm for signals.
- **Mounting holes:** 2x M3 holes.
- **Connectors at edges:** battery, sensor, switch, USB/charger accessible.
- **Sensor cable:** use a keyed connector (JST-XH 4-pin) so it can't be reversed.
- **Keep-out:** no components under mounting screw heads.

## 5) Recommended EDA & manufacturing
- **EDA:** KiCad (free) or EasyEDA.
- **Layers:** 2-layer, 1.6mm FR-4, 1oz copper.
- **Fab:** JLCPCB / PCBWay (prototype 5 pcs is cheap).
- **Assembly:** hand-solder TQFP-32 (or use 0603/0805); alternatively use LCSC/JLC assembly for SMD parts.

## 6) Bring-up / test checklist
1. Visual inspection (no shorts, correct polarity).
2. Power test without MCU: check 5V rail is ~5.0V, no overheating.
3. Flash blink test via ISP/UART bootloader.
4. Test sensor readings over serial.
5. Test motor PWM and buzzer.
6. Test mode switch and battery sense.
7. Mount on cane, calibrate distance thresholds.
8. Run 30-min soak test (check heat, battery drain).

## 7) Firmware interface (for later implementation)
- Read ultrasonic: trigger D2 HIGH 10us, measure echo pulse on D3.
- Map distance to PWM duty on D5 (closer = stronger/faster).
- Read D6 for mode; enable buzzer on D4 when in loud mode and distance < threshold.
- Read A0 for battery voltage; blink LED pattern when low.
- Suggested loop rate: 10-20 Hz (50-100 ms). 

## 8) Mechanical mounting (cane)
- Enclosure near handle for balance.
- Sensor 10–15 cm above tip, facing forward, slight downward tilt (~5-10°) to avoid missing low obstacles but not trigger on ground.
- Use rubber gasket/heatshrink on sensor connector for outdoor use.
- Strain relief for all wires.