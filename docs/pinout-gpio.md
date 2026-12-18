# Pinout & GPIO Mapping (Every Pin)

This project uses an **ATmega328P-AU (TQFP-32)** for the custom PCB. The mapping is Arduino-compatible.

## 1) Project GPIO mapping (used by the smart stick)

| MCU Pin | Port/Pin | Arduino name | Direction | Function in this project | Connected to | Notes |
|---:|---|---|---|---|---|---|
| 32 | PD2 | D2 | Output | `ULTRASONIC_TRIG` | HC-SR04/JSN-SR04T TRIG | 10us trigger pulse |
| 1 | PD3 | D3 | Input | `ULTRASONIC_ECHO` | HC-SR04 ECHO (via divider if 5V echo) | Use 5V-tolerant input; JSN-SR04T is 3.3-5V compatible |
| 9 | PD5 | D5 (PWM) | Output (PWM) | `MOTOR_PWM` | AO3400 MOSFET gate (via 1k) | PWM for vibration intensity |
| 2 | PD4 | D4 | Output | `BUZZER` | Buzzer / buzzer driver | HIGH = buzzer on |
| 10 | PD6 | D6 | Input (pull-up) | `MODE_SWITCH` | Mode switch to GND | LOW = buzzer enabled mode |
| 12 | PB0 | D8 | Output | `STATUS_LED` | LED + 330Ω to GND | Power/heartbeat |
| 23 | PC0 | A0 | Analog Input | `BATTERY_SENSE` | Battery divider output | Reads battery voltage (scaled) |
| 27 | PC4 | A4 / SDA | I/O | `I2C_SDA` (expansion) | I2C header | Future sensors |
| 28 | PC5 | A5 / SCL | I/O | `I2C_SCL` (expansion) | I2C header | Future sensors |
| 30 | PD0 | D0 / RX | Input | `UART_RX` | FTDI header TX | Programming/debug |
| 31 | PD1 | D1 / TX | Output | `UART_TX` | FTDI header RX | Programming/debug |
| 29 | PC6 | RESET | Input | `RESET` | Reset button to GND, 10k pull-up to VCC | Active LOW |
| 15 | PB3 | D11 / MOSI | I/O | `ISP_MOSI` | ISP header | Programming |
| 16 | PB4 | D12 / MISO | I/O | `ISP_MISO` | ISP header | Programming |
| 17 | PB5 | D13 / SCK | I/O | `ISP_SCK` | ISP header | Programming |
| 7 | PB6 | XTAL1 | - | `XTAL1` | 16MHz crystal + 22pF | Clock |
| 8 | PB7 | XTAL2 | - | `XTAL2` | 16MHz crystal + 22pF | Clock |
| 20 | AREF | AREF | - | `AREF` | 100nF to GND (optional) | Analog reference |
| 18 | AVCC | AVCC | Power | `AVCC` | +5V via LC filter (10uH + 100nF) | ADC power |

### Reserved/unused (available for add-ons)
| Pin | Port/Pin | Arduino name | Suggested use |
|---:|---|---|---|
| 11 | PD7 | D7 | 2nd ultrasonic TRIG (head-level) |
| 13 | PB1 | D9 (PWM) | 2nd ultrasonic ECHO / buzzer PWM |
| 14 | PB2 | D10 (PWM/SS) | Spare / SPI CS |
| 24 | PC1 | A1 | Water sensor input |
| 25 | PC2 | A2 | Spare analog |
| 26 | PC3 | A3 | Spare analog |
| 19 | ADC6 | A6 | Spare analog (TQFP only, no digital) |
| 22 | ADC7 | A7 | Spare analog (TQFP only, no digital) |

---

## 2) ATmega328P-AU (TQFP-32) – FULL pinout (every pin)

