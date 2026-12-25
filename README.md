# ESP32-Based 2.4 GHz RF Interference Research Project

## 🚀 Project Overview

This project explores 2.4 GHz wireless communication and radio-frequency interference concepts using an ESP32 DevKit V1 and NRF24L01+ transceiver module.

The project focuses on embedded systems, wireless communication, RF electronics, and hardware integration.

## 🔧 Hardware Components

- ESP32 DevKit V1
- NRF24L01+ RF Module
- 3.7V 2500mAh Rechargeable Battery
- TP4056 Charging Module
- Power Management Circuit
- ON/OFF Switch

## ⚙️ Working Principle

- The ESP32 acts as the main microcontroller.
- The NRF24L01+ communicates with the ESP32 using SPI.
- The module operates in the 2.4 GHz frequency band.
- The project explores RF channels and wireless signal interference.
- The ESP32 firmware manages the prototype's operating modes.

## 💻 Technologies Used

- Embedded C/C++
- Arduino IDE
- SPI Communication
- ESP32
- NRF24L01+
- 2.4 GHz RF Technology

## 🎯 Learning Outcomes

- Wireless communication fundamentals
- RF interference concepts
- ESP32 firmware development
- SPI hardware integration
- Battery-powered embedded systems

## 📸 Project Images

Add your hardware photographs and development images in the `images` folder.

## ⚠️ Safety Disclaimer

This repository is intended for educational RF research. Active radio interference can disrupt other communications and may be unlawful without authorization. Do not use the project to interfere with networks or devices.

## 👨‍💻 Project Status

Educational prototype and ongoing development.

ESP32 DevKit V1 – NRF24L01+ Connection Layout
NRF24L01+ → ESP32 DevKit V1
NRF24L01+       ESP32 DevKit V1
--------------------------------
VCC       --->  3V3
GND       --->  GND
CE        --->  GPIO 4
CSN       --->  GPIO 5
SCK       --->  GPIO 18
MOSI      --->  GPIO 23
MISO      --->  GPIO 19
IRQ       --->  Not Connected


Power Supply Connections
Battery (+)  ---> TP4056 B+
Battery (-)  ---> TP4056 B-

Regulated 5V (+) ---> ESP32 VIN / 5V
Regulated GND    ---> ESP32 GND

Regulated 3.3V (+) ---> NRF24L01+ VCC
GND                ---> NRF24L01+ GND
