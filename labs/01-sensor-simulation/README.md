# Lab 01: MQTT Sensor Simulation

Publish/subscribe telemetry lab using Python and the public HiveMQ MQTT broker (`broker.hivemq.com:1883`).

## Components

- [`sensor-simulator.py`](sensor-simulator.py): Generates temperature readings around `22.0` C (uniform variation within +/- `2.5` C) every 5 seconds and publishes JSON payloads (`sensor_id`, `temperature_celsius`, `timestamp`) to `youssef/home/sensors/temperature`.
- [`sensor-reader.py`](sensor-reader.py): Connects using the Paho MQTT v2 callback API, subscribes to `youssef/home/sensors/temperature`, and prints incoming UTF-8 payloads to stdout.

## Running the Lab

Install the Paho MQTT client:

```bash
pip install paho-mqtt
```

Start the subscriber in one terminal:

```bash
python3 sensor-reader.py
```

Start the publisher in a second terminal:

```bash
python3 sensor-simulator.py
```

Press `Ctrl+C` in either terminal to disconnect cleanly.
