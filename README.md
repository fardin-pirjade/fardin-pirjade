<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Fardin Pirjade, Embedded Systems, IoT and Robotics Engineer"/>
</p>

<p align="center">
  <a href="https://mail.google.com/mail/?view=cm&fs=1&to=fardinpirjade76@gmail.com"><img src="https://img.shields.io/badge/Email-fardinpirjade76%40gmail.com-1f3a5f?style=flat-square&logo=gmail&logoColor=white" alt="Email: fardinpirjade76@gmail.com"/></a>
  <a href="https://www.linkedin.com/in/fardinpirjade-vu27fp"><img src="https://img.shields.io/badge/LinkedIn-fardinpirjade--vu27fp-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</p>

### 1 · Overview

I'm a product-minded engineer who builds complete systems **end to end, from idea to working MVP**. I cover the full stack of a connected device: circuits and multi-layer PCBs, firmware, motor control and sensing, wireless connectivity, and the software around it, from structured multi-module codebases to data tools, simulations and dashboards.

I've built rehab medical devices, industrial IoT systems, an acoustic camera and competition robots, and I enjoy owning a product from the first sketch to a working prototype. I'm looking for **embedded systems, IoT and robotics** roles.

I've worked across **healthcare, industrial, robotics and consumer products**, and I adapt the design, standards and certifications to what each product needs.

### 2 · Features

- **Product Development:** Idea → requirements → prototype → MVP, including mechanical and enclosure design, and choosing the right standards and certifications for each product
- **PCB Design:** 1- to 4-layer boards in KiCad, EasyEDA and Altium, covering stack-up planning, schematic, layout, DFM, Gerbers and BOM
- **Embedded Firmware:** Embedded C/C++ on ESP32, STM32, Arduino and Raspberry Pi, both bare-metal and FreeRTOS, with ESP-IDF
- **Software:** Python for signal processing, simulation and data tools; large multi-module firmware projects; IoT dashboards and cloud data logging; Git-based workflows
- **Robotics:** Robot electronics and wiring, actuator control, autonomous path planning and vision-based targeting
- **Motor Control:** DC, stepper, servo and BLDC motors, with speed, position and torque control, drivers and encoders
- **Sensing:** IMUs, biosignals, microphones, gas and air quality, current and temperature, with data acquisition and filtering
- **IoT &amp; Connectivity:** Wi-Fi, BLE, ESP-NOW, MQTT and CAN, with over-the-air (OTA) firmware updates
- **Power:** Li-ion / LiPo charging, USB-C, buck and LDO rails, protection and isolation
- **Radio:** Licensed amateur radio operator, General Grade, call sign **VU27FP**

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
</td>
<td width="50%" valign="top">
<h4>⚙️ Smart Predictive Maintenance</h4>
Industrial IoT node that tracks motor vibration (MPU6050), temperature (TMP117) and current (INA219) to flag faults before breakdowns, with local OLED and buzzer alerts. Tested on a DC motor rig and presented as a paper at the International Conference on STEM (Dec 2025).
<br/><br/>
<img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white"/>
<img src="https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white"/>
<img src="https://img.shields.io/badge/IoT-0f766e?style=flat-square"/>
<img src="https://img.shields.io/badge/Built_%26_Tested-2ea043?style=flat-square"/>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h4>🤖 Robot Control PCB</h4>
4-layer ESP32-S3 controller with 12 V, 5 V, 3.3 V and servo rails, an IMU, motor driver and servo outputs, dual encoder inputs, UART/I²C expansion and over-current protection, so one board serves different robots.
<br/><br/>
<img src="https://img.shields.io/badge/ESP32--S3-E7352C?style=flat-square&logo=espressif&logoColor=white"/>
<img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white"/>
<img src="https://img.shields.io/badge/Motor_Control-555?style=flat-square"/>
<img src="https://img.shields.io/badge/Design_Complete-bf8700?style=flat-square"/>
</td>
<td width="50%" valign="top">
<h4>🌫️ IoT Air Quality Monitor</h4>
ESP32-based air quality monitor on a custom PCB, with an MQ135 gas sensor and OLED display, designed in KiCad as a compact standalone board.
<br/><br/>
<img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white"/>
<img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white"/>
<img src="https://img.shields.io/badge/IoT-0f766e?style=flat-square"/>
<img src="https://img.shields.io/badge/Design_Complete-bf8700?style=flat-square"/>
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
| **Electronics Engineering Intern** | **Vayugna Labs**<br/>Portable air quality monitor (concept to MVP) and a Berlin U-Bahn live map display (214 RGB LEDs, ESP32-S3) | Aug 2026 – Present |
| **Robotics Educator** (Part-time) | **OLL**<br/>Robotics and AI sessions for 1,500+ students at 10+ Mumbai schools | Aug 2026 – Present |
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
