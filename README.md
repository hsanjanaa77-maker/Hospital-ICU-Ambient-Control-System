# Hospital-ICU-Ambient-Control-System
This project is an embedded system designed to monitor and control ambient conditions in hospital ICU rooms. 
It ensures optimal environmental parameters such as temperature, humidity, and air quality to enhance patient care and staff efficiency.

## Features
- Real-time sensor monitoring
- Emergency alert system integration
- STM32 HAL-based programming

## Technologies Used
- **STM32** microcontroller
- **HAL** (Hardware Abstraction Layer)
- **Embedded C**
- **LiquidCrystal I2C (16x2 LCD)** – For displaying real-time sensor values  
- **DHT11 Sensor** – For temperature and humidity monitoring
- **MQ135 Gas Sensor** – For monitoring indoor air quality, detecting gases like CO₂, NH₃, NOx, alcohol, benzene, and smoke

 ## Usage
• 	LCD displays temperature, humidity, and gas levels in real time
• 	Alerts trigger when thresholds are exceeded

## Folder Structure
- `HAL Programming/` — Contains code written using STM32 HAL libraries
