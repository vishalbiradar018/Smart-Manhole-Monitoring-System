Smart Manhole Monitoring and Safety System Using IoT

Project Overview

A working IoT-based Smart Manhole Monitoring and Safety System developed to monitor manhole conditions and improve sanitation worker safety.

Objectives

- Monitor water levels inside the manhole.
- Detect gas levels.
- Monitor temperature and humidity.
- Detect human presence.
- Provide remote monitoring through the Blynk IoT platform.
- Generate alerts during abnormal conditions.

Components Used

- Arduino Uno
- ESP32-WROOM
- HC-SR04 Ultrasonic Sensor
- MQ-Series Gas Sensor
- DHT11 Sensor
- IR Proximity Sensor
- RC522 RFID Reader and RFID Card
- 16×2 LCD with I2C
- Servo Motor
- Buzzer
- Push Button
- Power Supply

Working Principle

Sensors collect information about the manhole conditions. Arduino Uno and ESP32 process the sensor readings. The ESP32 uses Wi-Fi to send data to the Blynk IoT platform for remote monitoring.

When abnormal conditions are detected, the system provides alerts through a buzzer and the monitoring interface. The servo motor and RFID system provide additional automated and access-related operations.

Technologies Used

- Embedded Systems
- Arduino
- ESP32
- IoT
- Blynk IoT
- Sensor Interfacing

Project Status

Working prototype completed.

Future Improvements

- Improve monitoring accuracy.
- Add more advanced safety features.
- Enhance remote monitoring and reporting.
