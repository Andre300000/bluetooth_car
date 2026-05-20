# ESP32 Bluetooth Gamepad RC Car

## Project Overview
This repository contains the C++ firmware for an ESP32-based remote-controlled car built in August 2025 using the Arduino IDE. The project utilises the `Bluepad32` library to connect standard Bluetooth gamepads to the ESP32, translating joystick inputs into mechanical movement via DC motors and a servo. 

## Key Features
* **Bluetooth Controller Integration:** Connects up to 4 gamepads simultaneously using the Bluepad32 library.
* **Omnidirectional Driving:** The left joystick handles motor speeds and directional mapping (forward, reverse, left, and right).
* **Deadzone Handling:** Implements a deadzone for the left joystick to ensure motors remain completely off when the stick is centred.
* **Servo Control:** Maps the right joystick's X-axis (-508 to 512) directly to a 0-180 degree servo position.
* **Serial Debugging:** Dumps real-time controller inputs (D-pad, buttons, axis, gyro, and accel data) to the serial monitor at a 115200 baud rate.

## Technology Stack & Dependencies
To run this project, you will need to install the following libraries in your Arduino IDE environment:
* `ESP32Servo.h` 
* `Bluepad32.h` 

## Hardware Pinout
The ESP32 pins are configured to interface with a standard dual-channel motor driver (like an L298N) and a servo motor. Wire your components according to the following mapping:

**Motor 1 (Left/Right)**
* **ENA (Speed):** Pin 14 
* **IN1 (Direction 1):** Pin 27 
* **IN2 (Direction 2):** Pin 26 

**Motor 2 (Left/Right)**
* **ENB (Speed):** Pin 32 
* **IN3 (Direction 1):** Pin 25 
* **IN4 (Direction 2):** Pin 33

**Servo Motor**
* **xServo:** Pin 15 

## Setup and Installation
1. Clone this repository to your local machine.
2. Open the `.ino` file in the Arduino IDE.
3. Ensure you have the ESP32 board manager installed and your specific ESP32 board selected.
4. Install the required `ESP32Servo` and `Bluepad32` libraries via the Library Manager.
5. Compile and flash the code to your ESP32.
6. Power on the ESP32 and put your Bluetooth gamepad into pairing mode to connect. 
7. *(Optional)* Open the Serial Monitor (115200 baud) to view connection status and input data.
