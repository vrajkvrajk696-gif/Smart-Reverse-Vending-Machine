
# ♻️ RECYX – AI and IoT-Based Smart Reverse Vending Machine

<p align="center">
  <b>AI-Based Waste Identification | Smart Waste Segregation | Reward System | IoT Monitoring</b>
</p>

---

## 📌 Project Overview

**RECYX – AI and IoT-Based Smart Reverse Vending Machine** is an automated waste collection and recycling prototype designed to encourage the proper disposal of plastic and metal waste. The system integrates Artificial Intelligence (AI), the Internet of Things (IoT), embedded systems, waste processing, and a reward-based mechanism.

An AI camera identifies the material inserted into the machine. The ESP32 acts as the central controller and manages the system operations based on the detected material. A 20×4 LCD provides information about the detected waste and machine status.

Plastic waste is directed to a cutting mechanism to reduce its size, while metal waste is collected separately. A servo motor-operated reward mechanism dispenses a predefined chocolate reward after successful waste acceptance. The system also supports IoT-based remote monitoring of waste collection activity and machine status.

The project aims to promote recycling, reduce improper waste disposal, encourage public participation, and demonstrate the application of AI and IoT technologies in sustainable waste management.

---

## 🎯 Objectives

- To encourage proper disposal of plastic and metal waste.
- To identify recyclable waste using an AI-based camera.
- To automate waste identification and segregation.
- To develop an ESP32-based control system.
- To provide user feedback through a 20×4 LCD display.
- To implement an automatic reward dispensing mechanism.
- To reduce the size of plastic waste through a cutting mechanism.
- To enable remote monitoring using IoT technology.
- To support sustainable waste management practices.

---

## ✨ Key Features

- AI-based identification of plastic and metal waste.
- Automated waste acceptance and segregation.
- ESP32-based control and coordination.
- Real-time information display using a 20×4 LCD.
- Servo motor-operated chocolate reward mechanism.
- Plastic cutting mechanism for waste size reduction.
- Separate collection of plastic and metal waste.
- Wi-Fi connectivity for IoT monitoring.
- Remote monitoring of waste collection and machine status.

---

## ⚙️ Working Principle

### 1. Waste Insertion

The user inserts a plastic bottle or metal waste item into the machine through the designated inlet.

### 2. AI-Based Material Identification

The AI camera captures the inserted object and analyses its visual characteristics to identify the material category, such as plastic or metal.

### 3. ESP32-Based Control

The ESP32 acts as the main controller. It receives the identification information and coordinates the machine's operations according to the detected waste category.

### 4. LCD Display

The 20×4 LCD displays the detected material, acceptance status, reward information, and machine status, providing feedback to the user.

### 5. Waste Segregation

Accepted waste is directed to its respective collection section. Plastic waste is directed towards the processing section, while metal waste is collected separately.

### 6. Automatic Reward Dispensing

After successful identification and acceptance, the ESP32 activates the servo motor-operated reward mechanism to dispense a predefined chocolate reward to the user.

### 7. Plastic Waste Processing

A low-RPM, high-torque DC motor operates the plastic cutting mechanism. The motor reduces the plastic waste into smaller pieces, making it easier to collect, store, and handle.

### 8. IoT-Based Monitoring

The ESP32 uses Wi-Fi connectivity to transmit relevant information to an IoT dashboard. The dashboard enables remote monitoring of waste collection activity and machine status.

---

## 🧠 System Architecture

The project is divided into the following functional modules:

| Module | Function |
|---|---|
| AI Camera | Identifies the type of deposited waste |
| ESP32 Controller | Controls the overall system operation |
| LCD Display | Displays material and machine status |
| Waste Segregation Unit | Directs plastic and metal into separate sections |
| Reward Dispensing Unit | Dispenses chocolate using a servo motor |
| Plastic Processing Unit | Cuts plastic into smaller pieces |
| IoT Monitoring Unit | Sends machine information to a remote dashboard |
| Power Supply Unit | Provides the required power to the system |

---

## 🔩 Hardware Components

| Sl. No. | Component | Purpose |
|---|---|---|
| 1 | ESP32 Development Board | Main controller |
| 2 | AI Camera – DFRobot DFR1154 ESP32-S3 AI Camera V1.1 | Waste identification |
| 3 | 20×4 LCD Display | User interface and system status |
| 4 | Servo Motors | Reward dispensing and mechanical control |
| 5 | High-Torque DC Motor | Plastic cutting mechanism |
| 6 | Relay Module / Motor Driver | Motor control |
| 7 | Ultrasonic Sensor | Object/distance detection |
| 8 | Buck Converter Modules | Voltage regulation |
| 9 | 12 V, 2 A Adapter | Main power supply |
| 10 | Collection Containers | Separate storage of plastic and metal |
| 11 | Mechanical Cutting Assembly | Plastic size reduction |
| 12 | Connecting Wires | Electrical connections |

