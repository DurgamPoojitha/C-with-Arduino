# 🚀 Arduino Projects Repository - Group 3

Welcome to the official repository of **Group 3’s Arduino-based Embedded Systems Projects**, designed as part of our academic coursework. This repository contains **four projects** developed using the Arduino Uno, each simulating a real-world system with sensors, actuators, and simple embedded logic.

---

## 👥 Team Members

| Name            | Register No.       |
|-----------------|--------------------|
| Manvitha Dungi  | CB.SC.U4CSE23318   |
| Durgam Poojitha | CB.SC.U4CSE23320   |
| Pooja Shree     | CB.SC.U4CSE23346   |
| Shivani Shreya  | CB.SC.U4CSE23362   |
| Haswitheswari   | CB.SC.U4CSE23363   |

---

## 📁 Projects Included

### 🔢 1. Basic Calculator
A simple calculator using a 4x4 matrix keypad, 16x2 LCD, and Arduino Uno that performs:
- Addition, Subtraction, Multiplication, Division
- Handles division-by-zero errors
- Displays input and output on LCD

**Components**:
- Arduino Uno, Keypad, LCD (16x2), Resistors

**Key Concepts**:
- Keypad scanning
- LCD interfacing
- Pointer-based variable passing

🔗 [Tinkercad Simulation](https://www.tinkercad.com/things/5RmowMOM33j-calculator?sharecode=vawah5_tm6qHVOTKVl8kteWxt19sb3HQ5pBgYRAm4zA)

📄 Documentation: `BASIC CALCULATOR.pdf`

---

### 🚨 2. Fire Alarm System
A safety system that monitors:
- **Temperature** (TMP36/LM35 sensor)
- **Gas Levels** (MQ2/MQ135 sensor)

If thresholds are crossed:
- LED lights up (>80°C)
- Buzzer activates (gas > 100)

**Components**:
- Arduino Uno, Gas Sensor, Temp Sensor, Piezo Buzzer, LED, Resistors

**Key Concepts**:
- Analog sensor readings
- Real-time alerts
- Serial monitor output

🔗 [Tinkercad Simulation](https://www.tinkercad.com/things/3aftzrXNTEK-gas-sensor/editel?sharecode=7IxMGIEDz2s4OfDo7tDSk6UTqgNmsG9jPQfBMK7wlek)

📄 Documentation: `FIRE ALARM SYSTEM_compressed.pdf`

---

### 🚘 3. Parking Sensor
An obstacle detection system using **ultrasonic sensor**:
- Activates **buzzer + red LED** if obstacle < 30cm
- Green LED if safe distance

**Components**:
- Arduino Uno, HC-SR04 Sensor, Red & Green LEDs, Buzzer, Resistors

**Key Concepts**:
- Ultrasonic sensing
- Safety alerts
- Real-time distance calculation

🔗 [Tinkercad Simulation](https://www.tinkercad.com/things/33SyUpj1VgI-incredible-crift-krunk/editel?sharecode=dYaQMBcFLt5mJ-hzhKYSpXtUADeiYZXaFEqRKbv8DkM)

📄 Documentation: `PARKING SENSOR_compressed.pdf`

---

### 🚦 4. Traffic Light System
Simulates real-world traffic lights using:
- Push button to trigger
- Red → Yellow → Green sequence

**Components**:
- Arduino Uno, 3 LEDs, Push Button, Resistors

**Key Concepts**:
- Digital input/output
- LED sequencing
- Delay-based control

🔗 [Tinkercad Simulation](https://www.tinkercad.com/things/3I4NJfTtx9a/editel?sharecode=rlmCC_PaD08fBaqw4ax-qlUI3EphY1Mdw1elWl4xfPg)

📄 Documentation: `TRAFFIC LIGHT SYSTEM (3)_compressed.pdf`

---

## 📦 Folder Structure
Arduino-Projects-Group3/
│
├── /Code/
│ ├── calculator.ino
│ ├── fire_alarm.ino
│ ├── parking_sensor.ino
│ └── traffic_light.ino
│
├── /Documents/
│ ├── BASIC CALCULATOR.pdf
│ ├── FIRE ALARM SYSTEM_compressed.pdf
│ ├── PARKING SENSOR_compressed.pdf
│ ├── TRAFFIC LIGHT SYSTEM (3)_compressed.pdf
│ └── group3documentation.docx
│
├── README.md


> ✅ All codes can be compiled using **Arduino IDE** and simulated on **Tinkercad** (links provided in each section).

---

## 📹 Media & Simulations
Simulation videos and images are available in the respective `.pdf` files and a zip folder (not included here). You may also view the Tinkercad links for live simulation.

---

## 🏁 Conclusion

This repository demonstrates core embedded systems skills:
- Interfacing sensors and actuators
- Reading analog/digital inputs
- Logic programming in C/C++ (Arduino)
- Real-time system feedback

> Built with curiosity, teamwork, and Arduino!

---

📧 For queries: Reach out to any group member or raise an issue in this repository.




