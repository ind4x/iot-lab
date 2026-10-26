# Secure MQTT TLS Hardened Connectivity Lab

This laboratory implements enterprise-grade security controls within the MQTT messaging
ecosystem, focusing on Mutual Transport Layer Security (mTLS), asymmetric X.509
trust chains, and ungraceful disconnection handling via Last Will and Testament (LWT).

---

## Lab Structure

```text
secure-mqtt-tls/
├── README.md                          # Security specification and audit documentation
├── secure-sensor.py                   # Hardened client script enforcing TLS context and LWT
├── certificates/                      # Public Key Infrastructure (PKI) cryptographic material
│   ├── mosquitto-tls.conf             # Hardened Mosquitto broker configuration file
│   ├── ca/                            # Root Certificate Authority (ca.crt, ca.key, ca.srl)
│   ├── broker/                        # Broker cryptographic identity (broker.crt, broker.key)
│   └── client/                        # Sensor cryptographic identity (client.crt, client.key)
└── reports/                           # Laboratory audit deliverables
    ├── IoT_tp2.pdf                    # Formal laboratory report and protocol verification
    └── Screenshot From 2026-02-26...png # Live handshake and payload interception proof
```

### File Responsibilities

- **`secure-sensor.py`**: Configures Python's `ssl` library with local client certificates, registers the Last Will and Testament alert payload, and streams encrypted telemetry over TLS port 8883.
- **`certificates/mosquitto-tls.conf`**: Configures Mosquitto to require peer verification (`require_certificate true`), enforcing that only devices signed by the internal CA can establish TCP handshakes.
- **`reports/`**: Academic analysis documenting Wireshark packet capture analysis before and after TLS encryption.

---

## Security Architecture & mTLS Handshake

```mermaid
sequenceDiagram
    participant Sensor as IoT Secure Sensor
    participant Broker as Mosquitto TLS Broker (Port 8883)
    participant CA as Internal Root CA

    Note over Sensor,Broker: Mutual Authentication Handshake
    Sensor->>Broker: Client Hello + Supported Ciphers
    Broker->>Sensor: Server Hello + Broker Certificate (signed by CA)
    Sensor->>Sensor: Validate Broker Certificate against ca.crt
    Broker->>Sensor: Certificate Request
    Sensor->>Broker: Client Certificate (signed by CA) + Client Key Exchange
    Broker->>Broker: Validate Client Certificate against ca.crt
    Note over Sensor,Broker: Symmetric Session Keys Derived (mTLS Tunnel Open)
    Sensor->>Broker: Publish Telemetry (AES Encrypted)
```

---

## Execution Instructions

### 1. Broker Setup (Mosquitto)
Start the local Mosquitto daemon with the provided TLS configuration:

```bash
mosquitto -c certificates/mosquitto-tls.conf -v
```

### 2. Client Execution
Run the secure sensor publisher:

```bash
python3 secure-sensor.py
```

---

## Technology Stack

- **Protocols:** MQTT over TLS (Port 8883)
- **Cryptography:** X.509, Asymmetric RSA 2048-bit, AES-256-GCM
- **Broker:** Eclipse Mosquitto
- **Language:** Python 3 (`ssl`, `paho.mqtt.client`)

---

## Author

- **Author:** Youssef Fellah ([ind4x_](https://github.com/ind4x))
- **Institution:** Mundiapolis University, Engineering Cycle
