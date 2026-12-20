# Lab 02: Secure MQTT with mTLS and LWT

Hardened MQTT messaging lab demonstrating mutual TLS (mTLS) authentication with X.509 certificates over port `8883` and Last Will and Testament (LWT) disconnect signaling.

## Files

- [`secure-sensor.py`](secure-sensor.py): Paho MQTT v2 client (`client_id="sensor_1"`) that loads the local CA and client certificate/key, registers an LWT on `status/sensor_1` (`"Offline unexpectedly"`, QoS 1, retained), and publishes 5 messages to `secure/topic` (QoS 1) over TLS 1.2.
- [`certificates/mosquitto-tls.conf`](certificates/mosquitto-tls.conf): Eclipse Mosquitto configuration listening on port `8883` with `tls_version tlsv1.2`, `require_certificate true`, and `use_identity_as_username true`.
- [`certificates/`](certificates/): Local PKI directories for the root CA (`ca/`), broker (`broker/`), and client (`client/`).
- [`docs/IoT_tp2.pdf`](docs/IoT_tp2.pdf): Lab report documenting TLS setup and verification.
- [`docs/Screenshot From 2026-02-26 19-40-29.png`](docs/Screenshot%20From%202026-02-26%2019-40-29.png): Capture of the secured session.

## mTLS Handshake Flow

```mermaid
sequenceDiagram
    participant Sensor as secure-sensor.py
    participant Broker as Mosquitto (Port 8883)

    Sensor->>Broker: ClientHello
    Broker->>Sensor: ServerHello + Broker Certificate + CertificateRequest
    Sensor->>Sensor: Verify Broker Certificate against ca.crt
    Sensor->>Broker: Client Certificate + CertificateVerify
    Broker->>Broker: Verify Client Certificate against ca.crt
    Sensor->>Broker: Publish to secure/topic (QoS 1, TLS 1.2)
```

## Running the Lab

Install the Python dependency if not already present:

```bash
pip install paho-mqtt
```

1. Start Mosquitto from inside `certificates/` (so the relative `cafile`, `certfile`, and `keyfile` paths in `mosquitto-tls.conf` resolve):

```bash
cd certificates
mosquitto -c mosquitto-tls.conf -v
```

2. From the lab root directory, run the client:

```bash
python3 secure-sensor.py
```
