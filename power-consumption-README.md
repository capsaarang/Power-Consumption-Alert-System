# ⚡ Power Consumption Alert System

> IoT-based smart energy monitoring system built during engineering internship at **L&T Technology Services Limited (LTTS)**, Mysore.

---

## 📌 Overview

A real-time power consumption monitoring system that tracks electricity usage and triggers **SMS alerts** when usage crosses predefined thresholds. Built using embedded systems programming in C, combining Arduino, Wi-Fi, and GSM communication modules to deliver a scalable IoT solution for smart energy management.

---

## 🛠️ Hardware Components

| Component | Description |
|---|---|
| **Arduino Uno** | Microcontroller board for processing and control logic |
| **ESP8266** | Wi-Fi module for wireless data transmission |
| **GSM SIM900** | GSM module for SMS alert delivery |
| **Energy Meter** | Measures real-time electricity consumption |
| **Power Supply** | 5V regulated power supply |
| **Connecting Wires** | Jumper wires for circuit connections |

---

## ⚙️ System Architecture

```
Energy Meter
     │
     ▼
Arduino Uno (C Programming)
     │
     ├──── ESP8266 (Wi-Fi) ────► Cloud/Dashboard
     │
     └──── GSM SIM900 ────────► SMS Alert to User
```

**Flow:**
1. Energy meter continuously measures power consumption
2. Arduino reads and processes the consumption data
3. If consumption exceeds the predefined threshold, GSM SIM900 triggers an SMS alert
4. ESP8266 transmits real-time data wirelessly for remote monitoring

---

## 💻 Tech Stack

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![IoT](https://img.shields.io/badge/IoT-0082FC?style=for-the-badge&logo=internetofthings&logoColor=white)

- **Language:** Embedded C
- **Microcontroller:** Arduino Uno
- **Communication:** ESP8266 (Wi-Fi), GSM SIM900 (SMS)
- **Protocol:** AT Commands for GSM communication
- **IDE:** Arduino IDE

---

## 🔧 Key Features

- **Real-time monitoring** of electricity consumption
- **Threshold-based SMS alerts** when usage exceeds set limits
- **Wireless data transmission** via ESP8266 Wi-Fi module
- **Low-cost solution** using off-the-shelf components
- **Scalable architecture** adaptable to industrial and residential use cases

---

## 📊 Results

- Successfully detected and alerted threshold breaches in real time
- Reduced manual monitoring effort by automating consumption tracking
- Demonstrated viability of low-cost IoT solutions for smart energy management

---

## 🏢 Built At

**L&T Technology Services Limited (LTTS)**
Engineering Internship · Jan 2020 – Feb 2020 · Mysore, India

L&T Technology Services is a global engineering services company and a subsidiary of Larsen & Toubro Limited, one of India's largest conglomerates.

---

## 📄 Note

This project was developed during an engineering internship at L&T Technology Services Limited. Source code is proprietary to LTTS and cannot be publicly shared. This repository documents the project architecture, components, and outcomes.

---

## 👤 Author

**Saarang Govinda Rajan**
MS Information Science · University of Wisconsin-Madison
[Portfolio](https://capsaarang.github.io/myportfolio/) · [LinkedIn](https://www.linkedin.com/in/saarang-g-rajan/) · [GitHub](https://github.com/capsaarang)
