# Bill of Materials (BOM)

## MVP – Smart Blind Stick

| Ref | Component | Recommended part / spec | Qty | Notes |
|---|---|---|---:|---|
| U1 | MCU | ATmega328P-AU (TQFP-32) | 1 | Custom PCB main controller |
| U2 | 5V Regulator (boost) | MT3608 boost module (or TPS61023 on-board) | 1 | 3.7V battery -> 5V rail |
| U3 | Li-ion charger | TP4056 module with protection (DW01A+FS8205) | 1 | USB 5V charging |
| J1 | Ultrasonic sensor | HC-SR04 (indoor) / JSN-SR04T (outdoor, waterproof) | 1 | 4-pin: VCC, TRIG, ECHO, GND |
| M1 | Vibration motor | 3V coin ERM vibration motor (10mm) | 1 | Driven via MOSFET |
| Q1 | MOSFET | AO3400 N-MOSFET (SOT-23) | 1 | Low-side motor driver |
| D1 | Flyback diode | SS14 / 1N5819 (SMA) | 1 | Across motor |
| BZ1 | Buzzer | 5V active buzzer, 12mm | 1 | Optional audible alert |
| Q2 | Buzzer driver (optional) | S8050 / 2N2222 (SOT-23/TO-92) | 1 | If MCU pin can't drive directly; add 1k base R |
| SW1 | Power switch | SPDT/ SPST slide switch, rated >=1A | 1 | Main power |
| SW2 | Mode switch | SPST mini slide/tactile switch | 1 | Vibrate / Vibrate+Buzzer |
| SW3 | Reset button | 6x6mm tactile push button | 1 | MCU reset |
| Y1 | Crystal | 16 MHz HC49S or 3225 SMD | 1 | MCU clock |
| C1,C2 | Crystal caps | 22pF, 0603/0805 | 2 | For crystal |
| C3-C6 | Decoupling caps | 100nF (0.1uF), 0603/0805 | 4 | Near VCC/AVCC/AREF |
| C7 | Bulk cap | 10uF-100uF electrolytic/tantalum | 1 | Power rail stability |
| R1,R2 | Resistor | 10kΩ | 2 | RESET pull-up, mode pull-up (or use internal) |
| R3 | Resistor | 1kΩ | 1 | MOSFET gate / buzzer base |
| R4 | Resistor | 330Ω | 1 | Status LED |
| R5,R6 | Resistor (battery divider) | 100kΩ + 100kΩ (or 100k+47k per range) | 2 | Battery level to ADC (scale to <=5V) |
| LED1 | Status LED | 3mm/5mm or 0805 LED (green) | 1 | Power/status |
| J2 | Battery connector | JST-PH 2.0 2-pin | 1 | 18650 holder leads |
| J3 | Programming header | 1x6 pin header (FTDI style: DTR, RX, TX, VCC, CTS, GND) | 1 | UART programming |
| J4 | ISP header | 2x3 pin header | 1 | AVR ISP (MOSI/MISO/SCK/RESET/VCC/GND) |
| J5 | I2C expansion (optional) | 1x4 header (VCC,GND,SDA,SCL) | 1 | Future sensors |
| BT1 | Battery | 18650 Li-ion 3.7V 2200-3000mAh (protected cell preferred) | 1 | Main power |
| BH1 | Battery holder | 18650 holder | 1 | Mount in handle/enclosure |
| F1 | Fuse (recommended) | 1A resettable polyfuse (1206) | 1 | Battery protection |
| - | Enclosure | ABS project box (approx 80x50x25mm) | 1 | Near handle |
| - | Cane body | White cane / walking stick with rubber tip | 1 | Base |
| - | Mounting | Zip ties, M3 screws, sensor bracket | 1 set | Mount module |
| - | Wire | 22-26 AWG silicone/stranded | 1 set | Internal wiring |

## Optional add-ons
| Ref | Component | Spec | Qty | Purpose |
|---|---|---|---:|---|
| J6 | 2nd ultrasonic sensor | HC-SR04 / JSN-SR04T | 1 | Head-level obstacle detection (angled up) |
| U4 | Moisture sensor probes | 2x stainless probes + comparator/module | 1 | Puddle/wet surface detection |
| LED2 | High-brightness LED | 5mm white LED + 100Ω | 1 | Night visibility |
| U5 | GPS module | NEO-6M (UART) | 1 | Location (needs more MCU resources; consider ESP32 variant) |
| U6 | GSM module | SIM800L | 1 | SOS SMS (ESP32 variant recommended) |

## Notes
- If using a **bare ATmega328P-AU**, you need the crystal, caps, RESET pull-up, and ISP/UART headers (included above).
- If you prototype first with an **Arduino Nano module**, you can skip U1/Y1/C1/C2/R1/SW3/J3/J4 and plug the Nano into headers.
- Prefer **waterproof JSN-SR04T** for outdoor use. HC-SR04 is fine for indoor prototyping.