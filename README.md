<div align="center">

<!-- HERO BANNER -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050914,35:0B3B66,70:4C1D95,100:A21CAF&height=220&section=header&text=Ocean%20Bhatnagar&fontSize=48&fontColor=FFFFFF&fontAlignY=37&desc=Embedded%20Systems%20%7C%20Firmware%20%7C%20IoT%20%7C%20PCB%20Design&descSize=19&descAlignY=62&descColor=67E8F9" width="100%" alt="Ocean Bhatnagar — Embedded Systems Banner" />

<a href="https://github.com/OceanBhatnagar">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&pause=1400&color=22D3EE&center=true&vCenter=true&width=720&lines=Bare-Metal+STM32+(ARM+Cortex-M4)+%26+Custom+RTOS+Kernels;FreeRTOS+Multitasking%2C+BSP+Drivers+%26+Kalman+Sensor+Fusion;Multi-Layer+Altium+PCB+Design+%26+Hardware+Bring-Up;ESP32%2C+Modbus%2FRS485%2C+MQTT%2C+BLE+%26+Real-Time+Telemetry" alt="Typing Focus Areas" />
</a>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ocean%20Bhatnagar-0B3B66?style=for-the-badge&logo=linkedin&logoColor=67E8F9)](https://www.linkedin.com/in/oceanbhatnagar/)
[![GitHub](https://img.shields.io/badge/GitHub-OceanBhatnagar-141852?style=for-the-badge&logo=github&logoColor=E879F9)](https://github.com/OceanBhatnagar)
[![Email](https://img.shields.io/badge/Email-oceanbhatnagar4002%40gmail.com-4C1D95?style=for-the-badge&logo=gmail&logoColor=67E8F9)](mailto:oceanbhatnagar4002@gmail.com)
[![Focus](https://img.shields.io/badge/Focus-Embedded%20Systems%20%26%20Hardware-6D28D9?style=for-the-badge&logo=arm&logoColor=FFFFFF)](#technical-stack)

<br/>

[About](#about-me) •
[Engineering Map](#engineering-stack--architecture) •
[Featured Projects](#featured-projects) •
[Technical Stack](#technical-stack) •
[All Repositories](#complete-project-index) •
[Connect](#connect)

</div>

---

## About Me

I design and build **embedded systems from hardware to firmware** — custom PCBs, microcontroller code, sensor interfacing, and connected IoT projects.

- **Firmware:** Bare-metal C and driver development on **STM32 (ARM Cortex-M4)**, including a custom task scheduler written from scratch.
- **Real-Time Systems:** Multitasking apps with **FreeRTOS** for smooth sensor reading, display updates, and motor/LED control.
- **Hardware & PCB Design:** 2-layer and 4-layer boards in **Altium Designer**, tested with **oscilloscopes**, **logic analyzers**, and multimeters.
- **IoT & Sensors:** **ESP32 / ESP-IDF** projects using **Wi-Fi, MQTT, BLE, RS485, Modbus, and GSM**, plus **Kalman filtering** and real-time dashboards.
- **Background:** **Bachelor of Technology in Industrial Internet of Things**, with internship experience in **New Product Development** and **Research & Development**.

---

## Engineering Stack & Architecture

```mermaid
flowchart LR
    subgraph HW["Hardware & PCB Layer"]
        PCB["Altium Designer\n2-Layer & 4-Layer PCBs"]
        SENS["Sensors & Actuators\nIMU • Baro • Flex • RFID • Gas"]
        DBG["Bring-Up & Debug\nOscilloscope • Logic Analyzer • SWD"]
    end

    subgraph FW["Firmware & RTOS Layer"]
        BM["Bare-Metal Drivers\nC • Inline ASM • Registers"]
        RTOS["RTOS & Scheduling\nFreeRTOS • Custom PendSV Kernel"]
        DSP["Control & Fusion\nKalman Filter • PWM • BSP"]
    end

    subgraph COM["Protocols & Telemetry"]
        BUS["On-Board Buses\nSPI • I2C • UART • QSPI"]
        IND["Field & Wireless\nRS485 • Modbus • BLE • GSM"]
        NET["Cloud & Visualization\nMQTT • TCP/IP • TFT/OLED • MATLAB"]
    end

    PCB --> BM
    SENS --> BUS
    BUS --> RTOS
    BM --> RTOS
    RTOS --> DSP
    DSP --> IND
    IND --> NET
    DBG -. "Timing & Signal Verification" .-> BUS
```

---

## Featured Projects

### 1. [ARM Cortex-M4 Preemptive Round-Robin Task Scheduler](https://github.com/OceanBhatnagar/ARM-Cortex-M4-Round-Robin-Task-Scheduler)
> **Bare-Metal RTOS Kernel from Scratch** · `STM32F410RB` · `Embedded C` · `Inline ARM Assembly` · `STM32CubeIDE`
- Built a preemptive round-robin scheduler without FreeRTOS or CMSIS-RTOS using **`SysTick`**, **`PendSV`**, and dual **`MSP`/`PSP`** stack pointers.
- Re-routed STM32 HAL timekeeping to `TIM6` so `SysTick` stays dedicated to tick accounting, task blocking/unblocking, and deterministic context switching.
- Designed manual stack-frame initialization, round-robin ready-queue rotation, and isolated per-task SRAM stacks.

### 2. [STM32 FreeRTOS Environmental Monitoring System](https://github.com/OceanBhatnagar/STM32-FreeRTOS-Based-Real-Time-Environmental-Monitoring-System-with-TFT-LCD-Dashboard)
> **Multitask Sensor Acquisition & TFT Dashboard** · `STM32F410RB` · `FreeRTOS` · `ILI9488 320×480 SPI`
- Integrates **DHT11**, **BMP280**, **MQ135**, and **internal RTC** inside a CMSIS-V2 FreeRTOS architecture running at `84 MHz`.
- Implemented custom **I2C/SPI/GPIO BSP drivers** with **mutex synchronization** for concurrent, race-free sensor access.
- Built a flicker-free **320×480 ILI9488 TFT LCD dashboard** with optimized partial UI redraws and structured telemetry cards.

### 3. [STM32 IMU-Driven Adaptive Lighting Controller](https://github.com/OceanBhatnagar/STM32-IMU-Driven-Adaptive-Lighting-Controller)
> **Sensor Fusion & Deterministic PWM Control** · `STM32F410RB` · `FreeRTOS` · `MPU6050` · `Kalman Filter`
- Implemented custom I2C drivers for **MPU6050** with interrupt-driven sampling and a **1D Kalman filter** to estimate clean roll angle from noisy accel/gyro signals.
- Validated filter response and real-time variables live using **STM32CubeMonitor**.
- Uses **FreeRTOS Task Notifications** for low-overhead wakeups driving dual-channel **TIM5 PWM** adaptive LED brightness.

### 4. [STM32F4 Custom 4-Layer PCB Design](https://github.com/OceanBhatnagar/STM32F4_PCB_DESIGN)
> **Custom MCU Development Board** · `Altium Designer` · `STM32F411CEU6` · `4-Layer Stackup`
- Designed a compact **4-layer STM32F411CEU6** development board from schematic capture to routed layout and 3D verification.
- Integrates onboard **MPU6050 IMU**, **BMP280 barometer**, **Micro-USB**, power regulation, and **Tag-Connect SWD** debug footprint.
- Verified MCU pinout constraints and alternate functions directly in **STM32CubeIDE**.

### 5. [Real-Time Human Hand Digital Twin](https://github.com/OceanBhatnagar/Real-Time-Human-Hand-Digital-Twin)
> **Wearable Telemetry + 3D Kinematic Simulation** · `ESP32` · `MQTT (50 Hz)` · `MATLAB`
- Streams live finger flexion (4 flex sensors) and wrist orientation (**MPU6050**) over Wi-Fi/MQTT at **50 Hz**.
- Drives a **15-DoF `rigidBodyTree`** 3D hand model in MATLAB with real-time filtering and WebSocket/MQTT compatibility.
- Includes synthetic sensor simulation and **24 gesture demonstrations across 8 actions** for imitation-learning experiments.

### 6. [Thrust Stand Carrier PCB Design](https://github.com/OceanBhatnagar/THRUST_STAND_PCB_DESIGN)
> **Propulsion Test Stand Hardware** · `Altium Designer` · `ESP32-DEVKITC-32E` · `Multi-Sensor Carrier`
- Carrier board interfacing **HX711** (thrust/load cell), **TCRT5000** (optical RPM), **ACS758** (current), **MAX6675** (temperature), and battery voltage divider.
- Includes **ESC PWM output**, local **SSD1306 OLED** telemetry header, **microSD logging**, and onboard step-down regulation to `3.3 V`.

### 7. [IoT Real-Time Parcel Tracking System](https://github.com/OceanBhatnagar/RealTime-Parcel-Tracking-System)
> **Smart India Hackathon 2024 Grand Finale (Hardware Edition)** · `ESP32` · `RFID` · `GPS` · `Firebase`
- End-to-end hardware logistics tracker combining **RFID tagging**, **GPS localization**, and environmental sensing on ESP32.
- Syncs parcel telemetry to **Firebase Realtime Database** for live movement tracking and event analytics.

---

## Technical Stack

| Domain | Technologies & Tools |
| :--- | :--- |
| **Languages** | ![Embedded C](https://img.shields.io/badge/Embedded_C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![ARM Assembly](https://img.shields.io/badge/ARM_Assembly-0091BD?style=flat-square&logo=arm&logoColor=white) ![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat-square&logo=mathworks&logoColor=white) |
| **MCU & RTOS Platforms** | ![STM32](https://img.shields.io/badge/STM32_Cortex--M4-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white) ![ESP32](https://img.shields.io/badge/ESP32_%2F_ESP32--S3-E7352C?style=flat-square&logo=espressif&logoColor=white) ![Arduino](https://img.shields.io/badge/ATmega328P_%2F_Arduino-00979D?style=flat-square&logo=arduino&logoColor=white) ![FreeRTOS](https://img.shields.io/badge/FreeRTOS-2E8B57?style=flat-square) |
| **Developer Tools** | `STM32CubeIDE` · `ESP-IDF` · `Altium Designer` · `Segger SystemView` · `STM32CubeMonitor` · `Arduino IDE` · `Saleae Logic 2` · `Git` |
| **Protocols & Interfaces** | `SPI` · `I2C` · `UART` · `QSPI` · `RS485` · `Modbus RTU` · `TCP/IP` · `MQTT` · `BLE` · `GSM` · `PWM` · `SWD` |
| **Hardware & Lab Skills** | `Multi-Layer PCB Layout` · `Schematic Capture` · `Logic Analyzer` · `Oscilloscope` · `Soldering & Rework` · `Multimeter` · `Logic-Level Shifting` |

---

## Complete Project Index

<details>
<summary><b>Bare-Metal STM32, RTOS & Low-Level Drivers (8 Projects)</b></summary>
<br/>

| Repository | Focus |
| :--- | :--- |
| [ARM-Cortex-M4-Round-Robin-Task-Scheduler](https://github.com/OceanBhatnagar/ARM-Cortex-M4-Round-Robin-Task-Scheduler) | Preemptive `SysTick`/`PendSV` kernel with dual `MSP`/`PSP` stacks from scratch |
| [STM32-FreeRTOS-Based-Real-Time-Environmental-Monitoring-System-with-TFT-LCD-Dashboard](https://github.com/OceanBhatnagar/STM32-FreeRTOS-Based-Real-Time-Environmental-Monitoring-System-with-TFT-LCD-Dashboard) | FreeRTOS multitasking, mutex sync, custom BSPs & ILI9488 TFT UI |
| [STM32-IMU-Driven-Adaptive-Lighting-Controller](https://github.com/OceanBhatnagar/STM32-IMU-Driven-Adaptive-Lighting-Controller) | Interrupt-driven MPU6050, 1D Kalman filter, Task Notifications & TIM5 PWM |
| [STM32-I2C-RTC-LCD-Interface-Device-Driver](https://github.com/OceanBhatnagar/STM32-I2C-RTC-LCD-Interface-Device-Driver) | Custom BSP drivers for DS1307 RTC & PCF8574 16×2 LCD over dual I2C buses |
| [STM32-MASTER-SLAVE-SPI-Communication](https://github.com/OceanBhatnagar/STM32-MASTER-SLAVE-SPI-Communication) | Register-level STM32 SPI master + EXTI talking to AVR slave with logic analyzer traces |
| [STM32-MASTER-SLAVE-I2C-COMMUNICATION](https://github.com/OceanBhatnagar/STM32-MASTER-SLAVE-I2C-COMMUNICATION) | Bare-metal I2C master-slave communication across 3.3 V ↔ 5 V level shifter |
| [STM32-MASTER-SLAVE-UART-COMMUNICATION](https://github.com/OceanBhatnagar/STM32-MASTER-SLAVE-UART-COMMUNICATION) | Register-level USART1 link verified with Saleae Logic 2 |
| [Keypad-Controlled-LED-Blink-System-using-STM32](https://github.com/OceanBhatnagar/Keypad-Controlled-LED-Blink-System-using-STM32) | Register-level 4×4 matrix keypad scanner & multi-LED pattern controller |

</details>

<details>
<summary><b>PCB Design & Hardware Engineering (3 Projects)</b></summary>
<br/>

| Repository | Focus |
| :--- | :--- |
| [STM32F4_PCB_DESIGN](https://github.com/OceanBhatnagar/STM32F4_PCB_DESIGN) | 4-layer STM32F411CEU6 board with MPU6050, BMP280, USB & Tag-Connect SWD |
| [THRUST_STAND_PCB_DESIGN](https://github.com/OceanBhatnagar/THRUST_STAND_PCB_DESIGN) | ESP32 propulsion test stand PCB with HX711, ACS758, MAX6675, TCRT5000 & microSD |
| [LM2596-BUCK-CONVERTER-PCB-DESIGN](https://github.com/OceanBhatnagar/LM2596-BUCK-CONVERTER-PCB-DESIGN) | 2-layer Altium DC-DC step-down buck converter layout & documentation |

</details>

<details>
<summary><b>ESP32, IoT, Wearables & Sensor Fusion (4 Projects)</b></summary>
<br/>

| Repository | Focus |
| :--- | :--- |
| [Real-Time-Human-Hand-Digital-Twin](https://github.com/OceanBhatnagar/Real-Time-Human-Hand-Digital-Twin) | 50 Hz MQTT wearable telemetry driving a 15-DoF MATLAB `rigidBodyTree` hand |
| [RealTime-Parcel-Tracking-System](https://github.com/OceanBhatnagar/RealTime-Parcel-Tracking-System) | SIH 2024 Grand Finale — ESP32 RFID + GPS + Weather + Firebase tracking |
| [SignLanguage_to_Text_Converter_Smart_Hand_Glove](https://github.com/OceanBhatnagar/SignLanguage_to_Text_Converter_Smart_Hand_Glove) | Wearable flex + IMU glove with Firebase sync & live web dashboard |
| [Tachometer](https://github.com/OceanBhatnagar/Tachometer) | Non-contact ESP32 optical IR RPM counter with 16×2 I2C LCD |

</details>

<details>
<summary><b>Robotics, Interlocks & Classic Embedded (5 Projects)</b></summary>
<br/>

| Repository | Focus |
| :--- | :--- |
| [WIFI-Controlled-RC-Car](https://github.com/OceanBhatnagar/WIFI-Controlled-RC-Car) | 4WD differential-drive car controlled via ESP8266 SoftAP HTTP server |
| [Alcohol-Detection-System-Using-IoT](https://github.com/OceanBhatnagar/Alcohol-Detection-System-Using-IoT) | Seat-occupancy + MQ135 alcohol safety interlock with L298N cutoff |
| [Line-Following-Robot1](https://github.com/OceanBhatnagar/Line-Following-Robot1) | Autonomous dual-IR line follower with Timer0 high-frequency PWM |
| [Gesture-Controlled-Digital-Clock](https://github.com/OceanBhatnagar/Gesture-Controlled-Digital-Clock) | Touchless IR-gesture clock & calendar on Arduino Uno + I2C LCD |
| [Temperature-Monitoring-System](https://github.com/OceanBhatnagar/Temperature-Monitoring-System) | Standalone DHT11 ambient monitor with 16×2 I2C LCD & Serial telemetry |

</details>

---

## GitHub Activity & Language Breakdown

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=OceanBhatnagar&show_icons=true&theme=tokyonight&hide_border=true&bg_color=050914&title_color=22D3EE&icon_color=C084FC&text_color=E2E8F0" alt="GitHub Stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=OceanBhatnagar&layout=compact&theme=tokyonight&hide_border=true&bg_color=050914&title_color=22D3EE&text_color=E2E8F0" alt="Top Languages" />

<br/>

<img src="https://streak-stats.demolab.com?user=OceanBhatnagar&theme=tokyonight&hide_border=true&background=050914&stroke=1E2B4D&ring=22D3EE&fire=E879F9&currStreakLabel=67E8F9" alt="GitHub Streak" />

</div>

---

## Connect

<div align="center">

Open to discussing **bare-metal firmware, RTOS architecture, PCB design, sensor fusion, and embedded hardware**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0B3B66?style=for-the-badge&logo=linkedin&logoColor=67E8F9)](https://www.linkedin.com/in/oceanbhatnagar/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-141852?style=for-the-badge&logo=github&logoColor=E879F9)](https://github.com/OceanBhatnagar)
[![Email](https://img.shields.io/badge/Email-Say%20Hello-4C1D95?style=for-the-badge&logo=gmail&logoColor=67E8F9)](mailto:oceanbhatnagar4002@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:A21CAF,35:4C1D95,70:0B3B66,100:050914&height=110&section=footer" width="100%" alt="Footer Wave" />

</div>
