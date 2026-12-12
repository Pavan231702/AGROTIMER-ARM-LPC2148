\# 🌱 AgroTimer



\### Intelligent Plant Monitoring and Automated Irrigation System



\\<p align="center">

\&#x20; \\<strong>An ARM7 LPC2148-Based Embedded Systems Mini Project\\</strong>

\\</p>



\\<p align="center">

\&#x20; \\<img src="Images/01-project-overview\\.jpg" alt="AgroTimer Project Overview" width="700">

\\</p>



\\<p align="center">

\&#x20; \\<img src="\[https://img.shields.io/badge/Platform-ARM7%20LPC2148-blue](https://img.shields.io/badge/Platform-ARM7%20LPC2148-blue)" alt="Platform">

\&#x20; \\<img src="\[https://img.shields.io/badge/Language-Embedded%20C-green](https://img.shields.io/badge/Language-Embedded%20C-green)" alt="Language">

\&#x20; \\<img src="\[https://img.shields.io/badge/IDE-Keil%20µVision-orange](https://img.shields.io/badge/IDE-Keil%20µVision-orange)" alt="IDE">

\&#x20; \\<img src="\[https://img.shields.io/badge/Simulation-Proteus-purple](https://img.shields.io/badge/Simulation-Proteus-purple)" alt="Simulation">

\&#x20; \\<img src="\[https://img.shields.io/badge/Status-Project%20Completed-success](https://img.shields.io/badge/Status-Project%20Completed-success)" alt="Status">

\\</p>



\---



\## 1. Project Overview



\*\*AgroTimer\*\* is an intelligent plant monitoring and automated irrigation system developed using the \*\*ARM7 LPC2148 microcontroller\*\*.



The project is designed to monitor soil moisture and temperature conditions and provide automatic or manual irrigation control. It also includes keypad-based configuration, real-time clock scheduling, dry-limit adjustment, maximum runtime configuration, and an emergency stop function.



The system uses an LCD to display sensor readings, operating modes, and configuration information.



The project demonstrates the practical application of embedded C programming, microcontroller interfacing, sensor integration, and hardware simulation.



\## 2. Project Objectives



\- Monitor soil moisture conditions.

\- Measure temperature using the LM35 sensor.

\- Implement automatic and manual operating modes.

\- Allow users to configure settings through a 4×4 keypad.

\- Display system information on a 16×2 LCD.

\- Support scheduled operation using RTC functionality.

\- Provide maximum runtime and emergency stop controls.

\- Understand ARM7 microcontroller-based embedded system development.



\## 3. Key Features



| Feature                  | Description                                                                    |

| ------------------------ | ------------------------------------------------------------------------------ |

| Soil Moisture Monitoring | Monitors the soil moisture sensor input.                                       |

| Temperature Monitoring   | Measures temperature using the LM35 sensor.                                    |

| Automatic Mode           | Controls the irrigation indicator based on the configured soil moisture limit. |

| Manual Mode              | Allows manual control through the keypad.                                      |

| LCD Display              | Displays readings, settings, and operating status.                             |

| Keypad Interface         | Provides menu navigation and user input.                                       |

| RTC Scheduling           | Supports scheduled operation.                                                  |

| Dry Limit Setting        | Allows adjustment of the soil moisture threshold.                              |

| Maximum Runtime          | Provides a configurable runtime limit.                                         |

| Emergency Stop           | Allows the user to stop the operation immediately.                             |



\## 4. Hardware Components



| Component                      | Purpose                                 |

| ------------------------------ | --------------------------------------- |

| ARM7 LPC2148 Development Board | Main microcontroller platform           |

| Soil Moisture Sensor           | Soil moisture monitoring                |

| LM35 Temperature Sensor        | Temperature measurement                 |

| 16×2 LCD                       | Information display                     |

| 4×4 Matrix Keypad              | User input and configuration            |

| LED                            | Irrigation motor/pump status indication |

| RTC                            | Time-based scheduling                   |

| Connecting Wires               | Hardware interfacing                    |



\*\*Important implementation note:\*\* The LED represents the irrigation motor/pump operating status in the project demonstration. A physical water pump is not connected.



\## 5. Software and Development Tools



\- \*\*Programming Language:\*\* Embedded C

\- \*\*Microcontroller:\*\* ARM7 LPC2148

\- \*\*IDE:\*\* Keil µVision

\- \*\*Simulation Software:\*\* Proteus Design Suite

\- \*\*Header File:\*\* `lpc214x.h` / device-specific LPC2148 header

\- \*\*Development Platform:\*\* Windows



\## 6. System Working Principle



The AgroTimer system follows this operating sequence:



1\. The LPC2148 microcontroller initializes the connected peripherals.

2\. The soil moisture sensor provides soil condition information.

3\. The LM35 sensor provides temperature information.

4\. The LCD displays the available readings and system status.

5\. The user selects automatic or manual mode using the keypad.

6\. In automatic mode, the system compares the soil moisture input with the configured dry limit.

7\. The irrigation status is indicated through an LED.

8\. RTC scheduling and maximum runtime settings support controlled operation.

9\. The emergency stop function allows the user to stop the operation.



\## 7. Project Photographs



The following photographs document the hardware setup, sensor connections, user interface, and different operating modes.



\### Hardware Setup



\\<p align="center">

\&#x20; \\<img src="Images/01-project-overview\\.jpg" width="48%" alt="Project Overview">

