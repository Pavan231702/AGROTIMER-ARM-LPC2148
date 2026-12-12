# 🌱 AgroTimer

## Intelligent Plant Monitoring and Automated Irrigation System

**An ARM7 LPC2148-Based Embedded Systems Mini Project**

![Project Overview](Images/01-project-overview.jpg)

![ARM7 LPC2148](https://img.shields.io/badge/Controller-ARM7%20LPC2148-blue)
![Embedded C](https://img.shields.io/badge/Language-Embedded%20C-green)
![Keil](https://img.shields.io/badge/IDE-Keil%20%C2%B5Vision-orange)
![Proteus](https://img.shields.io/badge/Simulation-Proteus-purple)
![Project](https://img.shields.io/badge/Status-Completed-success)

## 📌 About the Project

AgroTimer is an intelligent plant monitoring and automated irrigation system developed using the ARM7 LPC2148 microcontroller. The project monitors soil moisture and temperature conditions and provides automatic, manual, and scheduled operating modes.

The system uses a 16x2 LCD to display information and a keypad to configure settings. An LED indicates the motor/pump operating status during simulation.

## 🎯 Project Objectives

- Monitor soil moisture conditions.
- Measure temperature using the LM35 sensor.
- Implement automatic and manual operating modes.
- Provide RTC-based scheduling.
- Allow users to configure dry limits and maximum runtime.
- Display system information through an LCD.
- Provide an emergency stop facility.

## ⚙️ Key Features

- **Soil Moisture Monitoring:** Monitors soil moisture levels.
- **Temperature Monitoring:** Uses an LM35 temperature sensor.
- **Automatic Mode:** Controls the motor indication according to configured conditions.
- **Manual Mode:** Allows manual control through the keypad.
- **Scheduled Mode:** Supports RTC-based operation.
- **Dry Limit Setting:** Allows the user to configure the moisture threshold.
- **Maximum Runtime:** Allows the user to configure the maximum operating duration.
- **Emergency Stop:** Provides an option to stop the operation.
- **LCD Display:** Displays system status and configuration details.

## 🔧 Hardware Components

- ARM7 LPC2148 Microcontroller Development Board
- Soil Moisture Sensor
- LM35 Temperature Sensor
- 16x2 LCD Display
- 4x4 Keypad
- RTC
- LED (motor/pump status indication)
- Connecting Wires

## 💻 Software and Development Tools

- Keil µVision
- Proteus Design Suite
- Embedded C
- ARM7 LPC2148
- GitHub

## 📋 Project Overview

| Parameter | Details |
|---|---|
| Project Name | AgroTimer |
| Project Type | Embedded Systems Mini Project |
| Controller | ARM7 LPC2148 |
| Programming Language | Embedded C |
| IDE | Keil µVision |
| Simulation Software | Proteus |
| Display | 16x2 LCD |
| Input | 4x4 Keypad |
| Sensors | Soil Moisture Sensor and LM35 |
| Operating Modes | Automatic, Manual and Scheduled |
| Motor Indication | LED |

## 🏗️ System Architecture

The AgroTimer system uses the ARM7 LPC2148 microcontroller as its central processing unit. Sensor inputs, keypad settings, and RTC information are processed by the controller. The LCD displays the system information, while the LED indicates the motor/pump operating status.

### System Architecture Diagram

```mermaid
flowchart TD
    A[Soil Moisture Sensor] --> E[ARM7 LPC2148]
    B[LM35 Temperature Sensor] --> E
    C[4x4 Keypad] --> E
    D[RTC Module] --> E
    E --> F[System Control Logic]
    F --> G[16x2 LCD Display]
    F --> H[LED Motor Status Indicator]
    C --> I[Emergency Stop]
    I --> E
```

## 🖥️ Development Environment

| Component | Tool / Platform |
|---|---|
| Microcontroller | ARM7 LPC2148 |
| Programming Language | Embedded C |
| Development IDE | Keil µVision |
| Simulation Tool | Proteus |
| Hardware Platform | LPC2148 Development Board |
| Display Interface | 16x2 LCD |
| Input Interface | 4x4 Keypad |
| Version Control | GitHub |

### Development Workflow

The project was developed using the following workflow:

```mermaid
flowchart TD
    A[Embedded C Coding] --> B[Keil µVision]
    B --> C[Compile and Build]
    C --> D[Generate HEX File]
    D --> E[Proteus Simulation]
    E --> F[Functional Testing]
    F --> G[Observe Results]
```

**Development Steps:**

1. Write the Embedded C program in Keil µVision.
2. Compile the program and generate the HEX file.
3. Load the HEX file into the LPC2148 microcontroller in Proteus.
4. Run the simulation.
5. Test the sensors, keypad, LCD, operating modes, and emergency stop.
6. Observe the system output and verify the functionality.

## 🔄 System Working Principle

1. The soil moisture sensor provides soil moisture information.
2. The LM35 sensor provides temperature information.
3. The LPC2148 reads and processes the sensor inputs.
4. The user can select the required operating mode using the keypad.
5. In automatic mode, the system uses the configured moisture limit.
6. In manual mode, the user controls the motor indication through the keypad.
7. In scheduled mode, the RTC provides the time information for scheduled operation.
8. The LCD displays the system status and settings.
9. The LED indicates the motor/pump status.
10. The emergency stop option stops the operation.

## 📸 Project Gallery

### 1. Project Overview

![Project Overview](Images/01-project-overview.jpg)

### 2. Hardware Connections

![Hardware Connections](Images/02-hardware-connections.jpg)

### 3. Keypad Operation

![Keypad Operation](Images/03-keypad-operation.jpg)

### 4. Sensor Monitoring

| Soil Moisture Sensor 1 | Soil Moisture Sensor |
|---|---|
| ![Soil Moisture Sensor 1](Images/04-soil-moisture-sensor1.jpg) | ![Soil Moisture Sensor](Images/05-soil-moisture-sensor.jpg) |

![LM35 Temperature Sensor](Images/06-lm35-temperature-sensor.jpg)

### 5. Automatic Mode

| Automatic Mode OFF | Automatic Mode ON |
|---|---|
| ![Automatic Mode OFF](Images/07-automated-mode-off.jpg) | ![Automatic Mode ON](Images/08-automated-mode-on.jpg) |

### 6. Dry Limit Configuration

| Dry Limit Setting | Dry Limit Set |
|---|---|
| ![Dry Limit Set](Images/09-Dry-limit-set.jpg) | ![Dry Limit Set 1](Images/10-Dry-limit-set1.jpg) |

### 7. Manual Mode

| Manual Mode OFF | Manual Mode ON |
|---|---|
| ![Manual Mode OFF](Images/11-manual-mode-off.jpg) | ![Manual Mode ON](Images/12-manual-mode-on.jpg) |

### 8. Scheduled Mode

| Schedule Time | Schedule Time Set |
|---|---|
| ![Schedule Time](Images/13-schedule-time.jpg) | ![Schedule Time Set](Images/14-schedule-time-set.jpg) |

### 9. RTC Time Configuration

| Set Time | Time Configuration |
|---|---|
| ![Set Time](Images/15-set-time.jpg) | ![Set Time 1](Images/16-set-time1.jpg) |

### 10. Maximum Runtime Configuration

| Maximum Runtime | Maximum Runtime Set |
|---|---|
| ![Maximum Runtime](Images/17-Max-Runtime.jpg) | ![Maximum Runtime Set](Images/18-Max-Runtime-set.jpg) |

### 11. Emergency Stop

![Emergency Stop](Images/19-Emergency-stop.jpg)

## 📂 Repository Structure

```text
AGROTIMER-ARM-LPC2148/
│
├── Images/
│   ├── 01-project-overview.jpg
│   ├── 02-hardware-connections.jpg
│   ├── 03-keypad-operation.jpg
│   ├── 04-soil-moisture-sensor1.jpg
│   ├── 05-soil-moisture-sensor.jpg
│   ├── 06-lm35-temperature-sensor.jpg
│   ├── 07-automated-mode-off.jpg
│   ├── 08-automated-mode-on.jpg
│   ├── 09-Dry-limit-set.jpg
│   ├── 10-Dry-limit-set1.jpg
│   ├── 11-manual-mode-off.jpg
│   ├── 12-manual-mode-on.jpg
│   ├── 13-schedule-time.jpg
│   ├── 14-schedule-time-set.jpg
│   ├── 15-set-time.jpg
│   ├── 16-set-time1.jpg
│   ├── 17-Max-Runtime.jpg
│   ├── 18-Max-Runtime-set.jpg
│   └── 19-Emergency-stop.jpg
│
├── Documentation/
│   └── AgroTimer_Professional_Project_Report.docx
│
├── keil/
│
├── proteus/
│
└── README.md
```

## 🚀 How to Run the Project

### Using Keil µVision

1. Open the Keil µVision software.
2. Open the AgroTimer project.
3. Check the source files.
4. Compile the project.
5. Generate the HEX file.
6. Verify that the build completes successfully.

### Using Proteus

1. Open Proteus Design Suite.
2. Open the `AGRO.DSN` simulation file.
3. Select the LPC2148 microcontroller.
4. Load the generated HEX file.
5. Check the component connections.
6. Start the simulation.
7. Test the keypad, sensors, LCD, and operating modes.

## 🧪 Testing and Validation

The following functions were checked during project testing:

- LCD initialization and display.
- Keypad input operation.
- Soil moisture sensor input.
- LM35 temperature sensor input.
- Automatic mode operation.
- Manual mode operation.
- RTC-based scheduling.
- Dry limit configuration.
- Maximum runtime configuration.
- Emergency stop operation.
- LED motor status indication.

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- ARM7 LPC2148 microcontroller programming.
- Embedded C programming.
- GPIO interfacing.
- LCD interfacing.
- Keypad interfacing.
- Sensor interfacing.
- RTC-based scheduling.
- Embedded system simulation using Proteus.
- Compilation and debugging using Keil µVision.
- Hardware and software integration.

## 🔮 Future Enhancements

- Real water pump integration.
- Wireless monitoring using IoT.
- Mobile application integration.
- Cloud-based plant monitoring.
- Advanced sensor calibration.
- Multiple plant-zone monitoring.

## 📄 Project Documentation

[📥 View AgroTimer Professional Project Report (Word)](Documentation/AgroTimer_Professional_Project_Report.docx)

## 👨‍💻 Author

**Pavan Kalyan**

Embedded Systems Learner | ARM7 LPC2148 | Embedded C

GitHub: [Pavan231702](https://github.com/Pavan231702)

**Project:** AgroTimer – Intelligent Plant Monitoring and Automated Irrigation System

---

**AgroTimer — Smart Monitoring. Controlled Irrigation. Embedded Intelligence.**