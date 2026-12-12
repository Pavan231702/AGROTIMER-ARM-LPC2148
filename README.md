AgroTimer – Intelligent Plant Monitoring and Automated Irrigation System



Overview



AgroTimer is an embedded systems project developed using the ARM7 LPC2148 microcontroller. It is designed to demonstrate intelligent plant monitoring and automated irrigation through sensor interfacing, embedded C programming, and peripheral control.



The system monitors soil moisture and temperature, supports automatic and manual irrigation modes, and provides user interaction through an LCD and keypad.



Key Features



\- Soil Moisture Monitoring: Reads soil moisture sensor data through the microcontroller's ADC.

\- Temperature Monitoring: Interfaces with an LM35 temperature sensor.

\- Automatic Irrigation: Controls the irrigation indication based on soil moisture conditions.

\- Manual Control: Allows user interaction through a keypad.

\- LCD Interface: Displays system status and sensor-related information.

\- RTC Scheduling: Supports time-based irrigation functionality.

\- Interrupt Handling: Demonstrates interrupt-based control and emergency-stop functionality.

\- Pump Status Indication: Uses an LED to represent the pump's operating state.



Hardware Components



\- ARM7 LPC2148 microcontroller development board

\- Soil moisture sensor

\- LM35 temperature sensor

\- 16×2 LCD

\- 4×4 matrix keypad

\- RTC functionality

\- LED indicator

\- Supporting electronic components and connections



Software and Development Tools



Tool| Purpose

Keil µVision| Embedded C development and compilation

Proteus| Circuit design and simulation

Embedded C| Firmware development

ARM7 LPC2148| Target microcontroller



Project Structure



AGROTIMER-ARM-LPC2148/

│

├── Keil\_Project/

│   ├── main.c

│   ├── adc.c / adc.h

│   ├── lcdproj.c / lcdproj.h

│   ├── delay.c / delay.h

│   ├── gpio.c / gpio.h

│   ├── keypadproj.c / keypadproj.h

│   ├── rtc.c / rtc.h

│   ├── irrigation.c / irrigation.h

│   ├── menu.c / menu.h

│   ├── timer.c

│   ├── uart.c / uart.h

│   ├── interruptproj.c / interruptproj.h

│   ├── defines.h

│   ├── interrupt.h

│   ├── Startup.s

│   ├── proj.uvproj

│   └── proj.hex

│

├── Proteus/

│   └── AGRO.DSN

│

├── Documentation/

│

├── .gitignore

└── README.md



Build Instructions



1\. Clone or download this repository.

2\. Open "Keil\_Project/proj.uvproj" in Keil µVision.

3\. Build the project using Project → Build Target or press "F7".

4\. Check the build output for compilation errors.

5\. Use the generated HEX firmware file with the corresponding hardware or Proteus microcontroller configuration.



Proteus Simulation



1\. Open Proteus.

2\. Load "Proteus/AGRO.DSN".

3\. Verify the circuit and component connections.

4\. Configure the microcontroller with the appropriate firmware HEX file.

5\. Run the simulation and observe the system operation.



Project Validation



\- Keil project compilation verified successfully with 0 errors.

\- Proteus design file opened successfully.

\- Hardware functionality was tested on the LPC2148 development board.



Important Note



The LED represents the irrigation pump's operating status in this project. It is an indicator and not a physical water pump.



Learning Outcomes



This project demonstrates practical implementation of:



\- ARM7 microcontroller programming

\- Embedded C development

\- ADC and sensor interfacing

\- LCD and keypad interfacing

\- GPIO configuration

\- RTC and timer functionality

\- Interrupt handling

\- Modular embedded firmware development



Author



Pavan Kalyan



Embedded Systems Project

ARM7 LPC2148 | Embedded C | Keil µVision | Proteus

