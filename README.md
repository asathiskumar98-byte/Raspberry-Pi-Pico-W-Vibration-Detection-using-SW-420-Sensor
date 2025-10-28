# 🌐 Raspberry Pi Pico W – Vibration Detection using SW-420 Sensor

This project uses an **SW-420 vibration sensor** with the **Raspberry Pi Pico W** and **MicroPython** to detect motion or shocks and trigger the onboard LED.

---

## 🧰 Requirements
- Raspberry Pi Pico W  
- SW-420 vibration sensor module  
- Thonny IDE  
- MicroPython firmware  

---

## ⚙️ Pin Configuration
| Component | Pin | Mode |
|------------|-----|------|
| Onboard LED | "LED" | OUTPUT |
| SW-420 DO | GPIO16 | INPUT |

---

## 🚀 Run Instructions
1. Connect your Pico W via USB  
2. Open Thonny IDE  
3. Select **Interpreter → MicroPython (Raspberry Pi Pico)**  
4. Copy `main.py` and save to Pico  
5. Shake or tap the sensor — the LED should light up for 0.5 seconds ⚡  

---

## 🧩 Code Logic
- `sw420.value()` reads the sensor’s digital output.  
- When vibration is detected (`1`), the LED turns ON briefly.  
- Sensitivity can be adjusted using the potentiometer on the sensor module.  

---

## 🔧 Enhancements to Try
- Add a **buzzer** for an audible alert  
- Send vibration alerts via **Wi-Fi** (Pico W + MQTT)  
- Record vibration events with **timestamps** to SD card  
