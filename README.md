# iot-lab

MQTT-based IoT work in Python from the IoT and Embedded Systems course at Mundiapolis University. It moves from a plain publish/subscribe sensor simulation, to a mutually authenticated TLS broker, to a multi-threaded CNC machine digital twin.

## Modules

| Module | Category | Core Methodology | Primary Deliverables | Reference |
| :--- | :--- | :--- | :--- | :--- |
| **[01-sensor-simulation](./labs/01-sensor-simulation)** | Laboratory | Pub/Sub telemetry streaming, JSON payload serialization, stochastic environmental variation | Real-time publisher & subscriber | [Lab](./labs/01-sensor-simulation/README.md) |
| **[02-secure-mqtt-tls](./labs/02-secure-mqtt-tls)** | Laboratory | Mutual TLS (mTLS), X.509 certificate trust chains, Last Will & Testament (LWT) disconnect triggers | Hardened broker & secure client | [Lab](./labs/02-secure-mqtt-tls/README.md) |
| **[industrial-digital-twin](./projects/industrial-digital-twin)** | Capstone Project | Multi-threaded CNC asset emulation, spindle thermal inertia equations, QoS 1 persistence, live supervision | Digital twin telemetry engine | [Project](./projects/industrial-digital-twin/README.md) |

## Quick start

Requires Python 3.10+ and `paho-mqtt`. The sensor labs use a local Mosquitto broker or the public `broker.hivemq.com` sandbox.

```bash
git clone git@github.com:ind4x/iot-lab.git
cd iot-lab
python3 -m venv .venv
source .venv/bin/activate
pip install paho-mqtt
```

Sensor simulation (two terminals):

```bash
python3 labs/01-sensor-simulation/sensor-reader.py
python3 labs/01-sensor-simulation/sensor-simulator.py
```

Secure MQTT with mTLS (broker, then client; both from `labs/02-secure-mqtt-tls`):

```bash
mosquitto -c certificates/mosquitto-tls.conf -v
python3 secure-sensor.py
```

Industrial digital twin (two terminals):

```bash
python3 projects/industrial-digital-twin/dashboard-client.py
python3 projects/industrial-digital-twin/industrial-publisher.py
```

## What is in the TLS lab

`labs/02-secure-mqtt-tls/certificates/` holds the CA, broker and client certificate material and `mosquitto-tls.conf`. `docs/` contains the lab report PDF and a packet capture screenshot. The certificates and keys are lab artifacts committed for reproducibility; do not reuse them elsewhere.

## Protocols and tools

MQTT v3.1.1, TLS and mutual TLS, X.509 certificates, Eclipse Mosquitto, HiveMQ, Python 3 with `paho-mqtt`.

## License

MIT. See [LICENSE](LICENSE). The `industrial-digital-twin` project carries its own copy of the license.

## Author

Youssef Fellah - https://github.com/ind4x

## Collaborators

None. This is a solo repository. Issues and pull requests are welcome.
