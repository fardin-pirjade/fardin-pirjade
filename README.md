<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Fardin Pirjade, Embedded Systems, IoT and Robotics Engineer"/>
</p>

<p align="center">
  <a href="https://mail.google.com/mail/?view=cm&fs=1&to=fardinpirjade76@gmail.com"><img src="https://img.shields.io/badge/Email-fardinpirjade76%40gmail.com-1f3a5f?style=flat-square&logo=gmail&logoColor=white" alt="Email: fardinpirjade76@gmail.com"/></a>
  <a href="https://www.linkedin.com/in/fardinpirjade-vu27fp"><img src="https://img.shields.io/badge/LinkedIn-fardinpirjade--vu27fp-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</p>

### 1 · Overview

I build connected products **end to end, from idea to working MVP**: circuits and multi-layer PCBs, firmware, motors and sensors, wireless links, and the software around them. My work spans rehab medical devices, industrial IoT, an acoustic camera and competition robots.

I'm looking for **embedded systems, IoT and robotics** roles.

### 2 · Features

- **Product Development:** Idea → prototype → MVP, with enclosure design and the right standards for each product
- **PCB Design:** 1–4 layer boards in KiCad, EasyEDA and Altium, from schematic to Gerbers
- **Firmware:** Embedded C/C++ on ESP32, STM32, Arduino and Raspberry Pi; bare-metal and FreeRTOS
- **Software:** Python for DSP, simulation and data tools; IoT dashboards; Git
- **Robotics &amp; Motors:** DC, stepper, servo and BLDC control; autonomous paths and vision
- **Sensing &amp; IoT:** IMUs, biosignals, audio, gas, current; Wi-Fi, BLE, ESP-NOW, MQTT, CAN, OTA
- **Power:** Li-ion charging, USB-C, regulated rails and protection
- **Radio:** Licensed amateur radio operator, General Grade, **VU27FP**

### 3 · Functional Block Diagram

<p align="center"><img src="./assets/block-diagram.svg" width="100%" alt="Sense: IMUs, EMG, microphones, gas sensors. Process: ESP32, STM32, Arduino, Raspberry Pi. Actuate: DC, stepper, servo and BLDC motors."/></p>

<p align="center"><img src="./assets/stackup.svg" width="100%" alt="PCB stack-up: a 4-layer board separates into signal, ground, power and signal layers while vias show which layers they connect"/></p>

### 4 · Projects

<table>
<tr>
<td width="50%" valign="top">
<h4>🎙️ DhwaniCam: Acoustic Camera</h4>
Shows where a sound comes from as a heat map on a camera image, for finding air leaks and machine faults, at about ₹6,000 in parts. 16 MEMS mics on a 4-layer PCB, ESP32-S3 firmware streaming every channel over Wi-Fi, and Python beamforming that locates 3 sources within 5 mm at 1 m <i>in simulation</i>.
<br/><br/>
<img src="https://img.shields.io/badge/ESP32--S3-E7352C?style=flat-square&logo=espressif&logoColor=white"/>
<img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Simulation_Validated-0969da?style=flat-square"/>
<br/><a href="https://github.com/fardin-pirjade/DhawaniCam"><b>Repo →</b></a>
</td>
<td width="50%" valign="top">
<h4>⚙️ Smart Predictive Maintenance</h4>
Industrial IoT node that tracks motor vibration (MPU6050), temperature (TMP117) and current (INA219) to flag faults before breakdowns, with local OLED and buzzer alerts. Tested on a DC motor rig and presented as a paper at the International Conference on STEM (Dec 2025).
<br/><br/>
<img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white"/>
<img src="https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white"/>
<img src="https://img.shields.io/badge/IoT-0f766e?style=flat-square"/>
<img src="https://img.shields.io/badge/Built_%26_Tested-2ea043?style=flat-square"/>
<br/><a href="https://github.com/fardin-pirjade/Smart-Predictive-Maintenance-System"><b>Repo →</b></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h4>🤖 RoboCore S3: Robot Controller</h4>
4-layer ESP32-S3 robot controller with a protected 12 V input, split power plane for 12 V, 6.5 V, 5 V and 3.3 V rails, motor driver and 4 polyfused servo outputs, current sensing, IMU, encoders, OLED and I²C/UART expansion.
<br/><br/>
<img src="https://img.shields.io/badge/ESP32--S3-E7352C?style=flat-square&logo=espressif&logoColor=white"/>
<img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white"/>
<img src="https://img.shields.io/badge/Motor_Control-555?style=flat-square"/>
<img src="https://img.shields.io/badge/Design_Complete-bf8700?style=flat-square"/>
<br/><a href="https://github.com/fardin-pirjade/Robot-Control-PCB"><b>Repo →</b></a>
</td>
<td width="50%" valign="top">
<h4>🌫️ IoT Air Quality Monitor</h4>
Battery-powered ESP8266 (ESP-12E) board with an MQ-135 gas sensor, OLED header, USB-C programming via CH340C and Li-ion charging (TP4056, MT3608 boost).
<br/><br/>
<img src="https://img.shields.io/badge/ESP8266-E7352C?style=flat-square&logo=espressif&logoColor=white"/>
<img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white"/>
<img src="https://img.shields.io/badge/IoT-0f766e?style=flat-square"/>
<img src="https://img.shields.io/badge/Design_Complete-bf8700?style=flat-square"/>
<br/><a href="https://github.com/fardin-pirjade/IoT-based-Air-Quality-Monitoring-System"><b>Repo →</b></a>
</td>
</tr>
</table>

