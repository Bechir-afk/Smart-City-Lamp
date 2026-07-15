# 💡 Intelligent Street Lighting — Smart City IoT System

<p align="center">
  <b>A Master–Slaves IoT prototype for smart city street lighting — ESP32 master reads environmental sensors and controls multiple lamp slave nodes via MQTT, with a real-time web dashboard secured by Firebase Auth.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ESP32-IoT-blue?logo=espressif" />
  <img src="https://img.shields.io/badge/MQTT-HiveMQ-purple" />
  <img src="https://img.shields.io/badge/Firebase-Auth-orange?logo=firebase" />
  <img src="https://img.shields.io/badge/Raspberry_Pi_Pico-MicroPython-red" />
  <img src="https://img.shields.io/badge/SQLite-Database-lightgrey" />
</p>

---

## 📖 Overview

**Intelligent Street Lighting** is a multi-node IoT system designed as a Smart City prototype. A central **ESP32 Master** reads environmental data (ambient light via LDR, temperature/humidity via DHT sensor, and RFID card UIDs) and uses that data to automatically or manually control multiple **lamp slave nodes** distributed across a simulated street network.

All communication flows through the **HiveMQ MQTT broker** using a structured publish/subscribe topic hierarchy. A **web dashboard** (HTML/CSS/JS) provides real-time monitoring and manual override controls, protected by **Firebase Authentication**. All sensor readings and lamp state changes are logged to a **SQLite database** for historical analysis.

The slave nodes support two hardware configurations: pure **ESP32 slaves** (Wi-Fi + LED control in one), or a **Raspberry Pi Pico + ESP-01** pair where the Pico drives the LEDs and the ESP-01 handles Wi-Fi/MQTT via UART communication.

---

## ✨ Features

- ☀️ **Auto mode** — Master reads LDR (light sensor) and automatically turns lamps ON at night, OFF at day
- 🔦 **Manual mode** — Dashboard operators can override each lamp individually (ON / OFF / AUTO)
- 🌡️ **Real-time telemetry** — Live temperature, humidity, ambient light level, and RFID scan events on the dashboard
- 📱 **Per-lamp control** — Each slave lamp has its own MQTT topic and can be controlled independently
- 🔐 **Secure dashboard** — Firebase Authentication (email/password + optional RFID-based access flow)
- 🗃️ **History logging** — SQLite stores all sensor readings and lamp state changes for reporting
- 🤝 **UART bridge support** — Raspberry Pi Pico + ESP-01 slave variant communicates at 9600 baud

---

## 🏗️ System Architecture

```
                    ┌───────────────────┐
                    │   HiveMQ Broker    │
                    │  (MQTT Cloud/LAN)  │
                    └────┬─────┬─────┬──┘
                         │          │        │
          ┌───────────┘  ┌─────┘  ┌───┘
          │                  │         │
┌─────────┴───┐  ┌───────┴──┐  ┌─┴───────────┐
│  ESP32 Master   │  │ ESP32 Slaves │  │  Web Dashboard  │
│ ────────────── │  │ (Lamp posts) │  │ Firebase Auth   │
│ LDR sensor      │  └─────────────┘  │ SQLite logs     │
│ DHT sensor      │                    └────────────────┘
│ RFID reader     │  ┌───────────────┐
└────────────────┘  │ Pico + ESP-01  │
                    │ Slave variant  │
                    │ UART @ 9600    │
                    └───────────────┘
```

---

## 📡 MQTT Topic Structure

### Master → Broker (telemetry)
| Topic | Payload | Description |
|---|---|---|
| `master/temp` | `23.5` | Temperature in °C |
| `master/hum` | `60` | Humidity in % |
| `master/light` | `day` / `night` | LDR reading |
| `master/rfid` | `<UID hex>` | RFID card UID |

### Commands → Slaves
| Topic | Payload | Description |
|---|---|---|
| `turn/ledX` | `ON` / `OFF` / `AUTO` | Control lamp X (replace X with lamp ID) |

### Slaves → Broker (state feedback)
| Topic | Payload | Description |
|---|---|---|
| `slave/ledX` | `ON` / `OFF` | Current lamp state confirmation |

---

## 🗂️ Repository Structure

