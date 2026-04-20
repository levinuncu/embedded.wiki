# Sensoren Overview

Dieses Dokument beschreibt die in unserem Projekt verwendeten Sensoren:
- **DHT11** (Temperatur & Luftfeuchtigkeit)
- **MPU6050** (Beschleunigung & Gyroskop)
- **MikroE Click L86 M33** (GNSS)

---

## 1. DHT11 – Temperature & Humidity Sensor

**Typ:** Digitaler Temperatur- und Feuchtigkeitssensor  
**Kommunikation:** Single-Wire   
**Versorgung:** 3.3V  
**Messbereiche:**
- Temperatur: 0–50 °C  
- Luftfeuchtigkeit: 20–90 % RH  

**Datenblatt:**  
https://www.mouser.com/datasheet/2/758/DHT11-Technical-Data-Sheet-Translated-Version-1143054.pdf

---

## 2. MPU6050 – 6‑Axis IMU (Accelerometer + Gyroscope)

**Typ:** 3‑Achsen‑Beschleunigung + 3‑Achsen‑Gyroskop  
**Kommunikation:** I²C (Adresse 0x68)  
**Versorgung:** 3.3V

**Datenblatt:**  
https://cdn.sparkfun.com/datasheets/Sensors/Accelerometers/RM-MPU-6000A.pdf

---

## 3. MikroE Click L86 M33 – GNSS

**Typ:** Multi‑GNSS‑Modul mit integrierter IMU  
**Kommunikation:** UART  
**Versorgung:** 3.3V  

**Genauigkeit aktuell (aus einer Messung):**  
<img width="1085" height="555" alt="grafik" src="https://github.com/user-attachments/assets/cc0439d5-9f7b-4c42-b19e-c65b7f263826" />


**Features:**
- GPS, GLONASS, Galileo, BeiDou  

**Anwendungen:**
- Navigation
- Streckentracking  

**Datenblatt:**  
https://4donline.ihs.com/images/VipMasterIC/IC/QWSC/QWSC-S-A0007269014/QWSC-S-A0007269014-1.pdf?hkey=CECEF36DEECDED6468708AAF2E19C0C6

---
