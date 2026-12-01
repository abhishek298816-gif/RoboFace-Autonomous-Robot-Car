#  RoboFace – Autonomous Robot Car

### ESP8266-Based Smart Obstacle-Avoiding Robot with Voice Interaction

RoboFace is an autonomous robotic car built using the ESP8266 NodeMCU. It detects nearby obstacles using an HC-SR04 ultrasonic sensor and controls its movement through an L298N motor driver.

The robot also features an interactive animated face with glowing eyes, blinking effects, and voice announcements through a connected smartphone.

---

##  Features

-  Autonomous movement without manual driving controls
-  Obstacle detection using HC-SR04 ultrasonic sensor
-  Motor control using L298N motor driver
-  Animated robot face with glowing eyes
-  Automatic eye-blinking animation
-  Voice announcements using smartphone browser
-  Live distance measurement
-  Automatic reverse and turning when an obstacle is detected
-  Wi-Fi-based connection with a mobile phone

##  Components Required

| Component | Quantity |
|---|---:|
| ESP8266 NodeMCU | 1 |
| L298N Motor Driver | 1 |
| HC-SR04 Ultrasonic Sensor | 1 |
| DC Gear Motors | 4 |
| Robot Car Chassis | 1 |
| 7.4V Rechargeable Battery | 1 |
| LM2596 Buck Converter | 1 |
| 1kΩ Resistor | 1 |
| 2kΩ Resistor | 1 |
| Jumper Wires | As required |

##  Pin Connections

### ESP8266 to L298N

| ESP8266 | L298N |
|---|---|
| D1 | IN1 |
| D2 | IN2 |
| D5 | IN3 |
| D6 | IN4 |
| GND | GND |

Keep ENA and ENB jumpers installed.

### ESP8266 to HC-SR04

| HC-SR04 | ESP8266 |
|---|---|
| VCC | Regulated 5V |
| GND | GND |
| TRIG | D0 |
| ECHO | D7 through voltage divider |

**Important:** Use a voltage divider to reduce the HC-SR04 ECHO signal to a safe ESP8266 input voltage.

##  Power Supply

The robot uses a 7.4V rechargeable battery.

- Battery positive → L298N +12V
- Battery negative → L298N GND
- Battery positive and negative → LM2596 IN+ and IN-
- LM2596 output adjusted to 5V → ESP8266 VIN and GND
- All grounds must be connected together.

Never connect the battery's 7.4V output directly to the ESP8266.

##  Software Requirements

- Arduino IDE
- ESP8266 Board Package
- ESP8266WiFi Library
- ESP8266WebServer Library
- Google Chrome or another compatible mobile browser

##  Installation

1. Install Arduino IDE.
2. Install the ESP8266 board package.
3. Connect the NodeMCU to your computer using USB.
4. Open `RoboFace_Voice_Fixed.ino`.
5. Select your ESP8266 NodeMCU board.
6. Select the correct COM port.
7. Upload the program.

##  Mobile Connection

After uploading the code:

1. Turn on the robot.
2. Connect your smartphone to the Wi-Fi network:

   **SSID:** `ROBO_FACE_BOT`

   **Password:** `robot1234`

3. Open your mobile browser.
4. Visit:

   `http://192.168.4.1`

5. Tap the **ENABLE VOICE** button.
6. Watch the robot face and hear voice announcements.

Voice output uses the smartphone's browser and speaker. The ESP8266 itself does not generate speech.

## 📏 Obstacle Detection

The robot uses a fixed obstacle detection threshold of **25 cm**.

| Distance | Robot Action |
|---|---|
| Above 25 cm | Moves forward |
| 25 cm or below | Detects obstacle |
| Obstacle detected | Stops and reverses |
| After reversing | Turns left or right |
| After turning | Resumes forward movement |

The robot alternates its turning direction. It does not scan the sides because no servo motor is used.

##  Project Objectives

- To develop an autonomous mobile robot.
- To understand ESP8266-based embedded systems.
- To implement ultrasonic distance measurement.
- To learn DC motor control using an L298N driver.
- To integrate Wi-Fi communication with a mobile interface.
- To explore browser-based voice interaction.

##  Future Improvements

- Add an ESP32-based advanced controller.
- Add servo-based ultrasonic scanning.
- Add voice command recognition.
- Improve obstacle avoidance using multiple sensors.
- Add a rechargeable battery monitoring system.
- Develop a more interactive robot face.

##  Project Information

**Project Name:** RoboFace – Autonomous Robot Car

**Controller:** ESP8266 NodeMCU

**Programming Language:** C++ (Arduino IDE)

**Interface:** HTML, CSS and JavaScript

**Main Technologies:** Embedded Systems, IoT, Robotics and Ultrasonic Sensing

## License

This project is shared for educational and learning purposes. You may use and modify the code with appropriate credit.

---

 If you find this project interesting, consider giving this repository a star on GitHub!

Thank you for visiting RoboFace!