```
Intelligent_Street_Lighting/
├── archi master/
│   ├── master/                    # ESP32 Master Arduino sketch
│   ├── esp32_slave_double/        # ESP32 Slave Arduino sketch
│   ├── esp01/                     # ESP-01 firmware (UART bridge)
│   └── slave_raspberryPiPico.py   # Raspberry Pi Pico slave (MicroPython)
├── index.html                     # Main web dashboard
├── dashboard.html                 # Alternative dashboard view
├── login.html                     # Firebase Auth login page
└── city.png                       # City background asset
```

---

## 🚀 Getting Started

### Prerequisites

- **Arduino IDE** or **PlatformIO** for ESP32/ESP8266 firmware
- **Raspberry Pi Pico** toolchain (MicroPython or Arduino-Pico)
- A **HiveMQ** account (free tier works) or a local Mosquitto broker
- A **Firebase project** with Authentication enabled
- SQLite (for local dashboard logging)

---

### 1. Configure the MQTT Broker

Create a free cluster on [HiveMQ Cloud](https://www.hivemq.com/mqtt-cloud-broker/) and note your:
- Broker hostname
- Port (8883 for TLS, 1883 for plain)
- Username and password

Update these credentials in both the **Master firmware** and the **web dashboard** JS config.

---

### 2. Flash the Master (ESP32)

1. Open `archi master/master/` in Arduino IDE.
2. Set your Wi-Fi SSID/password and HiveMQ credentials.
3. Configure sensor pins (LDR, DHT, RFID SS/RST).
4. Flash to your ESP32 Master board.

---

### 3. Flash the Slaves

**Option A — ESP32 Slave:**
1. Open `archi master/esp32_slave_double/` in Arduino IDE.
2. Set Wi-Fi + HiveMQ credentials and assign a unique lamp ID.
3. Flash each slave ESP32.

**Option B — Raspberry Pi Pico + ESP-01:**
1. Flash `archi master/esp01/` onto the ESP-01 (handles Wi-Fi + MQTT).
2. Run `archi master/slave_raspberryPiPico.py` on the Pico (handles LED control).
3. Wire Pico TX → ESP-01 RX and Pico RX → ESP-01 TX at **3.3V logic** (9600 baud).

---

### 4. Set Up the Web Dashboard

1. Open `login.html` and configure Firebase SDK credentials (API key, project ID, etc.).
2. Serve the HTML files with any static web server (VS Code Live Server, `python -m http.server`, etc.) or deploy to Firebase Hosting.
3. Configure the MQTT WebSocket endpoint in `index.html` / `dashboard.html`.
4. Log in with a Firebase account to access the dashboard.

---

## 📋 Dashboard User Manual

### Monitoring Panel
The dashboard displays live telemetry cards updated via MQTT WebSocket:
- **Temperature** — current DHT reading in °C
- **Humidity** — current DHT reading in %
- **Light state** — `Day` or `Night` based on LDR
- **Last RFID scan** — UID of the last card presented to the master

### Lamp Control
Each lamp post has its own card on the dashboard with three buttons:
- **ON** — forces the lamp on regardless of light conditions
- **OFF** — forces the lamp off
- **AUTO** — delegates control back to the master (turns on at night, off at day)

The lamp card updates its state indicator in real time as the slave reports back on `slave/ledX`.

### History & Logs
The SQLite database stores timestamped entries for:
- Every sensor telemetry packet received
- Every lamp state change (command sent + slave confirmation)

Query the database directly or extend the dashboard to display charts over time.

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Master Hardware | ESP32 |
| Slave Hardware | ESP32 / Raspberry Pi Pico + ESP-01 |
| Firmware | Arduino C++ (ESP32/ESP-01), MicroPython (Pico) |
| Messaging | MQTT (HiveMQ broker) |
| Frontend | Vanilla HTML5 + CSS3 + JavaScript |
| Authentication | Firebase Authentication |
| Data Storage | SQLite |
| Sensors | LDR, DHT11/DHT22, MFRC522 RFID reader |

---

## 📄 License

This project is open for educational and research use.

---

<p align="center">Built with ❤️ by <b>Bechir Ben Rabia</b></p>
