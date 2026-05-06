# NodeMCU ESP32 – Microcontroller Overview

Dieses Dokument beschreibt den verwendeten Mikrocontroller:
**NodeMCU ESP32 auf einem DevKitC V4 Board**.
<p align="center">
<img width="300" alt="grafik" src="https://github.com/user-attachments/assets/4956a552-57b0-4d6a-b827-271e3cebbf81" />
</p>
[1]

---

## 1. Überblick

**Datenblatt des ESPs:**  
https://documentation.espressif.com/esp32-wroom-32_datasheet_en.pdf

Wir haben uns für den Mikrocontroller entschieden, da dieser bereits die Möglichkeit hat Bluetooth ohne viel Konfiguration zu verwenden. 
Außerdem lässt sich dieser einfach mit Platform.io programmieren und konfigurieren. Im Gegensatz zum Arduino lässt dieser Mikrocontroller auch relativ stromsparend einsetzen.

---

## 2. DevKit C V4 Board

| **Kategorie**              | **Spezifikation**                                                                 |
|----------------------------|------------------------------------------------------------------------------------|
| **Wireless Protocol**      | 802.11 b/g/n/d/e/i/k/r                                                             |
| **Frequenzbereich**        | 2.4 – 2.5 GHz                                                                      |
| **Bluetooth Protocol**     | Bluetooth v4.2 BR/EDR und BLE                                                      |
| **Speicher**               | 4 MB Flash, 520 KB SRAM                                                            |
| **I/O‑Fähigkeiten**        | UART, I2C, SPI, I2S, PWM, SDIO, GPIO, ADC, DAC                                     |
| **Elektrische Eigenschaften** | 3.3 V Betriebsspannung, 15 mA pro GPIO, 80 mA durchschnittlicher Betriebsstrom |
| **Betriebstemperatur**     | –40 bis +125 °C                                                                    |
| **Sicherheitstypen**       | WPA / WPA2 / WPA2‑Enterprise / WPS                                                 |
| **Verschlüsselung**        | AES / RSA / ECC / SHA                                                              |
| **Netzwerkprotokolle**     | IPv4, IPv6, SSL, TCP, UDP, FTP, HTTP, MQTT                                        |
| **Abmessungen ESP32-WROOM-32**      | 18 × 25.5 × 3.1 mm / 18 × 19.2 × 3.2 mm                                            |
| **Pins**                   | 38                                                                                 |


**Docs:**  
https://cdn.shopify.com/s/files/1/1509/1638/files/ESP-32_DevKit_C_V4_Datenblatt_AZ-Delivery_Vertriebs_GmbH_24ec770f-c65e-4bd3-92c9-cd64b4d070b8.pdf?v=1615364587

---

## 3. Bluetooth Low Energy (BLE)

Der ESP32‑WROOM-32 unterstützt Bluetooth Low Energy. Für eine Einführung in BLE können die offiziellen Docs von Espressif gelesen werden. In unserem Fall haben wir ein eigenes BLE-Modul inkl. eigenem GATT-Service geschrieben. 

**BLE‑API Dokumentation:**  
https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/ble/overview.html

---

## 4. Verwendung im Projekt

Wir nutzen den ESP32 für:
- I²C‑Kommunikation mit MPU6050 
- UART-Kommunikation mit MikroE Click L86 M33 
- DHT11‑Auslesung  
- BLE‑Übertragung von Sensordaten  

---

## 5. Stromversorgung
- Die Stromversorgung des ESP32 erfolgt beim Development durch einen USB-Anschluss an den Laptop.
- Das Ziel ist es die Stromversorgung durch die Piezo-Elemente zu gewährleisten, ggf. mit einem Akku als Backup.

---
### Literatur
- https://blog.berrybase.de/esp32-node-mcu-module-anfaenger-guide/
- [1] https://cdn.shopify.com/s/files/1/1509/1638/files/ESP-32_DevKit_C_V4_Datenblatt_AZ-Delivery_Vertriebs_GmbH_24ec770f-c65e-4bd3-92c9-cd64b4d070b8.pdf?v=1615364587
