# Industrial Digital Twin

Multi-threaded IoT factory simulation streaming CNC machine and environmental monitor telemetry over mTLS MQTT (port `8883`, QoS 1) to a console dashboard client.

## Scripts

- [`sensor-sim.py`](sensor-sim.py): Spawns 5 `CNCMachine` threads (`CNC-001` to `CNC-005`) and 3 `EnvMonitor` threads (`ENV-001` to `ENV-003`). Publishes JSON payloads every 2 seconds to `youssef/iot/{cnc|env}/{device_id}` with `rpm`, `temp` (capped at `85.0` C), and `vib` for CNC machines, and `ambient_temp`, `humidity`, and `aqi` for environmental monitors.
- [`industrial-publisher.py`](industrial-publisher.py): Variant of the 8-device multi-threaded simulator with randomized 2-4 second publish intervals and per-message console logging (`rpm`, `temp` for CNC; `aqi`, `hum` for environmental monitors).
- [`dashboard-client.py`](dashboard-client.py): Subscribes to `youssef/iot/#` over mTLS and prints formatted live readings for CNC (`rpm`, `temp`) and environmental (`aqi`, `humidity`) devices.

## Prerequisites

- Python 3 with `paho-mqtt` (`pip install paho-mqtt`).
- A local MQTT broker listening with mTLS on `localhost:8883` (such as Mosquitto configured as in [Lab 02](../../labs/02-secure-mqtt-tls/README.md)).
- Certificate files placed at `certificats/ca.crt`, `certificats/client.crt`, and `certificats/client.key` relative to this directory.

## Running the Simulation

Start the dashboard subscriber in one terminal:

```bash
python3 dashboard-client.py
```

Start the simulator in a second terminal (`sensor-sim.py` emits the `humidity` key expected by `dashboard-client.py`):

```bash
python3 sensor-sim.py
```

To run the verbose publisher variant instead:

```bash
python3 industrial-publisher.py
```
