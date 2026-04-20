# Sensoren Overview


Dieses Dokument beschreibt die in unserem Projekt verwendeten Sensoren:
- **DHT11** (Temperatur & Luftfeuchtigkeit)
- **MPU6050** (Beschleunigung & Gyroskop)
- **MikroE Click L86 M33** (GNSS)

---

## 1. DHT11 – Temperature & Humidity Sensor
<p align="center">
<img src="https://github.com/user-attachments/assets/37f20d7a-6e1f-45c5-9a4c-70fc17a463fb" width="260">
</p>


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
<p align="center">
<img src="https://github.com/user-attachments/assets/bd84f52b-0acf-4620-a53d-c6aa0d943da5" width="260">
</p>


**Typ:** 3‑Achsen‑Beschleunigung + 3‑Achsen‑Gyroskop  
**Kommunikation:** I²C (Adresse 0x68)  
**Versorgung:** 3.3V

**Datenblatt:**  
https://product.tdk.com/system/files/dam/doc/product/sensor/mortion-inertial/imu/data_sheet/mpu-6000-datasheet1.pdf

---

## 3. MikroE Click L86 M33 – GNSS
<p align="center">
<img src="https://github.com/user-attachments/assets/517e4b90-349b-4acd-ac04-e5c91a845bf4" width="300">
</p>


**Typ:** Multi‑GNSS‑Modul mit integrierter IMU  
**Kommunikation:** UART  
**Versorgung:** 3.3V  

**Genauigkeit aktuell (aus einer Messung):**  
<p align="center">
<img src="https://github.com/user-attachments/assets/cc0439d5-9f7b-4c42-b19e-c65b7f263826" width="350">
</p>


**Features:**
- GPS, GLONASS, Galileo, BeiDou  

**Anwendungen:**
- Navigation
- Streckentracking  

**Datenblatt:**  
https://4donline.ihs.com/images/VipMasterIC/IC/QWSC/QWSC-S-A0007269014/QWSC-S-A0007269014-1.pdf?hkey=CECEF36DEECDED6468708AAF2E19C0C6

---