---

## 💻 Software and Technologies

- Arduino IDE
- Embedded C / C++
- ESP32 Microcontroller
- Artificial Intelligence (AI)
- Internet of Things (IoT)
- Wi-Fi Communication
- Image-Based Material Classification
- IoT Dashboard

---

## 🔄 Project Workflow

```mermaid
flowchart TD
    A[User Inserts Waste] --> B[AI Camera Captures Object]
    B --> C[Material Identification]
    C --> D[ESP32 Controller]
    D --> E{Accepted Waste?}
    E -->|No| F[Display Rejection Status]
    E -->|Yes| G[Display Accepted Material]
    G --> H[Activate Reward Mechanism]
    H --> I[Dispense Chocolate]
    G --> J{Waste Type}
    J -->|Plastic| K[Plastic Cutting Mechanism]
    J -->|Metal| L[Separate Metal Collection]
    K --> M[Plastic Collection]
    L --> N[IoT Dashboard Monitoring]
    M --> N
    I --> N
```

---

## 🌐 IoT Monitoring

The IoT-enabled system supports remote monitoring through Wi-Fi connectivity.

The dashboard is intended to provide information related to:

- Detected waste category.
- Waste collection activity.
- Machine operating status.
- Reward dispensing activity.
- System monitoring and supervision.

IoT integration improves visibility of the machine's operation and supports smart waste collection management.

---

## 📊 Results and Analysis

The developed prototype demonstrates the integration of AI-based material identification, embedded control, waste segregation, reward dispensing, plastic processing, and IoT monitoring.

### AI-Based Waste Identification

The AI camera identifies the supported material categories and provides detection information to the controller. Identification performance depends on image quality, lighting conditions, camera position, and the trained AI model.

### ESP32 Control System

The ESP32 coordinates the operation of the camera-based identification system, LCD display, reward mechanism, waste segregation, and plastic processing unit.

### Automatic Reward Dispensing

The servo motor-operated mechanism provides a predefined chocolate reward after successful waste acceptance. This encourages users to participate in recycling.

### Plastic Waste Processing

The cutting mechanism reduces plastic waste into smaller pieces, improving storage and handling convenience.

### IoT Monitoring

Wi-Fi connectivity enables remote monitoring of machine status and waste collection activity through an IoT dashboard.

### System Efficiency

The prototype integrates multiple automated functions into a single waste collection system, reducing manual intervention and encouraging proper waste disposal.

---

## 💬 Discussion

The prototype combines AI, embedded control, mechanical processing, reward-based recycling, and IoT technologies into a single system.

The AI camera identifies the supported waste materials, while the ESP32 manages the corresponding operations. The LCD provides user feedback, the servo motor operates the reward mechanism, and the DC motor drives the plastic cutting unit. The IoT facility supports remote observation of the system.

The project demonstrates a practical approach to automated waste collection, segregation, reward dispensing, and plastic size reduction. Its performance can be further evaluated through testing of identification accuracy, operational reliability, waste processing performance, and system response.

---

## ✅ Advantages

- **Encourages Public Participation:** Chocolate rewards motivate users to deposit recyclable waste.
- **Reduces Improper Disposal:** Supports cleaner public surroundings by encouraging designated waste collection.
- **AI-Based Identification:** Reduces the need for manual material identification and segregation.
- **Automatic Plastic Processing:** Reduces the size of collected plastic for easier handling.
- **IoT-Based Monitoring:** Supports remote monitoring of machine status and waste collection activity.
- **Automated Operation:** Integrates identification, control, segregation, and reward functions.
- **Environmental Benefits:** Promotes recycling awareness and responsible waste disposal.

---

## ⚠️ Limitations

- The system supports only selected types and sizes of waste items.
- Damaged or visually unclear items may affect AI identification.
- Internet connectivity is required for IoT monitoring.
- The reward dispenser has limited storage capacity.
- Sensors and motors require periodic maintenance.
- The prototype has limited collection and processing capacity.
- The plastic cutting mechanism requires proper safety precautions.

---

## 🏭 Applications

- **Schools and Colleges:** Encourages students to recycle plastic bottles and metal waste.
- **Shopping Malls:** Provides convenient waste collection facilities.
- **Railway Stations and Bus Stands:** Supports public waste management.
- **Supermarkets:** Encourages customers to return recyclable containers.
- **Smart Cities:** Supports automated waste collection and IoT-based monitoring.
- **Public Collection Centres:** Provides designated locations for recyclable waste disposal.

