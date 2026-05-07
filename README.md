# Smart IoT Door Lock System

A secure IoT-based smart door lock system built using ESP8266, RC522 RFID authentication, and ESPHome integration.  
The project enables realtime RFID-based access control with seamless Home Assistant connectivity for centralized monitoring and smart automation.

The system focuses on:
- secure RFID authentication,
- embedded systems engineering,
- realtime access handling,
- smart-home automation,
- lightweight and scalable IoT architecture.

---

# Features

- RFID-based door authentication using RC522
- ESP8266-powered smart lock controller
- ESPHome integration with Home Assistant
- Dynamic user management system
- Persistent RFID user storage
- Realtime access verification
- Low-latency lock triggering
- Modular and scalable firmware structure

---

# Hardware Used

- Wemos D1 Mini (ESP8266)
- RC522 RFID Reader Module
- Relay Module / Solenoid Lock
- Power Supply Module
- LEDs / Buzzer (optional)

The architecture can also be adapted for ESP32-based systems with minimal configuration changes.

---

# Project Structure

```bash
smart-iot-door-lock/
│
├── door_lock.yaml          # ESPHome firmware configuration
├── door_lock_rfid.h        # Custom RFID handling component
├── pcb/                    # PCB layout and component files
├── docs/                   # Architecture diagrams and setup notes
└── README.md
```

---

# Software Architecture

## ESPHome Firmware

The firmware configuration handles:
- RFID sensor integration
- GPIO management
- lock control logic
- Home Assistant communication
- automation workflows

---

## Custom RFID Component

The custom RFID module:
- reads RFID UID data,
- validates authorized users,
- exposes RFID events to ESPHome,
- handles persistent access storage.

The component verifies scanned RFID tags against an authorized-user list stored on the device.

---

# Home Assistant Integration

The device exposes custom Home Assistant services for managing RFID users dynamically.

## Available Services

### `print_users_list`

Fetches the currently registered RFID users and returns them in JSON format.

---

### `upload_users_list`

Uploads and updates the authorized RFID users list directly on the device.

Example JSON format:

```json
{
  "list": [
    "XX:XX:XX:XX=User 1",
    "XX:XX:XX:XX=User 2"
  ]
}
```

---

# System Workflow

```text
RFID Card Scan
      ↓
RC522 Reads UID
      ↓
ESP8266 Processes Data
      ↓
User Authentication
      ↓
Access Granted / Denied
      ↓
Door Lock Trigger
      ↓
Home Assistant Logging
```

---

# Engineering Concepts Used

- Embedded Systems Development
- RFID Authentication
- ESPHome-based IoT Automation
- Realtime Event Handling
- GPIO Device Control
- Home Assistant Integration
- Persistent Device Storage
- Low-Power Smart Systems

---

# Future Improvements

- Mobile application support
- Remote unlock functionality
- MQTT-based communication
- Encrypted RFID credential storage
- Access history dashboard
- Biometric authentication integration
- Battery backup support

---

# Project Goals

This project was built to explore:
- IoT-based security systems,
- smart-home automation,
- embedded firmware engineering,
- realtime hardware-software interaction,
- scalable access-control architecture.

The system is designed as a lightweight and practical smart locking solution while demonstrating production-oriented IoT engineering concepts.