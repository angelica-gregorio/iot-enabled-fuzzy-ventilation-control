# IoT-Enabled Ventilation Control Using CO₂ Feedback with Integrated Fuzzy Logic and Rough Set Theory-Based Decision Support

## 📄 Abstract
This repository contains the MATLAB/Simulink implementation of an **IoT-enabled ventilation control system** designed to maintain healthy indoor air quality by monitoring carbon dioxide (CO₂) levels and adjusting ventilation accordingly through intelligent control.

The system employs Internet of Things (IoT) technology to gather **real-time data from CO₂ and occupancy sensors**, which serve as the basis for automated decision-making.  
**Fuzzy Logic Control (FLC)** is used to interpret CO₂ concentration into linguistic categories (e.g., *low*, *medium*, *high*) and determine ventilation actions based on a rule-based framework that reflects human reasoning under uncertainty ([Subramaniam et al., 2023](#references)).  

To support and refine the decision-making process of the fuzzy controller, **Rough Set Theory (RST)** is utilized for:
- Analyzing historical input–output patterns
- Identifying key decision attributes
- Reducing redundant or conflicting rules  

This enhances the interpretability and adaptability of the system, especially under dynamic environmental conditions where inputs change frequently.

The **entire structure is modeled and simulated in MATLAB/Simulink**, using feedback loops based on occupancy-driven CO₂ generation and controllable fan speed.  
Simulation results aim to demonstrate how the fuzzy–rough framework can provide efficient, responsive, and explainable control performance compared to traditional methods.

With this work, we aim to contribute a **practical, scalable, and intelligent method** for managing indoor air quality in enclosed spaces ([Azuma et al., 2018](#references)).

---

## 🚀 Features
- **IoT-enabled** with sensor integration for real-time monitoring
- **Fuzzy Logic Control (FLC)** for intelligent decision-making
- **Rough Set Theory (RST)** for decision support and rule optimization
- **MATLAB/Simulink simulation** of the control system
- **Occupancy-based CO₂ feedback loop**
- **Fan speed control** with adaptability under changing environmental conditions

---

## 🛠️ System Architecture
[CO₂ Sensor] + [Occupancy Sensor] → [IoT Data Processing]
→ [Fuzzy Logic Controller] + [Rough Set Analysis] → [Fan Speed Control]

yaml
Copy
Edit

---

## 📦 Requirements
- MATLAB R2021a or later
- Simulink
- Fuzzy Logic Toolbox
- Statistics and Machine Learning Toolbox (for RST implementation)
- (Optional) MATLAB Support Package for Arduino Hardware
- (Optional) ThingSpeak IoT Toolbox

---

## 📂 Repository Structure
📁 /models
├── ventilationControl.slx # Main Simulink model
├── ventilationControl.fis # Fuzzy logic inference system
└── roughSetAnalysis.m # RST preprocessing script

📁 /docs
├── architecture.png # System architecture diagram
└── simulation_results.png # Example simulation outputs

📄 README.md # Project overview


## ⚡ Quick Start

### 1️⃣ Clone the Repository
git clone https://github.com/yourusername/yourrepo.git
cd yourrepo
2️⃣ Open MATLAB
Make sure MATLAB is in the project folder or add it to your path:

matlab
Copy
Edit
addpath('path_to_project_folder');
3️⃣ Load the Fuzzy Logic System
matlab
Copy
Edit
fuzzyLogicDesigner('ventilationControl.fis');
4️⃣ Run the Simulation
Open Simulink and run:

matlab
Copy
Edit
open('ventilationControl.slx');
Click the Run button to simulate the system.

5️⃣ View Results
Use the Scope blocks in the model to visualize fan speed and CO₂ changes.

Compare fuzzy–rough control to baseline methods.

📊 Simulation
The MATLAB/Simulink simulation includes:

Virtual CO₂ and occupancy data generation

Real-time fuzzy control of ventilation speed

Rough Set Theory for refining rule sets

Comparative analysis with traditional fixed-threshold control

📈 Expected Outcomes
Improved adaptability of ventilation control under variable conditions

Reduced redundant and conflicting rules in decision-making

Increased interpretability of control logic

Potential scalability for real-world IoT deployment

📚 References
Subramaniam, S., et al. (2023). Fuzzy logic applications in environmental control systems.

Dumitrescu, D., et al. (2021). Rough Set Theory for decision support in control systems.

Azuma, K., et al. (2018). Indoor air quality management and health impacts.

👨‍💻 Authors
[Your Name] – Project lead & MATLAB/Simulink developer

[Team Members] – Research & implementation support

---
