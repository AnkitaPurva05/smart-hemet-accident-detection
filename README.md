# Smart Helmet Accident Detection System

## Overview
This project implements a smart helmet using embedded systems and IoT to improve rider safety. The system detects accidents using sensor data and sends the rider’s location to emergency contacts.

## Problem Statement
Road accidents often result in delayed medical assistance due to lack of immediate information. There is a need for an automated system that can detect accidents and notify contacts with accurate location data.

## Proposed Solution
The helmet integrates sensors and communication modules to:
- Detect whether the helmet is worn
- Identify accidents using intelligent detection logic
- Acquire GPS location
- Send emergency alerts via GSM

## Features
- Helmet wear detection using IR sensor
- Intelligent accident detection using accelerometer (MPU6050)
- GPS location tracking (Neo-6M)
- Emergency SMS alert using GSM (SIM800L)
- Ignition control based on helmet status

## System Architecture
1. Sensors collect data (IR, accelerometer)
2. Microcontroller processes data (ESP32/Arduino)
3. Accident detection logic evaluates conditions
4. GPS module provides location
5. GSM module sends alert message

## Components
- ESP32 or Arduino Uno
- MPU6050 accelerometer and gyroscope
- Neo-6M GPS module
- SIM800L GSM module
- IR sensor
- Relay module
- Buzzer
- Power supply

## Working Principle
1. The system checks if the helmet is worn
2. It continuously monitors motion and orientation
3. On detecting a sudden impact and abnormal tilt:
   - Waits for a short confirmation delay
   - If no movement is detected, confirms accident
4. Retrieves GPS coordinates
5. Sends SMS alert with location link

## Project Structure
smart-helmet-system/
├── code/
│   └── main.ino
├── circuit/
│   └── diagram.png
├── docs/
│   └── report.pdf
├── demo/
│   └── video.mp4
└── README.md

## Current Status
Initial setup completed. Core modules under development.

## Future Improvements
- Mobile application integration
- Cloud data logging
- Machine learning based accident detection
- Voice alert system
