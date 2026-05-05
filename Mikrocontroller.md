# ESP32‑C6 – Microcontroller Overview

Dieses Dokument beschreibt den verwendeten Mikrocontroller:
**NodeMCU ESP32 auf einem DevKitC V4 Board**.
<p align="center">
<img src="https://github.com/user-attachments/assets/38bbf7e6-ab04-4a0b-820b-836c4035a6e7" width="300">
</p>



---

## 1. Überblick

Der **ESP32** ist ein moderner RISC‑V‑basierter Mikrocontroller von Espressif mit Fokus auf:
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

Wir haben uns für den Mikrocontroller entschieden, da dieser bereits die Möglichkeit hat Bluetooth ohne viel Konfiguration zu verwenden.
Außerdem lässt sich dieser einfach mit Platform.io programmieren und konfigurieren.

---

## 2. DevKit C V4 Board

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
https://cdn.shopify.com/s/files/1/1509/1638/files/ESP-32_DevKit_C_V4_Datenblatt_AZ-Delivery_Vertriebs_GmbH_24ec770f-c65e-4bd3-92c9-cd64b4d070b8.pdf?v=1615364587

---

## 3. Bluetooth Low Energy (BLE)

Der ESP32‑C6 unterstützt **Bluetooth Low Energy 5**.

**BLE‑API Dokumentation:**  
https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/ble/overview.html

---

## 4. Verwendung im Projekt

Wir nutzen den ESP32 für:
- I²C‑Kommunikation mit MPU6050 & NEO‑M8U  
- DHT11‑Auslesung  
- BLE‑Übertragung von Sensordaten  

---

## Datenschema der BLE-Daten
