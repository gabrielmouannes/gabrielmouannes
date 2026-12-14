# Hi, I'm Gabriel Mouannes 👋

I'm a **Mechatronics Engineering student at the Lebanese American University (LAU)** with a strong interest in **robotics, automation, embedded systems, computer vision, and control**.

I enjoy working on projects that combine **software, electronics, mechanical design, and real-world systems** — from digital logic and sensor-based circuits to robotic automation and computer vision.

---

## 🧑‍💻 About Me

* 🎓 **Mechatronics Engineering @ LAU**
* 🌟 **Part of the Honors Program**
* 📊 **4.0 / 4.0 Cumulative GPA**
* 🤖 Interested in **Robotics, Automation & Control Systems**
* 👁️ Exploring **Computer Vision & Machine Learning**
* 🔧 Hands-on experience with **embedded systems, digital logic, electronics, and CAD**
* 🧠 Enjoy learning through practical projects and experimentation
* 📍 Jbeil, Lebanon

I particularly enjoy projects where different engineering disciplines come together — designing the hardware, writing the software, modeling the mechanical components, and figuring out how everything works as one system.

---

## 🛠️ Tech Stack

### 💻 Programming

![Python](https://img.shields.io/badge/Python-3776AB?style=flat\&logo=python\&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat\&logo=cplusplus\&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat\&logo=openjdk\&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat\&logo=mathworks\&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat\&logo=javascript\&logoColor=black)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat\&logo=html5\&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat\&logo=css3\&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat\&logo=git\&logoColor=white)

### 🤖 Robotics, AI & Computer Vision

![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat\&logo=opencv\&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat\&logo=pytorch\&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat\&logo=scikit-learn\&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat\&logo=numpy\&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat\&logo=pandas\&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat\&logo=raspberrypi\&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat\&logo=arduino\&logoColor=white)

### ⚡ Electronics & Embedded Systems

* Digital Logic Design
* 74LS-Series Logic ICs
* Microprocessors
* Operational Amplifiers
* Active Filters & Signal Conditioning
* Sensor-Based Systems
* State Machines
* Circuit Simulation

**Tools:** Intel Quartus Prime · Proteus · LabVIEW · Arduino · TinkerCAD

### ⚙️ CAD & Mechanical Design

![SolidWorks](https://img.shields.io/badge/SolidWorks-E31837?style=flat\&logo=solidworks\&logoColor=white)
![AutoCAD](https://img.shields.io/badge/AutoCAD-E34F26?style=flat\&logo=autodesk\&logoColor=white)

---

## 📂 Featured Projects


### 🤖 Vision-Guided Robotic Arm & Conveyor Sorting System

An autonomous industrial automation prototype integrating **robotics, computer vision, embedded systems, and mechanical design**.

The system uses a **Raspberry Pi 5 and OpenCV** to detect, classify, and locate objects on a moving conveyor. A servo-driven robotic arm automatically picks and sorts them according to their color.

<p align="center">
  <img src="robotic-sorting-demo.gif" width="650" alt="Robotic sorting system demonstration">
</p>

**Key features:**

* Real-time object detection using HSV segmentation, contour filtering, and image moments.
* Camera-based conveyor positioning without additional proximity sensors.
* Autonomous robotic pick-and-place.
* Smooth servo motion using cosine interpolation.
* Multithreaded synchronization of computer vision, conveyor operation, and robotic arm movements.
* Custom-designed and 3D-printed mechanical components.
* Live browser-based camera and computer vision monitoring.

**Technologies:** Python · OpenCV · NumPy · Raspberry Pi 5 · GPIO · PWM · SolidWorks · 3D Printing

**[View Full Project, Source Code & Hardware Demonstration](https://github.com/gabrielmouannes/Computer-Vision-Based-Robotic-Arm-and-Conveyor-Sorting-System)**


---

### 🎛️ Furuta Pendulum — Modeling, PID, LQR & Swing-Up Control

A control systems project involving the mathematical modeling, simulation, and experimental stabilization of a rotary inverted pendulum on the **Quanser QUBE-Servo 3**.

The project involved:

* Nonlinear modeling using the Euler–Lagrange method.
* Linearization and state-space representation.
* Dual-loop PID controller design.
* Optimal control using LQR.
* Energy-based swing-up and automatic stabilization.
* Simulation, hardware implementation, and disturbance rejection analysis.

The controllers were validated in MATLAB/Simulink and on physical hardware, with LQR demonstrating improved simulated settling time and disturbance rejection.


<p align="center">
  <img src="furuta-swing-up.gif" width="350" alt="Furuta Pendulum Swing-Up and Stabilization">
</p>


**Technologies:** MATLAB · Simulink · PID · LQR · State-Space Modeling · Nonlinear Control · Quanser QUBE-Servo 3

**[View Full Project, MATLAB Files & Hardware Demonstrations](https://github.com/gabrielmouannes/furuta-pendulum-control)**

---

### 🏫 Smart Classroom Attendance System

A hardware-based attendance system developed for **Logic Design Lab** using discrete digital logic.

The prototype was built using **47 74LS-series logic ICs**, with the physical circuit designed and tested alongside simulations in **Intel Quartus Prime**.

My main contribution involved developing the **10-to-0 countdown logic module** and debugging timing behavior between the simulated design and the physical breadboard implementation.

**Technologies:** Intel Quartus Prime · 74LS ICs · Digital Logic · Breadboard Prototyping

---

### ❤️ Heart Pulse Monitoring System

An analog electronics project designed to extract and visualize cardiac pulse signals from an optical sensor.

The circuit uses **multiple operational-amplifier stages and active band-pass filtering** to amplify the desired signal while reducing unwanted noise.

**Focus areas:**

* Analog circuit design
* Operational amplifiers
* Active filtering
* Signal conditioning
* Proteus simulation

---

### 🅿️ Arduino Parking Simulator

A sensor-driven smart parking system developed around an **Arduino-based state machine**.

The system simulates parking-space management, handling vehicle entry, exit, and available-space tracking based on sensor inputs.

**Technologies:** Arduino · Sensors · State Machines · TinkerCAD

---

### ⚙️ V12 Engine CAD Model

A personal CAD project focused on developing a complete **V12 engine assembly in SolidWorks**.

The project involved modeling and assembling the individual mechanical components while learning how complex assemblies are structured and constrained in a professional CAD environment.

**Technologies:** SolidWorks · Mechanical CAD · Assembly Design

---

### 🌐 Shop / Library Management Website

A web-based platform developed as part of a Data Structures project for managing a collection of books.

The application provides functionality for **storing, organizing, searching, and managing** book records through an interactive web interface.

**Technologies:** JavaScript · HTML · CSS · MongoDB

---

## 📫 Get in Touch

I'm always interested in connecting with other students, engineers, developers, and people working on interesting technical projects.

* 📧 **Email:** [gabrielmouannes@gmail.com](mailto:gabrielmouannes@gmail.com)
* 💼 **LinkedIn:** [linkedin.com/in/gabrielmouannes](https://www.linkedin.com/in/gabrielmouannes)

---

⭐ Thanks for visiting my profile!

Feel free to explore my repositories.
