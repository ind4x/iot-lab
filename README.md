# Internet of Things (IoT) Lab

This repository hosts practical implementations, secure communication architectures,
and industrial telemetry systems developed for the Internet of Things (IoT) and
Embedded Systems curriculum at Mundiapolis University.

---

## Laboratory & Project Overview

The table below summarizes each laboratory module and capstone project in this repository.

| Module | Category | Core Methodology | Primary Deliverables | Reference |
| :--- | :--- | :--- | :--- | :--- |
| **[01-sensor-simulation](./labs/01-sensor-simulation)** | Laboratory | Pub/Sub telemetry streaming, JSON payload serialization, stochastic environmental variation | Real-time publisher & subscriber | [Lab](./labs/01-sensor-simulation/README.md) |
| **[02-secure-mqtt-tls](./labs/02-secure-mqtt-tls)** | Laboratory | Mutual TLS (mTLS), X.509 certificate trust chains, Last Will & Testament (LWT) disconnect triggers | Hardened broker & secure client | [Lab](./labs/02-secure-mqtt-tls/README.md) |
| **[industrial-digital-twin](./projects/industrial-digital-twin)** | Capstone Project | Multi-threaded CNC asset emulation, spindle thermal inertia equations, QoS 1 persistence, live supervision | Digital twin telemetry engine | [Project](./projects/industrial-digital-twin/README.md) |

---

## Repository Structure

The repository is organized into numbered laboratory exercises under `labs/` and the standalone capstone project under `projects/`.

```text
iot-lab/
├── LICENSE                                  # MIT License
├── README.md                                # Repository overview and running instructions
├── labs/
│   ├── 01-sensor-simulation/                # MQTT publish/subscribe sensor simulation
│   │   ├── README.md                        # Lab specification and usage
│   │   ├── sensor-reader.py                 # Telemetry subscriber and alert monitor
│   │   └── sensor-simulator.py              # Virtual sensor telemetry publisher
│   └── 02-secure-mqtt-tls/                  # Hardened MQTT over mTLS with X.509 PKI
│       ├── README.md                        # Security architecture and handshake guide
│       ├── secure-sensor.py                 # TLS-enabled sensor client with LWT
│       ├── certificates/                    # CA, broker, and client certificates and Mosquitto config
│       └── docs/                            # Lab report PDF and packet capture evidence
└── projects/
    └── industrial-digital-twin/             # Multi-threaded CNC thermal digital twin
        ├── LICENSE                          # MIT License
        ├── README.md                        # Project architecture and execution guide
        ├── dashboard-client.py              # Supervisory dashboard subscriber
        ├── industrial-publisher.py          # Multi-threaded telemetry publisher
        └── sensor-sim.py                    # Thermal differential simulation engine
```

---

## General Running Instructions

Follow these steps to set up the Python environment and run the laboratory or project modules locally.

### Prerequisites

- **Python:** 3.10 or higher
- **Git**
- **MQTT Broker:** Local Eclipse Mosquitto or public cloud sandbox (`broker.hivemq.com`)

### Setup and Environment

1. **Clone the repository:**
   ```bash
   git clone git@github.com:ind4x/iot-lab.git
   cd iot-lab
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
python3 labs/01-sensor-simulation/sensor-reader.py
```
In terminal 2 (publisher):
```bash
python3 labs/01-sensor-simulation/sensor-simulator.py
```

#### 2. Secure MQTT TLS Lab
In terminal 1 (Mosquitto broker with mTLS):
```bash
cd labs/02-secure-mqtt-tls
mosquitto -c certificates/mosquitto-tls.conf -v
```
In terminal 2 (secure sensor client):
```bash
cd labs/02-secure-mqtt-tls
python3 secure-sensor.py
```

#### 3. Industrial Digital Twin Simulation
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

The modules in this repository rely on the following protocols, brokers, and security primitives.

- **Protocols:** MQTT v3.1.1, SSL/TLS, mTLS
- **Broker:** Eclipse Mosquitto, HiveMQ
- **Programming Language:** Python 3 (Multi-threading, Sockets, Cryptography)
- **Security:** X.509 Certificates, Asymmetric RSA Encryption

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Author

- **Author:** Youssef Fellah ([ind4x_](https://github.com/ind4x))
- **Institution:** Mundiapolis University, Engineering Cycle
