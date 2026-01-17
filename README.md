# EV Battery Stress Simulator

A **web-based digital twin of an EV battery system** that simulates real-time driving dynamics, electrical behavior, thermal effects, and **ML-based battery stress prediction**, along with a 3D visual driving environment using **Three.js**.

---

## 📌 Overview

The **EV Battery Stress Simulator** models how an electric vehicle battery behaves under different driving conditions and loads. It combines:

- 🚘 Interactive driving simulation  
- 🔋 Physics-based battery and powertrain model  
- 🧠 Machine Learning-based stress prediction  
- 🌍 Three.js-based 3D visualization  
- 📊 Real-time telemetry dashboard  

This makes it suitable for **research, education, and final-year engineering projects**.

---

## ✨ Features

### 🎮 Interactive Driving
- Press **W** → Accelerate  
- Press **S** → Brake  
- Road movement adapts to speed (motion illusion)

### 🔋 Battery & Powertrain Model
- Realistic current draw  
- Dynamic voltage ramp + sag  
- Low-voltage protection and current derating  
- Thermal heating & cooling model  
- SOC (State of Charge) depletion  

### 🧠 ML-Based Stress Prediction
Every **200 ms**, the frontend sends telemetry to a Flask ML backend:

- Voltage  
- Current  
- Temperature  
- SOC  
- Rate of change of current & temperature  
- Passenger load  
- Road condition  

The backend returns a predicted **battery stress value**, which updates in real time.

### 📟 Dashboard UI
- SOC gauge  
- Speedometer with moving needle  
- Battery stress gauge  
- Live telemetry:
  - Voltage (V)
  - Current (A)
  - Temperature (°C)

### 🌍 Three.js Visualization
- Fog for depth perception  
- Moving lane markers  
- Fixed cockpit-style camera  
- Lightweight, browser-friendly rendering  

---
### Component Responsibilities

| Component | Role |
|-----------|------|
| Three.js | Visual driving environment |
| JavaScript | Vehicle physics, battery model, UI |
| Flask API | ML-based stress prediction |
| HTML/CSS | Dashboard and controls |

---

## 🛠️ Tech Stack

### Frontend
- HTML  
- CSS  
- JavaScript (ES Modules)  
- Three.js (`three@0.158.0`)

### Backend (Required)
- Python  
- Flask  
- Trained ML model (`battery_stress_model.pkl` or similar)

---

## ▶️ How to Run the Project

### 1️⃣ Start the Flask ML Server

Make sure your backend is running at:
http://127.0.0.1:5000/predict

### 2️⃣ Run the Frontend
index.html