| TQFP Pin # | Port / MCU function | GPIO? | Primary functions | Project assignment |
|---:|---|:---:|---|---|
| 1 | PD3 | Yes | PCINT19 / OC2B / INT1 | **ULTRASONIC_ECHO (D3)** |
| 2 | PD4 | Yes | PCINT20 / XCK / T0 | **BUZZER (D4)** |
| 3 | GND | No | Ground | **GND** |
| 4 | VCC | No | Digital supply (+1.8V to +5.5V; use +5V) | **+5V** |
| 5 | GND | No | Ground | **GND** |
| 6 | VCC | No | Digital supply | **+5V** |
| 7 | PB6 | Yes* | PCINT6 / XTAL1 / TOSC1 | **XTAL1 (16MHz crystal)** (*limited as GPIO when crystal used) |
| 8 | PB7 | Yes* | PCINT7 / XTAL2 / TOSC2 | **XTAL2 (16MHz crystal)** (*limited as GPIO when crystal used) |
| 9 | PD5 | Yes | PCINT21 / OC0B / T1 | **MOTOR_PWM (D5, PWM)** |
| 10 | PD6 | Yes | PCINT22 / OC0A / AIN0 | **MODE_SWITCH (D6, input pull-up)** |
| 11 | PD7 | Yes | PCINT23 / AIN1 | Spare (reserved for 2nd sensor TRIG) |
| 12 | PB0 | Yes | PCINT0 / CLKO / ICP1 | **STATUS_LED (D8)** |
| 13 | PB1 | Yes | PCINT1 / OC1A | Spare (PWM capable) |
| 14 | PB2 | Yes | PCINT2 / SS / OC1B | Spare (SPI SS) |
| 15 | PB3 | Yes | PCINT3 / OC2A / MOSI | **ISP_MOSI (D11)** |
| 16 | PB4 | Yes | PCINT4 / MISO | **ISP_MISO (D12)** |
| 17 | PB5 | Yes | PCINT5 / SCK | **ISP_SCK (D13)** |
| 18 | AVCC | No | Analog supply for ADC | **+5V (filtered)** |
| 19 | ADC6 | Analog only | ADC channel 6 (TQFP only) | Spare analog (A6) |
| 20 | AREF | No | ADC reference | **100nF to GND** |
| 21 | GND | No | Ground | **GND** |
| 22 | ADC7 | Analog only | ADC channel 7 (TQFP only) | Spare analog (A7) |
| 23 | PC0 | Yes | PCINT8 / ADC0 | **BATTERY_SENSE (A0)** |
| 24 | PC1 | Yes | PCINT9 / ADC1 | Spare (A1 / water sensor) |
| 25 | PC2 | Yes | PCINT10 / ADC2 | Spare (A2) |
| 26 | PC3 | Yes | PCINT11 / ADC3 | Spare (A3) |
| 27 | PC4 | Yes | PCINT12 / ADC4 / SDA | **I2C_SDA (A4) expansion** |
| 28 | PC5 | Yes | PCINT13 / ADC5 / SCL | **I2C_SCL (A5) expansion** |
| 29 | PC6 | Yes* | PCINT14 / RESET | **RESET** (*GPIO only if RSTDISBL fused; not recommended) |
| 30 | PD0 | Yes | PCINT16 / RXD | **UART_RX (D0)** |
| 31 | PD1 | Yes | PCINT17 / TXD | **UART_TX (D1)** |
| 32 | PD2 | Yes | PCINT18 / INT0 | **ULTRASONIC_TRIG (D2)** |

**Totals:** 32 pins = 23 digital GPIO-capable (incl. ADC pins) + 2 analog-only (ADC6/ADC7) + 4 power + 2 crystal + 1 AREF. (GPIO availability depends on fuses/clock config as noted.)

---

## 3) Arduino Nano module mapping (if you prototype with a Nano instead of bare MCU)

| Nano Pin | MCU Port | Function in this project |
|---|---|---|
| D2 | PD2 | Ultrasonic TRIG |
| D3 | PD3 | Ultrasonic ECHO |
| D4 | PD4 | Buzzer |
| D5 | PD5 (PWM) | Vibration motor PWM |
| D6 | PD6 | Mode switch (to GND, use INPUT_PULLUP) |
| D8 | PB0 | Status LED |
| A0 | PC0 | Battery voltage sense (divider) |
| A4 | PC4 | I2C SDA (expansion) |
| A5 | PC5 | I2C SCL (expansion) |
| 5V | VCC | 5V from boost converter |
| GND | GND | Common ground |
| VIN | - | (optional) if feeding regulated 7-12V, not used in battery-boost design |
| RST | PC6 | Reset |
| 3V3 | - | Not used |

## 4) Power/connection notes
- **Common ground** is required between battery, charger, boost converter, MCU, sensor, and motor driver.
- HC-SR04 ECHO outputs 5V (OK when MCU runs at 5V). If you ever run MCU at 3.3V, use a resistor divider on ECHO.
- Add a **100nF decoupling capacitor** close to each VCC/AVCC pair.
- Battery sense divider example: 100k (to battery+) / 100k (to GND) = half voltage, so 4.2V battery reads 2.1V at A0 (safe for ADC). Adjust as needed.