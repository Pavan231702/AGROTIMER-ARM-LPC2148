# 🌱 AgroTimer
## Intelligent Plant Monitoring and Automated Irrigation System

**An ARM7 LPC2148-Based Embedded Systems Mini Project**

![Project Overview](Images/01-project-overview.jpg)

![ARM7 LPC2148](https://img.shields.io/badge/Microcontroller-ARM7%20LPC2148-blue)
![Embedded C](https://img.shields.io/badge/Language-Embedded%20C-green)
![Keil](https://img.shields.io/badge/IDE-Keil%20µVision-orange)
![Proteus](https://img.shields.io/badge/Simulation-Proteus-purple)
![Project](https://img.shields.io/badge/Project-Completed-success)

---

## 📌 About the Project

**AgroTimer** is an intelligent plant monitoring and automated irrigation system developed using the **ARM7 LPC2148 microcontroller**.

The system monitors soil moisture and temperature conditions and provides automatic and manual irrigation control. Users can configure operating settings through a 4×4 keypad and view system information on a 16×2 LCD.

The project also includes RTC-based scheduling, dry-limit configuration, maximum runtime settings and an emergency stop function.

It demonstrates practical embedded-system development using Embedded C, sensor interfacing and microcontroller peripherals.

## 🎯 Project Objectives

- Monitor soil moisture conditions.
- Measure temperature using an LM35 sensor.
- Implement automatic and manual operating modes.
- Configure system settings using a 4×4 keypad.
- Display readings and system status on an LCD.
- Support RTC-based scheduling.
- Configure dry limits and maximum runtime.
- Implement an emergency stop function.

## ⚙️ Key Features

| Feature | Function |
|---|---|
| Soil Moisture Monitoring | Monitors soil moisture sensor input |
| Temperature Monitoring | Reads temperature using LM35 |
| Automatic Mode | Controls irrigation status based on the configured dry limit |
| Manual Mode | Allows manual operation through the keypad |
| LCD Interface | Displays readings and system information |
| Keypad Interface | Allows user input and menu navigation |
| RTC Scheduling | Supports scheduled operation |
| Dry Limit Setting | Configures the soil moisture threshold |
| Maximum Runtime | Sets the maximum operating duration |
| Emergency Stop | Stops the operation when required |

## 🔧 Hardware Components

| Component | Purpose |
|---|---|
| ARM7 LPC2148 Development Board | Main controller |
| Soil Moisture Sensor | Soil condition monitoring |
| LM35 Temperature Sensor | Temperature measurement |
| 16×2 LCD | Display interface |
| 4×4 Matrix Keypad | User input |
| LED | Irrigation motor status indication |
| RTC | Time-based scheduling |
| Connecting Wires | Hardware interfacing |

**Implementation note:** An LED is used to represent the irrigation motor/pump status during the demonstration. A physical water pump is not connected.

## 💻 Software and Development Tools

| Tool | Application |
|---|---|
| Embedded C | Firmware programming |
| Keil µVision | Code development and compilation |
| Proteus Design Suite | Circuit design and simulation |
| ARM7 LPC2148 | Embedded controller platform |

## 🔄 System Working Principle

1. The LPC2148 initializes the connected peripherals.
2. The soil moisture sensor provides soil condition information.
3. The LM35 sensor provides temperature readings.
4. The LCD displays system information.
5. The user selects automatic or manual mode using the keypad.
6. In automatic mode, the soil moisture input is compared with the configured dry limit.
7. The LED indicates the irrigation motor/pump status.
8. RTC scheduling and maximum runtime settings support controlled operation.
9. The emergency stop function allows the user to stop the operation.

---

# 📸 Project Gallery

The following photographs show the project hardware, sensor connections, keypad operation and different system configurations.

### 1. Hardware Setup

![Project Overview](Images/01-project-overview.jpg)

![Hardware Connections](Images/02-hardware-connections.jpg)

### 2. Keypad and Sensor Interfacing

![Keypad Operation](Images/03-keypad-operation.jpg)

![Soil Moisture Sensor 1](Images/04-soil-moisture-sensor1.jpg)

![Soil Moisture Sensor](Images/05-soil-moisture-sensor.jpg)

![LM35 Temperature Sensor](Images/06-lm35-temperature-sensor.jpg)

### 3. Automatic Mode

| Automatic Mode OFF | Automatic Mode ON |
|---|---|
| ![Automatic OFF](Images/07-automated-mode-off.jpg) | ![Automatic ON](Images/08-automated-mode-on.jpg) |

### 4. Dry Limit Configuration

| Dry Limit Setting | Dry Limit Configuration |
|---|---|
| ![Dry Limit](Images/09-Dry-limit-set.jpg) | ![Dry Limit Set](Images/10-Dry-limit-set1.jpg) |

### 5. Manual Mode

| Manual Mode OFF | Manual Mode ON |
|---|---|
| ![Manual OFF](Images/11-manual-mode-off.jpg) | ![Manual ON](Images/12-manual-mode-on.jpg) |

### 6. RTC Scheduling and Time Configuration

| Schedule Time | Schedule Time Set |
|---|---|
| ![Schedule Time](Images/13-schedule-time.jpg) | ![Schedule Time Set](Images/14-schedule-time-set.jpg) |

| Set Time | Time Configuration |
|---|---|
| ![Set Time](Images/15-set-time.jpg) | ![Time Configuration](Images/16-set-time1.jpg) |

### 7. Maximum Runtime and Emergency Stop

| Maximum Runtime | Maximum Runtime Set |
|---|---|
| ![Maximum Runtime](Images/17-Max-Runtime.jpg) | ![Maximum Runtime Set](Images/18-Max-Runtime-set.jpg) |

**Emergency Stop**

![Emergency Stop](Images/19-Emergency-stop.jpg)

---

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
│   └── Keil project files
│
├── proteus/
│   └── AGRO.DSN and simulation files
│
└── README.md
```

## 🚀 How to Run the Project

### Keil µVision

1. Open Keil µVision.
2. Open the project file from the `keil` folder.
3. Verify the target microcontroller and project settings.
4. Build the project.
5. Check the compilation output.

### Proteus

1. Open Proteus Design Suite.
2. Open `AGRO.DSN` from the `proteus` folder.
3. Verify the circuit connections.
4. Load the generated HEX file if required.
5. Run the simulation and observe the system operation.

## 🧪 Testing and Validation

The project was developed and tested using Keil µVision and Proteus.

The following functions were checked:

- Sensor input monitoring.
- LCD display operation.
- Keypad input and configuration.
- Automatic and manual modes.
- Dry-limit configuration.
- RTC scheduling and time setting.
- Maximum runtime configuration.
- Emergency stop.
- LED-based irrigation status indication.

## 📚 Learning Outcomes

This project provided practical experience in:

- ARM7 LPC2148 microcontroller programming.
- Embedded C programming.
- GPIO interfacing.
- LCD and keypad interfacing.
- Sensor interfacing.
- RTC-based scheduling.
- Embedded firmware development.
- Keil compilation and Proteus simulation.
- Hardware and software integration.

## 🔮 Future Enhancements

- Physical water pump integration with a suitable driver circuit.
- Wi-Fi or Bluetooth-based monitoring.
- Mobile application control.
- Sensor data logging.
- Multiple plant-zone monitoring.
- Solar-powered irrigation system.

## 📄 Project Documentation

The detailed project report is available below:

**[📥 View AgroTimer Professional Project Report (Word)](Documentation/AgroTimer_Professional_Project_Report.docx)**

---

## 👨‍💻 Author

**Pavan Kalyan**

Embedded Systems Learner | ARM7 LPC2148 | Embedded C

GitHub: [Pavan231702](https://github.com/Pavan231702)

**Project:** AgroTimer – Intelligent Plant Monitoring and Automated Irrigation System

---

*AgroTimer — Smart Monitoring. Controlled Irrigation. Embedded Intelligence.*