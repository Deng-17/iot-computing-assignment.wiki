# How IoT Works

## System Architecture

IoT systems typically follow a layered architecture model:

### The Four-Layer Model
```
┌─────────────────────────────────────────┐
│   Application Layer                     │
│   (User Interface, Apps, Services)      │
├─────────────────────────────────────────┤
│   Processing Layer                      │
│   (Cloud/Edge Computing, Analytics)     │
├─────────────────────────────────────────┤
│   Network Layer                         │
│   (Communication Protocols, Gateways)   │
├─────────────────────────────────────────┤
│   Perception Layer                      │
│   (Sensors, Actuators, Devices)         │
└─────────────────────────────────────────┘
```

## Layer 1: Perception Layer (Physical)

### Function
Collects data from the physical environment and performs actions.

### Components
- **Sensors** - Temperature, motion, pressure, light, etc.
- **Actuators** - Motors, valves, switches, displays
- **RFID Tags** - Identification and tracking
- **Embedded Devices** - Microcontrollers (Arduino, Raspberry Pi, ESP32)

### Example
A smart thermostat's temperature sensor detects room temperature (21°C) and sends this data to the network layer.

## Layer 2: Network Layer (Communication)

### Function
Transmits data between devices and processing systems.

### Communication Protocols

#### Short-Range
- **Bluetooth/BLE** - 10-100m range, low power
- **Zigbee** - Mesh networking, home automation
- **NFC** - <10cm, contactless payments
- **WiFi** - High bandwidth, 50-100m

#### Long-Range
- **Cellular (4G/5G)** - Nationwide coverage
- **LoRaWAN** - 2-15km range, very low power
- **Satellite** - Global coverage, remote areas

#### Protocols
- **MQTT** - Lightweight publish/subscribe messaging
- **CoAP** - Constrained Application Protocol for low-power devices
- **HTTP/HTTPS** - Web-based communication
- **WebSocket** - Real-time bidirectional communication

### Example
The thermostat sends "Temperature: 21°C" via WiFi using MQTT protocol to the home gateway.

## Layer 3: Processing Layer (Computing)

### Function
Analyzes data, makes decisions, and stores information.

### Edge Computing
Processing occurs at or near the data source:
- **Benefits:** Low latency, reduced bandwidth, privacy
- **Use Cases:** Autonomous vehicles, industrial control, real-time video analytics

### Fog Computing
Intermediate processing layer:
- **Benefits:** Distributed computing, local processing with cloud backup
- **Use Cases:** Smart cities, large industrial sites

### Cloud Computing
Centralized processing and storage:
- **Benefits:** Massive processing power, unlimited storage, accessibility
- **Use Cases:** Historical data analysis, machine learning, system management

### Data Analytics
- **Descriptive** - What happened? (dashboards, reports)
- **Diagnostic** - Why did it happen? (root cause analysis)
- **Predictive** - What will happen? (forecasting, trends)
- **Prescriptive** - What should we do? (recommendations, automation)

### Example
Cloud server receives temperature data, compares with user preferences (23°C), and determines heating is needed.

## Layer 4: Application Layer (User Interface)

### Function
Presents information and controls to end users.

### Interface Types
- **Mobile Apps** - Smartphone/tablet control
- **Web Dashboards** - Browser-based monitoring
- **Voice Assistants** - Alexa, Google Assistant, Siri
- **Automated Alerts** - SMS, email, push notifications
- **API Endpoints** - Integration with other systems

### Example
User receives phone notification: "Home temperature is 21°C. Heating system activated to reach 23°C."

## Data Flow in IoT Systems

### Complete Cycle Example: Smart Health Monitor

1. **Sensing**
   - Wearable device measures heart rate: 75 BPM
   - Timestamp: 2025-11-16 10:30:00

2. **Transmission**
   - Device sends data via Bluetooth to smartphone
   - Smartphone uploads to cloud via cellular (4G)

3. **Processing**
   - Cloud AI compares with user's historical data
   - Detects pattern: heart rate increasing trend over past week
   - Classifies as: "Potential concern - monitor closely"

4. **Storage**
   - Data stored in encrypted cloud database
   - Indexed by user ID, timestamp, metric type

5. **Analysis**
   - Machine learning model analyzes patterns
   - Compares with population health data
   - Generates insight: "Consider scheduling check-up"

6. **Action**
   - App sends notification to user
   - Alert sent to designated healthcare provider
   - Reminder scheduled for follow-up measurement

7. **Feedback Loop**
   - User acknowledges notification
   - Device continues monitoring
   - System adjusts alert thresholds based on response

## Communication Models

### Device-to-Device (D2D)
- Direct communication between IoT devices
- Example: Smart light communicating with motion sensor

### Device-to-Cloud (D2C)
- Device sends data directly to cloud service
- Example: Weather station uploading to cloud database

### Device-to-Gateway (D2G)
- Devices connect through intermediary gateway
- Example: Home automation hub controlling multiple devices

### Backend Data-Sharing
- Cloud systems exchange data between platforms
- Example: Health app sharing data with doctor's EMR system

## Security in IoT Architecture

### Device Level
- Secure boot and firmware updates
- Hardware-based encryption
- Physical tamper detection

### Network Level
- Encrypted communication (TLS/SSL)
- VPN tunnels for sensitive data
- Network segmentation

### Cloud Level
- Access control and authentication
- Data encryption at rest and in transit
- Regular security audits

### Application Level
- User authentication (multi-factor)
- Role-based access control
- Secure API design

## Power Management

IoT devices must balance functionality with power consumption:

### Low-Power Design Strategies
- **Sleep modes** - Device powers down between measurements
- **Event-driven operation** - Only active when needed
- **Efficient protocols** - BLE, LoRaWAN designed for low power
- **Energy harvesting** - Solar, kinetic, thermal energy capture

### Example Power Profiles
- **Smart watch:** 1-2 days per charge (frequent use)
- **Smart home sensor:** 1-2 years on battery (low-power protocol)
- **Industrial sensor:** 5-10 years (energy harvesting + low duty cycle)

---

**Related Pages:**
- [[What is IoT?]] - Fundamental concepts
- [[Technical Details]] - Deeper technical dive
- [[IoT Applications]] - How these systems are used

**References:**
- [Add your technical sources here]