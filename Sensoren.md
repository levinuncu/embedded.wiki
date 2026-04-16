# Sensoren Overview

Dieses Dokument beschreibt die in unserem Projekt verwendeten Sensoren:
- **DHT11** (Temperatur & Luftfeuchtigkeit)
- **MPU6050** (Beschleunigung & Gyroskop)
- **u‑blox NEO‑M8U** (GNSS)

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

## 3. u‑blox NEO‑M8U – GNSS

**Typ:** Multi‑GNSS‑Modul mit integrierter IMU  
**Kommunikation:** I²C (Adresse 0x42)
**Versorgung:** 3.3V 

**Features:**
- GPS, GLONASS, Galileo, BeiDou  
- Dead Reckoning (IMU + GNSS Fusion)  
- UBX‑Binary‑Protokoll  
- Hohe Präzision und schnelle Fix‑Zeiten  

**Anwendungen:**
- Navigation
- Streckentracking  

**Datenblatt:**  
https://content.u-blox.com/sites/default/files/NEO-M8U_DataSheet_UBX-15015679.pdf

---