<details>
<summary><b>More Builds</b></summary>

| Build | What It Is |
|---|---|
| Light Tracker 360 | Single-axis solar tracker using light sensors and a NEMA 17 stepper motor (L298N driver) |
| Multipurpose Robot | Fire detection, obstacle avoidance and line following, with Bluetooth control |
| Bluetooth RC Car | Arduino car driven from a phone over Bluetooth |
| Visitor Counter &amp; Bell | Counter and alert built only from discrete logic (CD4026, BC547) |
| NRL Robots | Code for National Robotics League competition robots → [NRL](https://github.com/fardin-pirjade/NRL) |

</details>

### 5 · Experience

| Role | Organisation | Period |
|---|---|---|
| **Technical Lead** | **SOUL3**, a student-led medtech startup incubated at RIIDL, Somaiya Vidyavihar University<br/>Hardware, firmware and product development for 3 rehab medical devices, now working prototypes | Jul 2026 – Present |
| **Hardware Product Development Intern** | **Vayugna Labs**<br/>**Portable multi-parameter air quality monitor** (open-source hardware): designed a single-PCB ESP32-S3 monitor that tracks 9 parameters (PM1.0 to PM10, NDIR CO₂, VOC, NOx, temperature, humidity) with Sensirion SEN63C and SGP41 sensors, a low-noise 3.3 V supply, a protected 18650 battery with dual USB-C and pogo-pin dock charging, and a ~₹5,000 BOM that rivals ₹18K–₹33K commercial monitors.<br/>**Berlin U-Bahn live map display:** designed the PCB and firmware for a wall display that shows real-time train positions on 214 RGB LEDs across 9 lines, using an ESP32-S3 and an open transit API, with a clock, automatic brightness and power limiting to run from USB-C. | Aug 2026 – Present |
| **Robotics Educator** (Part-time) | **OLL**<br/>Robotics and AI sessions for 1,500+ students at 10+ Mumbai schools | Aug 2026 – Dec 2026 |
| **Electronics &amp; Programming Intern, FIRST Robotics Competition (FRC)** | **The Innovation Story**<br/>Contributed to 5 robots for 3 teams, covering wiring harnesses, autonomous path planning and vision setup. Two teams won the Ankara and Başkent Regionals and competed at the World Championship, Houston | Jan 2026 – Apr 2026 |
| **Robotics Intern, National Robotics League (NRL)** | **The Innovation Story**<br/>Contributed to NRL Season 1 robot development and the competition control system, applying embedded systems and electronics in a professional R&amp;D environment | Sep 2025 – Dec 2025 |
| **Technical Team Member** | **Atharva Satellite Ground Station**<br/>UHF/VHF antennas and seminars on satellite communication and RF | Aug 2024 – Aug 2025 |

### 6 · Certifications

- Amateur Radio Licence, **General Grade (VU27FP)**, WPC Wing, Department of Telecommunications, Government of India, 2025
- VLSI SoC Design using Verilog, Maven Silicon, 2024
- Industrial, Humanoid &amp; Service Robotics Training, 2024

### 7 · Now Learning

`STM32 HAL + FreeRTOS` · `ROS 2` · `Control Systems` · `Robot Kinematics`

---

<sub>Rev 2026.11 · B.E. in Electronics &amp; Telecommunication Engineering (E&amp;TC), Atharva College of Engineering, University of Mumbai, 2027 · 73 de VU27FP 📻</sub>
