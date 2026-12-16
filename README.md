# 🔐 Air-Gapped 2FA Access Control & Audit System

Autonomous physical access control prototype engineered with an **air-gapped architecture** (zero network/Wi-Fi/cloud exposure), **two-factor physical authentication (RFID + PIN)**, **anti-brute-force lockout**, **passage-aware auto-lock**, and **real-time audit logging in Python**.

---

## 🎯 Engineering Problem & Motivation

Connected smart locks and IoT access controllers often expand the attack surface through wireless interfaces, external cloud dependencies, or network outages.

This project explores **security by design** for restricted physical spaces (such as server rooms, network racks, or private rooms) by keeping authentication and actuation **100% local**, deterministic, and auditable.

---

## 🏗️ System Architecture

The system is split into two complementary layers:

1. **Embedded Firmware (`C++` on Arduino UNO)**
   - **Finite State Machine (FSM):** Organizes execution across explicit states (`IDLE`, `AWAITING_PIN`, `ACCESS_GRANTED`, `LOCKOUT`).
   - **Non-Blocking Timing:** Uses `millis()` instead of blocking `delay()` loops to keep sensor polling, timers, and status transitions responsive.
   - **Two-Factor Authentication (2FA):** Requires an authorized RFID tag (`MFRC522`) followed by a valid numeric PIN (`4x4 Keypad`).
   - **Anti-Brute-Force Protection:** Enforces a temporary lockout and audible/visual alarm after consecutive failed attempts.
   - **Passage & Auto-Lock Logic:** Uses an ultrasonic distance sensor (`HC-SR04`) to detect movement/passage and return the servo lock (`SG90`) to the locked state automatically (or after a timeout).
   - **Structured Telemetry:** Emits machine-readable event logs over Serial (`9600 baud`) without logging plaintext credentials.

2. **Desktop Audit Logger (`Python` via Serial/USB)**
   - Reads real-time events from the USB serial port.
   - Appends timestamped records (`audit_log.csv`) for local operational traceability.

---

## 🧩 Bill of Materials (BOM)

- **1x** Arduino UNO + USB Cable
- **1x** RFID Reader Module (`MFRC522`, 13.56 MHz) + Tag/Card
- **1x** 4x4 Matrix Keypad
- **1x** Micro Servo Motor (`SG90`)
- **1x** Ultrasonic Sensor (`HC-SR04`)
- **2x** LEDs (1x Green, 1x Red) + **2x** Resistors (220 Ω – 330 Ω)
- **1x** Buzzer
- **1x** Breadboard + Jumper Wires (Male-Male / Male-Female)
- **Optional (Audit Logger):** Python 3.x with `pyserial`

> ⚠️ **Power Note:** The **MFRC522** module operates on **3.3V**. Connect its `3.3V` pin exclusively to the Arduino `3.3V` rail—never to `5V`.

---

## 🔌 Pinout Reference

### RFID MFRC522 (SPI)
| MFRC522 Pin | Arduino UNO Pin | Notes |
| :--- | :---: | :--- |
| `3.3V` | `3.3V` | Regulated 3.3V supply |
| `GND` | `GND` | Common ground |
| `RST` | `D9` | Reset |
| `SDA (SS)` | `D10` | SPI Slave Select |
| `MOSI` | `D11` | SPI MOSI |
| `MISO` | `D12` | SPI MISO |
| `SCK` | `D13` | SPI Clock |

### 4x4 Matrix Keypad
| Keypad Pin | Arduino UNO Pin | Role |
| :---: | :---: | :--- |
| Pin 1 | `D8` | Row 1 |
| Pin 2 | `D7` | Row 2 |
| Pin 3 | `D6` | Row 3 |
| Pin 4 | `D5` | Row 4 |
| Pin 5 | `D4` | Column 1 |
| Pin 6 | `D3` | Column 2 |
| Pin 7 | `D2` | Column 3 |
| Pin 8 | `A0` | Column 4 (analog pin used as digital I/O) |

### Actuators, Sensor & Indicators
| Component | Pin / Lead | Arduino UNO Pin | Role |
| :--- | :---: | :---: | :--- |
| **HC-SR04** | `TRIG` | `A1` | Ultrasonic trigger |
| **HC-SR04** | `ECHO` | `A2` | Ultrasonic echo |
| **SG90 Servo** | Signal | `A3` | Lock bolt position control |
| **Green LED** | Anode (via resistor) | `A4` | Ready / Unlocked indicator |
| **Red LED** | Anode (via resistor) | `A5` | Denied / Lockout indicator |
| **Buzzer** | Positive (`+`) | `D1` *(or `D2` if using 3 keypad columns)* | Audio feedback & alarm |

*(Note: If a buzzer is wired to `D1 (TX)`, disconnect that jumper during sketch upload and reconnect afterward).*

---

## 🚀 Roadmap & Next Steps

- [x] Repository architecture & pinout specification
- [ ] Hardware validation (RFID UID capture & keypad matrix test)
- [ ] C++ firmware with FSM, `millis()` timers, anti-brute-force lockout & auto-lock
- [ ] Python serial audit logger (`audit_log.csv`)
- [ ] Bench demonstration video & LinkedIn technical post

---

## 👩‍💻 Author

**Maria Luiza Tripudi Cruz** — Computer Engineering Undergraduate  
GitHub: [@MaTripudi](https://github.com/MaTripudi)
