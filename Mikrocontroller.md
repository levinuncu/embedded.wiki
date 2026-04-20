# ESP32‑C6 – Microcontroller Overview

Dieses Dokument beschreibt den verwendeten Mikrocontroller:
**ESP32‑C6 auf dem DevKitC‑1 Board**.
<img width="1186" height="1208" alt="IMG20260420153635" src="https://github.com/user-attachments/assets/38bbf7e6-ab04-4a0b-820b-836c4035a6e7" />


---

## 1. Überblick

Der **ESP32‑C6** ist ein moderner RISC‑V‑basierter Mikrocontroller von Espressif mit Fokus auf:
- Wi‑Fi 6  
- Bluetooth Low Energy 5  
- Zigbee / Thread (802.15.4)  
- Niedriger Stromverbrauch  

**Architektur:**  
- 32‑bit RISC‑V Single‑Core  
- Bis zu 160 MHz  
- 512 KB SRAM  
- 4 MB Flash (DevKit‑1)  

**Datenblatt:**  
https://www.espressif.com/sites/default/files/documentation/esp32-c6_datasheet_en.pdf

---

## 2. DevKit‑1 Board

Das DevKit‑1 bietet:
- USB‑C für Strom & Flashing  
- On‑Board USB‑Serial‑Converter  
- 3.3V‑Regler  
- Exponierte GPIO‑Pins  
- Boot/Reset‑Buttons  

**Pin‑Features:**
- I²C auf frei wählbaren Pins  
- UART0 für Debug  
- SPI, PWM, ADC verfügbar  

**Docs:**  
https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c6/esp32-c6-devkitc-1/index.html

---

## 3. Bluetooth Low Energy (BLE)

Der ESP32‑C6 unterstützt **Bluetooth Low Energy 5**.

**BLE‑API Dokumentation:**  
https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/ble/overview.html

---

## 4. Verwendung im Projekt

Wir nutzen den ESP32‑C6 für:
- I²C‑Kommunikation mit MPU6050 & NEO‑M8U  
- DHT11‑Auslesung  
- BLE‑Übertragung von Sensordaten  

---
