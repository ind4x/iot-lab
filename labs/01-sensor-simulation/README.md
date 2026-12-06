# MQTT Sensor Simulation Lab

This laboratory demonstrates foundational Internet of Things (IoT) communication
patterns using the MQTT protocol, implementing asynchronous publish/subscribe telemetry
streaming between virtual sensors and central aggregators.

---

## Lab Structure

```text
01-sensor-simulation/
├── README.md                          # Technical specification and execution guide
├── sensor-simulator.py                # Telemetry generator publishing structured environmental JSON
└── sensor-reader.py                   # Real-time consumer subscribing and logging telemetry streams
```

### File Responsibilities

- **`sensor-simulator.py`**: Simulates physical sensor drift, serializes telemetry metrics (`sensor_id`, `temperature`, `timestamp`) into JSON payloads, and publishes to the topic at designated frequency.
- **`sensor-reader.py`**: Connects to the designated broker, subscribes to the telemetry topic, decodes JSON payloads, and triggers alerts upon threshold violations.

---

## Architecture & Communication Topology

```text
+-----------------------+              +-----------------------+              +---------------------+
|  sensor-simulator.py  |  MQTT Publish|   HiveMQ Cloud        |  MQTT Sub     |  sensor-reader.py   |
|  (Virtual Sensor Node)|------------->|   Public Broker       |------------->|  (Telemetry Monitor)|
|  - JSON Payload       |  Topic:      |   port 1883           |  Topic:      |  - Deserialization  |
|  - Stochastic Fluctuat|  .../temperat|                       |  .../temperat|  - Threshold Alerts |
+-----------------------+              +-----------------------+              +---------------------+
```

---

## Execution Instructions

### Prerequisites
Install the Paho MQTT client:

```bash
pip install paho-mqtt
```

### Running the Lab
1. Start the listener in one terminal:
   ```bash
   python3 sensor-reader.py
   ```
2. Start the telemetry publisher in a separate terminal:
   ```bash
   python3 sensor-simulator.py
   ```

---

## Technology Stack

- **Protocol:** MQTT v3.1.1
- **Broker:** `broker.hivemq.com`
- **Language:** Python 3 (`paho-mqtt`, `json`, `time`, `random`)

---

## Author

- **Author:** Youssef Fellah ([ind4x_](https://github.com/ind4x))
- **Institution:** Mundiapolis University, Engineering Cycle
