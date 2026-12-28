# Fall Direction and Safety Net Deployment System

## Project Overview

The Fall Direction and Safety Net Deployment System is a prototype designed to detect sudden movement using a PIR sensor and activate a safety-net deployment mechanism. An ESP32/microcontroller processes the sensor input and controls a servo motor and buzzer.

## Problem Statement

Falls can cause serious injuries, especially in environments where immediate protective measures are needed. This project explores an automated mechanism that responds to detected movement by deploying a safety net.

## Objectives

- Detect sudden movement using a PIR sensor.
- Control a servo-based safety-net deployment mechanism.
- Provide an audio alert using a buzzer.
- Support manual reset after activation.

## Technologies Used

- ESP32 / microcontroller
- Arduino IDE
- Embedded C/C++
- PIR sensor
- Servo motor
- Buzzer and reset switch

## Working Principle

1. The PIR sensor detects movement.
2. The microcontroller processes the sensor signal.
3. When the programmed trigger condition is met, the servo motor activates the deployment mechanism.
4. The buzzer provides an audio alert.
5. The system can be reset manually.

## Hardware Components

- ESP32 / microcontroller
- PIR motion sensor
- Servo motor
- Buzzer
- Manual reset switch
- Safety-net mechanism

## Circuit Diagram

![Circuit Diagram](circuit-diagram.png)

## Project Simulation

The circuit was designed and simulated using Tinkercad.

[View Tinkercad Simulation](https://www.tinkercad.com/things/euk2ss5zS4f-fall-detection-net-deploying)

## Results

The prototype was tested in a controlled environment. During testing, the sensor detected movement, the servo activated the deployment mechanism, and the buzzer provided an alert.

## My Contribution

- Led the project team and coordinated development activities.
- Worked on circuit development and hardware integration.
- Performed system testing and verified the prototype's functionality.

## Future Improvements

- Improve movement detection and reduce false triggers.
- Add advanced sensing and validation methods.
- Improve deployment reliability.
- Conduct more extensive testing.

## Project Report

[View Project Report (PDF)](Project_Report.pdf)

## Project Status

Prototype completed.

**Note:** This is an academic prototype and is not certified for real-world fall protection.
