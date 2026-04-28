🌿 eGarden - Smart Garden IoT System
eGarden is a smart garden automation system built on a multi-node architecture utilizing STM32 and ESP32 microcontrollers. The system enables high-precision environmental data acquisition and remote control of agricultural actuators via a web-based interface.

System Architecture & Key Features:

Sensor Node (STM32F411RE): Acts as the central data acquisition unit. It processes hardware signals from the air temperature & humidity sensor (AHT10 via I2C), soil moisture sensor (ADC), ambient light sensor (ADC), and real-time clock module (DS3231). Raw data is filtered, formatted into standardized JSON strings, and transmitted continuously via the UART protocol.

Gateway & Control Node (ESP32): Receives and parses JSON payloads from the STM32. The ESP32 is responsible for executing local automation logic, including:

Auto-Light: Automatically toggles the lighting system based on predefined light intensity thresholds.

Auto-Irrigation: Automatically triggers the water pump for a minimum required cycle when environmental conditions drop below the activation threshold.

Local Web Server: An embedded HTTP server hosted on the ESP32, utilizing LittleFS to store the frontend source code (HTML/JS). The system exposes RESTful APIs (/api/status, /api/control), allowing users to monitor real-time metrics and manually override the pump and lighting controls from any device on the local local WiFi network.

Technologies & Protocols:

Languages & Core: C/C++ (STM32 HAL Library, Arduino Core for ESP32).

Hardware Interfaces: UART, I2C, ADC.

Web & Data: HTML/JS, Asynchronous Web Server, JSON Parsing (ArduinoJson).