\&#x20; \\<img src="Images/02-hardware-connections.jpg" width="48%" alt="Hardware Connections">

\\</p>



\### Keypad and Sensor Interfacing



\\<p align="center">

\&#x20; \\<img src="Images/03-keypad-operation.jpg" width="48%" alt="Keypad Operation">

\&#x20; \\<img src="Images/04-soil-moisture-sensor1.jpg" width="48%" alt="Soil Moisture Sensor">

\\</p>



\\<p align="center">

\&#x20; \\<img src="Images/05-soil-moisture-sensor.jpg" width="48%" alt="Soil Moisture Sensor Setup">

\&#x20; \\<img src="Images/06-lm35-temperature-sensor.jpg" width="48%" alt="LM35 Temperature Sensor">

\\</p>



\### Automatic Mode



\\<p align="center">

\&#x20; \\<img src="Images/07-automated-mode-off.jpg" width="48%" alt="Automatic Mode OFF">

\&#x20; \\<img src="Images/08-automated-mode-on.jpg" width="48%" alt="Automatic Mode ON">

\\</p>



\### Dry Limit Configuration



\\<p align="center">

\&#x20; \\<img src="Images/09-Dry-limit-set.jpg" width="48%" alt="Dry Limit Setting">

\&#x20; \\<img src="Images/10-Dry-limit-set1.jpg" width="48%" alt="Dry Limit Configuration">

\\</p>



\### Manual Mode



\\<p align="center">

\&#x20; \\<img src="Images/11-manual-mode-off.jpg" width="48%" alt="Manual Mode OFF">

\&#x20; \\<img src="Images/12-manual-mode-on.jpg" width="48%" alt="Manual Mode ON">

\\</p>



\### RTC Scheduling and Time Configuration



\\<p align="center">

\&#x20; \\<img src="Images/13-schedule-time.jpg" width="48%" alt="Schedule Time">

\&#x20; \\<img src="Images/14-schedule-time-set.jpg" width="48%" alt="Schedule Time Configuration">

\\</p>



\\<p align="center">

\&#x20; \\<img src="Images/15-set-time.jpg" width="48%" alt="Set Time">

\&#x20; \\<img src="Images/16-set-time1.jpg" width="48%" alt="Time Configuration">

\\</p>



\### Maximum Runtime and Emergency Stop



\\<p align="center">

\&#x20; \\<img src="Images/17-Max-Runtime.jpg" width="48%" alt="Maximum Runtime">

\&#x20; \\<img src="Images/18-Max-Runtime-set.jpg" width="48%" alt="Maximum Runtime Configuration">

\\</p>



\\<p align="center">

\&#x20; \\<img src="Images/19-Emergency-stop.jpg" width="48%" alt="Emergency Stop">

\\</p>



\## 8. Project Repository Structure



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

│   └── AgroTimer\_Professional\_Project\_Report.docx

│

├── keil/

│   └── Keil project files

│

├── proteus/

│   └── AGRO.DSN and simulation files

│

└── README.md

```



\## 9. How to Open the Project



\### Keil µVision



1\. Open Keil µVision.

2\. Navigate to the `keil` folder.

3\. Open the project file (`.uvproj` or `.uvprojx`).

4\. Check the target device and project configuration.

5\. Build the project.

6\. Verify the compilation results.



\### Proteus Simulation



1\. Open Proteus Design Suite.

2\. Navigate to the `proteus` folder.

3\. Open `AGRO.DSN`.

4\. Verify the component connections.

5\. Load the generated HEX file if required by the simulation configuration.

6\. Run the simulation and observe the system operation.



\*Note: Use the project-specific configuration and HEX file generated by the Keil build.\*



\## 10. Testing and Validation



The project was developed and tested using Keil µVision and Proteus simulation.



The following functions were checked during project testing:



\- Sensor input monitoring.

\- LCD display operation.

\- Keypad input and configuration.

\- Automatic and manual operating modes.

\- Dry-limit configuration.

\- RTC scheduling and time setting.

\- Maximum runtime configuration.

\- Emergency stop operation.

\- LED-based irrigation status indication.



\## 11. Learning Outcomes



Through this project, practical knowledge was gained in:



\- ARM7 LPC2148 microcontroller programming.

\- Embedded C development.

\- GPIO interfacing.

\- LCD and keypad interfacing.

\- Sensor interfacing.

\- RTC-based scheduling.

\- Embedded system debugging.

\- Keil compilation and Proteus simulation.

\- Integration of multiple hardware peripherals.



\## 12. Future Enhancements



\- Integration of a physical water pump and driver circuit.

\- Wireless monitoring through Wi-Fi or Bluetooth.

\- Mobile application-based control.

\- Data logging and sensor history.

\- Multiple plant-zone monitoring.

\- Solar-powered operation.



\## 13. Project Documentation



The detailed project report is available in the repository:



📄 \[\*\*AgroTimer Professional Project Report (Word)\*\*](Documentation/AgroTimer\_Professional\_Project\_Report.docx)



\## 14. Author



\*\*Pavan Kalyan\*\*



Embedded Systems Learner | ARM7 LPC2148 | Embedded C



GitHub: \[Pavan231702](https://github.com/Pavan231702)



\*\*Project:\*\* AgroTimer – Intelligent Plant Monitoring and Automated Irrigation System



\---



\\<p align="center">   \\<strong>AgroTimer\\</strong>\\<br>   Smart Monitoring • Controlled Irrigation • Embedded Intelligence \\</p>



