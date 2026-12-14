# 🌱 FloraGuard | HelaGovi

### IoT-Enabled Smart Plant Monitoring and Protection System

![IoT](https://img.shields.io/badge/IoT-Smart%20Agriculture-green)
![ESP32](https://img.shields.io/badge/Hardware-ESP32-red)
![React Native](https://img.shields.io/badge/Frontend-React%20Native-61DAFB)
![C++](https://img.shields.io/badge/Embedded-C%2B%2B-blue)
![Status](https://img.shields.io/badge/Status-Prototype%20Completed-success)

## 📖 Project Overview

**FloraGuard** is an IoT-enabled smart plant monitoring and protection system designed to support sustainable agriculture through automated irrigation, real-time environmental monitoring and basic plant protection.

The system integrates embedded hardware, cloud communication and a mobile application named **HelaGovi**, allowing users to remotely monitor soil conditions, control irrigation and receive movement-detection alerts.

This project was collaboratively developed by three Computer Engineering undergraduates at the University of Sri Jayewardenepura.

## 🎯 Problem Statement

Traditional agricultural practices face several challenges:

- Water wastage due to manual and schedule-based irrigation.
- Overwatering and insufficient watering.
- Crop damage caused by unwanted animal movement.
- Continuous manual monitoring requirements.
- Limited access to real-time agricultural information.

FloraGuard addresses these challenges by combining IoT technology, automated control and mobile-based monitoring.

## ✨ Key Features

| Feature | Description |
|---|---|
| Smart Irrigation | Automatically controls irrigation based on soil-moisture readings. |
| Real-Time Monitoring | Displays sensor readings and device status through the mobile application. |
| Plant Protection | Detects unwanted movement using PIR sensors and activates an acoustic deterrent. |
| Remote Control | Enables manual irrigation control through the mobile application. |
| User Authentication | Provides user registration and login functionality. |
| Data Visualization | Displays historical soil-moisture readings. |
| Local Edge Processing | Maintains basic automated irrigation logic during cloud connectivity interruptions. |
| Zone Management | Supports a conceptual four-zone agricultural classification for future expansion. |

## 🏗️ System Architecture

The system follows a three-layer IoT architecture.

```text
           HelaGovi Mobile Application
                       ↕
          Cloud Backend & Data Storage
                       ↕
                ESP32 Controller
                 /           \
           Sensors          Actuators
              |                 |
       Soil Moisture          Relay
       PIR Sensor          Solenoid Valve
                              Buzzer
```

### Edge Layer

- ESP32 microcontroller
- Sensor data acquisition
- Local irrigation decision-making
- Movement detection
- Physical actuator control


### Cloud Layer – Amazon Web Services (AWS)

- AWS IoT Core for communication between the ESP32 and cloud services.
- MQTT protocol for sensor telemetry and remote control commands.
- Amazon DynamoDB for sensor data and system state storage.
- Amazon Cognito for user authentication and access management.
- AWS AppSync for mobile application and backend integration.

### Application Layer

- Mobile monitoring dashboard
- User registration and login
- Soil-moisture visualization
- Manual irrigation control
- Farm-zone management
- Movement-detection alerts

## 🛠️ Technologies Used

| Category | Technology |
|---|---|
| Mobile Application | React Native |
| Edge Controller | ESP32 |
| Embedded Programming | Arduino C++ |
| Development Environment | Arduino IDE |
| Communication | Wi-Fi |
| Backend | Cloud-based services |
| Version Control | Git & GitHub |

## 🔌 Hardware Components

| Component | Purpose |
|---|---|
| ESP32 | Edge processing and wireless communication |
| Capacitive Soil Moisture Sensor v1.2 | Soil-moisture measurement |
| HC-SR501 PIR Sensor | Movement detection |
| Relay Module | Electrical switching |
| 12V DC Solenoid Valve | Water-flow control |
| Active Buzzer | Acoustic deterrence |
| Power Supply | Electrical power delivery |
| Rubber Tubing | Water distribution |
| Gravity-Fed Reservoir | Water supply |

## 🌾 Agricultural Zone Classification

The project introduces four conceptual agricultural zones based on relative crop water requirements.

| Zone | Water Requirement | Example Crops |
|---|---|---|
| Zone 1 | Very High | Paddy, water spinach, taro |
| Zone 2 | High | Tomato, cucumber, brinjal |
| Zone 3 | Moderate | Chilli, okra, beans |
| Zone 4 | Low | Cactus, aloe, agave |

The current physical prototype implements one complete irrigation zone as a proof of concept. The four-zone classification provides a foundation for future expansion with additional sensors, independently controlled valves and crop-specific calibration.

## 📱 HelaGovi Mobile Application

HelaGovi is the user-facing mobile application of the FloraGuard system.

### Application Features

- User registration and login
- Real-time soil-moisture monitoring
- Historical moisture visualization
- Manual irrigation ON/OFF control
- Farm-zone management
- Device status monitoring
- Movement-detection alerts

## ⚙️ How the System Works

1. The capacitive soil-moisture sensor measures soil conditions.
2. The ESP32 processes the sensor readings.
3. Irrigation is activated when the programmed moisture condition is reached.
4. The relay controls the water-flow mechanism.
5. The PIR sensor monitors movement around the cultivation area.
6. When movement is detected, the buzzer provides an acoustic response.
7. Sensor readings and system status are communicated to the cloud.
8. Users can monitor and manually control the system through HelaGovi.

## 💻 Getting Started

### Prerequisites

Before running the mobile application, install and configure:

- Node.js
- npm or Yarn
- React Native development environment
- Android Studio for Android development
- Xcode and CocoaPods for iOS development
- Git

Follow the official [React Native Environment Setup Guide](https://reactnative.dev/docs/set-up-your-environment).

### 1. Clone the Repository

```bash
git clone https://github.com/Nimjaya2003/HelaGoviApp.git
cd HelaGoviApp
```

### 2. Install Dependencies

```bash
npm install
```

Alternatively, if using Yarn:

```bash
yarn install
```

### 3. Configure Cloud Services

Configure the cloud backend and authentication services required by the application.

Use the appropriate project configuration and environment-specific settings. Do not commit private credentials, passwords, access keys or device certificates to the repository.

### 4. Start Metro

```bash
npm start
```

Or:

```bash
yarn start
```

### 5. Run the Android Application

Open another terminal while Metro is running:

```bash
npm run android
```

Or:

```bash
yarn android
```

### 6. Run the iOS Application

On macOS, install the required CocoaPods dependencies:

```bash
bundle install
cd ios
bundle exec pod install
cd ..
```

Then run:

```bash
npm run ios
```

Or:

```bash
yarn ios
```

## 🧪 Engineering Challenges and Solutions

| Challenge | Engineering Solution |
|---|---|
| Unstable Wi-Fi connectivity | Local irrigation-control logic implemented on the ESP32. |
| Inconsistent ADC sensor readings | Experimental sensor calibration and repeated testing. |
| Insufficient solenoid valve pressure | Elevated gravity-fed water reservoir to improve water pressure. |
| Integration of hardware and software | Iterative development and functional system testing. |

## 📊 Project Outcomes

- Developed a functional IoT-enabled agricultural monitoring prototype.
- Integrated environmental sensors with automated irrigation control.
- Enabled remote monitoring and manual control through a mobile application.
- Implemented movement detection and acoustic plant protection.
- Demonstrated a scalable architecture for future multi-zone irrigation.

## 🚀 Future Enhancements

- Independent multi-zone irrigation control
- Weather API integration
- Predictive irrigation using historical data
- AI-based plant-health and pest monitoring
- ESP32-CAM integration
- Additional environmental and nutrient sensors
- Custom PCB development
- Weather-resistant hardware enclosure
- ESP-NOW mesh network expansion

## 👥 Project Contributors

| Team Member | Primary Contributions |
|---|---|
| Siriwardhana W.A.S.W. | Mobile application frontend, UI/UX dashboard design and authentication integration |
| Charithpriya D.M.S. | Embedded C++ programming, hardware assembly, wiring, sensor calibration and testing |
| Pathiwilla D.R.N.L. | Cloud backend, system architecture, database integration and power routing |

This project represents the collaborative effort of all three team members across hardware engineering, software development and cloud integration.

## 🎓 Academic Information

- **University:** University of Sri Jayewardenepura
- **Faculty:** Faculty of Engineering
- **Department:** Computer Engineering
- **Project Category:** Hardware Computing Group Project
- **Development Duration:** 14 Weeks
- **Project Year:** 2026

## 📌 Project Status

Functional proof-of-concept prototype completed.

The current implementation demonstrates the integration of embedded systems, cloud connectivity and mobile application development for smart agricultural monitoring and protection.

## 📚 Resources

- [React Native Documentation](https://reactnative.dev/docs/getting-started)
- [React Native Troubleshooting](https://reactnative.dev/docs/troubleshooting)
- [ESP32 Documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/)
- [Arduino Documentation](https://docs.arduino.cc/)

---

### 🌱 FloraGuard – Connecting Technology with Sustainable Agriculture

Developed collaboratively with a vision for smarter, more sustainable agricultural practices.
