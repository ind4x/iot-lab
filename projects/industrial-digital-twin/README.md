# Industrial Digital Twin: CNC Telemetry and Thermal Modeling

This capstone project implements an Industry 4.0 simulation integrating real-time
cyber-physical modeling, stochastic environmental dynamics, and reliable MQTT
telemetry (QoS 1) into an interactive supervisory dashboard.

---

## Project Structure

```text
industrial-digital-twin/
├── README.md                          # Technical specification and architecture overview
├── sensor-sim.py                      # Mathematical thermal dynamics and stochastic noise engine
├── industrial-publisher.py            # Multi-threaded orchestration process broadcasting telemetry
├── dashboard-client.py                # Supervisory dashboard client receiving and rendering telemetry
└── LICENSE                            # MIT Open Source License
```

### File Responsibilities

- **`sensor-sim.py`**: Physics simulation engine calculating rotational friction, heat dissipation, and spindle temperature as a function of RPM using differential thermal equations.
- **`industrial-publisher.py`**: Multi-threaded coordinator creating separate thread workers per CNC asset to generate and stream telemetry packets concurrently without I/O blocking.
- **`dashboard-client.py`**: Supervisory subscriber ingesting MQTT streams, tracking critical overheat events, and rendering telemetry statistics.

---

## System Architecture

```text
+-----------------------------------------------------------+
|               Physical Simulation Layer                   |
|   industrial-publisher.py                                 |
|   - Spindle RPM Dynamics & Load Modeling                  |
|   - Thermal Differential Equation: dT/dt = alpha*w - beta*(T - T_amb) |
|   - Stochastic Gaussian Noise Injection                   |
+-----------------------------------------------------------+
                              |
                              v  (Multi-Threaded Worker Pools)
+-----------------------------------------------------------+
|              Reliable Transport Layer (MQTT)              |
|   - Broker: Mosquitto / Cloud Broker                      |
|   - QoS Level: 1 (Guaranteed Delivery Handshake)          |
|   - Payload: Structured JSON Telemetry Packets            |
+-----------------------------------------------------------+
                              |
                              v  (Real-Time Streaming)
+-----------------------------------------------------------+
|              Supervisory Dashboard Layer                  |
|   dashboard-client.py                                     |
|   - Real-time Spindle Temperature Telemetry               |
|   - Anomaly Alert Triggers (> Threshold)                  |
+-----------------------------------------------------------+
```

---

## Execution Instructions

### Prerequisites
Install required dependencies:

```bash
pip install paho-mqtt
```

### Running the Digital Twin
1. Launch the supervisory dashboard client in terminal 1:
   ```bash
   python3 dashboard-client.py
   ```
2. Launch the multi-threaded industrial telemetry publisher in terminal 2:
   ```bash
   python3 industrial-publisher.py
   ```

---

## Technology Stack

- **Language:** Python 3 (Multi-threading, Numerical Modeling)
- **Networking:** MQTT (Paho-MQTT client, QoS 1)
- **Modeling:** Dynamic Thermal Differential Modeling, Gaussian Stochastic Sampling

---

## Author

- **Author:** Youssef Fellah ([ind4x_](https://github.com/ind4x))
- **Institution:** Mundiapolis University, Engineering Cycle
