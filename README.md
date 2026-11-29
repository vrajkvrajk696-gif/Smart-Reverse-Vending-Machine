# ♻️ AI and IoT-Enabled Smart Reverse Vending Machine

An intelligent waste collection and segregation system that uses Artificial Intelligence (AI) and the ESP32 controller to identify plastic and metal waste. The system encourages proper waste disposal through an automatic reward mechanism and supports plastic waste processing.

## 📌 Project Overview

The AI and IoT-Enabled Smart Reverse Vending Machine is designed to collect and segregate plastic bottles and metal cans at designated public locations. An AI camera identifies the type of waste inserted by the user. Based on the detected material, the ESP32 controls the machine's operations and displays the system status on a 20×4 LCD.

The system provides a chocolate reward for accepted waste items and uses a low-speed, high-torque motor to process plastic waste into smaller pieces for further recycling applications.

## 🎯 Objectives

- To promote proper disposal of plastic and metal waste.
- To identify waste materials using an AI-based camera.
- To automate the waste collection and segregation process.
- To encourage recycling through a reward-based mechanism.
- To reduce the volume of collected plastic waste through a cutting mechanism.
- To develop a smart and user-friendly waste management system.

## ⚙️ Key Features

- AI-based identification of plastic and metal waste.
- Automatic waste segregation and collection.
- ESP32-based control and automation.
- Real-time status display using a 20×4 LCD.
- Automatic chocolate reward dispensing mechanism.
- Plastic waste size reduction using a DC motor-driven cutting mechanism.
- IoT-enabled system concept for smart waste management.

## 🔧 Hardware Components

| Sl. No. | Component | Purpose |
|---|---|---|
| 1 | ESP32 Development Board | Main control unit |
| 2 | DFRobot DFR1154 ESP32-S3 AI Camera V1.1 | AI-based waste identification |
| 3 | 20×4 LCD Display | Displays material and system status |
| 4 | Servo Motor | Automatic reward dispensing |
| 5 | L298N Motor Driver | Controls the DC motor |
| 6 | Low-RPM High-Torque DC Motor | Drives the plastic cutting mechanism |
| 7 | Power Supply | Provides electrical power |
| 8 | Connecting Wires | Electrical connections |

## 💻 Software and Technologies

- Arduino IDE
- Embedded C / C++
- ESP32 Programming
- Artificial Intelligence (AI)
- Internet of Things (IoT)
- Image-Based Object Classification

## 🔄 Working Principle

1. **Waste Insertion:** The user inserts a plastic bottle or metal can into the machine.
2. **AI-Based Identification:** The AI camera captures the object and identifies its material category.
3. **Controller Processing:** The ESP32 receives the identification information and controls the corresponding operations.
4. **Display System:** The 20×4 LCD displays the detected material and machine status.
5. **Waste Segregation:** Accepted plastic and metal waste are directed to their respective collection sections.
6. **Reward Dispensing:** The servo motor activates the reward dispensing mechanism and provides a chocolate to the user.
7. **Plastic Processing:** The DC motor, controlled through the L298N motor driver, operates the plastic cutting mechanism to reduce the size of collected plastic waste.

## 🏗️ System Architecture

The system consists of the following major functional units:

- AI-Based Waste Identification Unit
- ESP32-Based Control Unit
- LCD Display Unit
- Waste Segregation and Collection Unit
- Automatic Reward Dispensing Unit
- Plastic Waste Processing Unit

## 🌱 Applications

- Public waste collection centres
- Educational institutions and universities
- Shopping malls and commercial buildings
- Railway stations and bus stations
- Smart city waste management systems
- Recycling and waste processing facilities

## ✅ Advantages

- Encourages proper waste disposal.
- Reduces manual waste identification.
- Automates waste collection and segregation.
- Provides incentives through a reward mechanism.
- Reduces the size of collected plastic waste.
- Promotes environmental awareness and recycling.

## ⚠️ Limitations

- AI identification performance depends on lighting and image quality.
- Different shapes and conditions of waste may affect classification.
- The cutting mechanism requires regular maintenance.
- Continuous operation requires a reliable power supply.
- The system has limitations in handling waste materials outside its trained categories.

## 🚀 Future Scope

- Improve AI accuracy by training with a larger waste image dataset.
- Integrate cloud-based IoT monitoring for remote system supervision.
- Add additional sensors for improved waste detection.
- Develop a more efficient and automated waste sorting mechanism.
- Use the processed plastic waste to manufacture useful products such as flower pots, pen stands and student desks through suitable recycling and moulding processes.
- Develop a larger-capacity system for public waste collection centres.

## 📂 Project Structure

```text
AI-IoT-Smart-Reverse-Vending-Machine/
│
├── index.html
├── README.md
│
├── images/
│   ├── project-image.jpg
│   ├── block-diagram.png
│   ├── circuit-diagram.png
│   └── prototype.jpg
│
├── code/
│   └── main.ino
│
└── documents/
    └── project-report.pdf
```

*Note: This is a suggested folder structure. Add the folders and files when they are available.*

## 🛠️ How to Run the Project

1. Download or clone this repository.
2. Install the Arduino IDE.
3. Configure the required ESP32 board support.
4. Connect the hardware components according to the circuit diagram.
5. Open the Arduino source code.
6. Select the appropriate ESP32 board and COM port.
7. Upload the program to the controller.
8. Power on the system and test the waste identification, segregation, reward dispensing and plastic processing operations.

## 👨‍🎓 Project Information

**Project Title:** AI and IoT-Enabled Smart Reverse Vending Machine

**Project Author:** Vivekanand Raju Keralli

**College:** University B.D.T. College of Engineering, Davangere

**Phone:** 7676496658

**Email:** keralliraju@gmail.com

**Academic Year:** 2026–2027

### Author Contributions

- Project Development
- Coding
- Hardware Implementation
- Sensor Integration
- System Testing
- Project Presentation

## 📌 Conclusion

The AI and IoT-Enabled Smart Reverse Vending Machine provides an automated approach to plastic and metal waste collection and segregation. By combining AI-based material identification, ESP32-based control, automatic reward dispensing and plastic waste processing, the proposed system encourages responsible waste disposal and supports sustainable waste management practices.

---

⭐ If you find this project useful, consider giving this repository a star!

**#ArtificialIntelligence #IoT #ESP32 #SmartWasteManagement #ReverseVendingMachine #WasteSegregation #Recycling**
