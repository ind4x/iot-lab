# Internet of Things (IoT) Laboratory Portfolio

This repository hosts practical implementations, secure communication architectures,
and industrial telemetry systems developed for the Internet of Things (IoT) and
Embedded Systems curriculum at Mundiapolis University.

---

## Laboratory Overview

| Module | Category | Core Methodology | Primary Deliverables | Reference |
| :--- | :--- | :--- | :--- | :--- |
| **[sensor-simulation](./labs/sensor-simulation)** | Laboratory | Pub/Sub telemetry streaming, JSON payload serialization, stochastic environmental variation | Real-time publisher & subscriber | [Lab](./labs/sensor-simulation/README.md) |
| **[secure-mqtt-tls](./labs/secure-mqtt-tls)** | Laboratory | Mutual TLS (mTLS), X.509 certificate trust chains, Last Will & Testament (LWT) disconnect triggers | Hardened broker & secure client | [Lab](./labs/secure-mqtt-tls/README.md) |
| **[industrial-digital-twin](./projects/industrial-digital-twin)** | Capstone Project | Multi-threaded CNC asset emulation, spindle thermal inertia equations, QoS 1 persistence, live supervision | Digital twin telemetry engine | [Project](./projects/industrial-digital-twin/README.md) |

---

## General Running Instructions

### Prerequisites

- **Python:** 3.10 or higher
- **Git**
- **MQTT Broker:** Local Eclipse Mosquitto or public cloud sandbox (`broker.hivemq.com`)

### Setup and Environment

1. **Clone the repository:**
   ```bash
   git clone git@github.com:ind4x/iot-portfolio.git
   cd iot-portfolio
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install paho-mqtt
   ```

### Executing Modules

#### 1. Sensor Simulation Lab
In terminal 1 (subscriber):
```bash
python3 labs/sensor-simulation/sensor-reader.py
```
In terminal 2 (publisher):
```bash
python3 labs/sensor-simulation/sensor-simulator.py
```

#### 2. Industrial Digital Twin Simulation
In terminal 1 (dashboard monitor):
```bash
python3 projects/industrial-digital-twin/dashboard-client.py
```
In terminal 2 (engine telemetry publisher):
```bash
python3 projects/industrial-digital-twin/industrial-publisher.py
```

---

## Technology Stack

- **Protocols:** MQTT v3.1.1, SSL/TLS, mTLS
- **Broker:** Eclipse Mosquitto, HiveMQ
- **Programming Language:** Python 3 (Multi-threading, Sockets, Cryptography)
- **Security:** X.509 Certificates, Asymmetric RSA Encryption

---

## Author

- **Author:** Youssef Fellah ([ind4x_](https://github.com/ind4x))
- **Institution:** Mundiapolis University, Engineering Cycle