---

## 🚀 Scope for Future Work

- Improve AI identification accuracy using a larger and more diverse dataset.
- Extend the system to identify additional recyclable materials.
- Improve the waste sorting and collection mechanism.
- Integrate cloud-based IoT monitoring and data analytics.
- Add waste quantity measurement and collection statistics.
- Develop an improved plastic cutting and processing mechanism.
- Use processed plastic for manufacturing useful products such as flower pots, pen stands, student desks, and other moulded products through suitable recycling processes.
- Develop a larger-capacity machine for public use.
- Implement improved safety mechanisms and fault detection.

---

## 💰 Cost Estimation

The approximate cost of the major components used in the prototype is given below.

| Component | Cost (₹) |
|---|---:|
| ESP32 | 600 |
| High-Torque DC Motor | 350 |
| AI Camera | 3,500 |
| Ultrasonic Sensor | 80 |
| Buck Converter Modules (2) | 150 |
| Servo Motors (3) and High-Torque Servo (1) | 750 |
| 24 V Adapter (as listed in cost table) | 120 |
| 20×4 LCD Display | 460 |
| **Total Project Cost** | **₹5,350** |

*Note: The component costs are approximate and based on the project report. The report's abstract/working section specifies a 12 V, 2 A power adapter; verify the adapter rating because the cost-estimation table lists 24 V.*

---

## 📁 Suggested Repository Structure

```text
AI-IoT-Smart-Reverse-Vending-Machine/
│
├── README.md
├── index.html
│
├── images/
│   ├── project-prototype.jpg
│   ├── block-diagram.png
│   ├── flowchart.png
│   ├── circuit-diagram.png
│   └── project-working.jpg
│
├── code/
│   └── main.ino
│
├── documents/
│   └── project-report.pdf
│
└── LICENSE
```

*This is a suggested folder structure. Add the files according to their availability.*

---

## 🛠️ Installation and Setup

### Requirements

- Arduino IDE
- ESP32 board package
- Required libraries for the connected modules
- ESP32 hardware
- AI camera module
- Sensors, motors, LCD, and driver modules
- Wi-Fi connection for IoT monitoring

### Setup Procedure

1. Install Arduino IDE on your computer.
2. Install the required ESP32 board package.
3. Connect the hardware components according to the circuit diagram.
4. Open the project source code in Arduino IDE.
5. Configure the required board and communication settings.
6. Enter the required Wi-Fi credentials if IoT connectivity is configured.
7. Select the correct COM port.
8. Upload the program to the ESP32.
9. Power on the prototype.
10. Test AI identification, waste segregation, reward dispensing, plastic processing, LCD display, and IoT monitoring.

---

## 🎓 Project Information

**Project Title:** AI and IoT-Based Smart Reverse Vending Machine

**Project Name:** RECYX

**Department:** Electronics and Instrumentation Engineering

**Institution:** University B.D.T. College of Engineering, Davanagere

**University:** Visvesvaraya Technological University (VTU), Belagavi

**Academic Year:** 2026–2027

### Project Team

- Vinay C S
- Vivekanand Raju Keralli
- Y U Sneha
- Nandini M

### Project Guide

**Smt. Rachna H B**  
Assistant Professor (Ad-hoc)  
Department of Electronics and Instrumentation Engineering

---

## 📚 References

The project is supported by research and literature related to reverse vending machines, AI-based waste identification, IoT-enabled waste management, automated recycling, and smart waste segregation.

Selected references are included in the project report.

---

## 🏁 Conclusion

The AI and IoT-Based Smart Reverse Vending Machine provides an automated approach to the collection and management of recyclable plastic and metal waste. By integrating AI-based material identification, ESP32-based control, automatic reward dispensing, plastic waste processing, and IoT monitoring, the system encourages proper waste disposal and reduces manual intervention.

The reward-based mechanism motivates public participation, while separate waste collection and plastic size reduction improve waste handling. The project demonstrates the potential of combining artificial intelligence, embedded systems, and IoT technologies to develop smarter and more sustainable waste management solutions.

---

<p align="center">
  <b>♻️ Smart Recycling for a Cleaner and Sustainable Future ♻️</b>
</p>

---

⭐ If you find this project useful, consider giving this repository a star!

#AI #IoT #ESP32 #SmartWasteManagement #ReverseVendingMachine #WasteSegregation #Recycling #EmbeddedSystems #Sustainability
