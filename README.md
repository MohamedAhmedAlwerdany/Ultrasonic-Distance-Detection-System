Ultrasonic Distance Detection & Traffic Light Alert System

Project Overview

![Ultrasonic Circuit](images/WhatsApp%20Image%202026-12-17%20at%208.42.06%20PM.jpg)

An Arduino-based distance detection system using an HC-SR04 ultrasonic sensor and three LEDs to indicate the detected distance through a traffic-light alert system.

Components

- Arduino UNO
- HC-SR04 Ultrasonic Sensor
- Red LED
- Yellow LED
- Green LED
- Breadboard and Jumper Wires

How It Works

The ultrasonic sensor continuously measures the distance between the sensor and an object.

- Red LED: Turns ON when the distance is less than 10 cm.
- Yellow LED: Turns ON when the distance is between 10 and 20 cm.
- Green LED: Turns ON when the distance is between 20 and 30 cm.
- All LEDs OFF: When the distance is greater than 30 cm.

The measured distance is also displayed through the Serial Monitor.

Pin Configuration

Component| Arduino Pin
Trig| D2
Echo| D3
Red LED| D6
Yellow LED| D5
Green LED| D4

Technologies & Tools

- Arduino UNO
- Embedded C/C++
- Ultrasonic Sensor (HC-SR04)
- Tinkercad Circuits

Simulation

"View the Project on Tinkercad" (https://www.tinkercad.com/things/iMhbZLtCI5J-sizzling-waasa?sharecode=VNfh3kU19xSkTvAalIIOewJ3EseyREQifaT6bO9E1YQ)

Author

Mohamed Alwerdany

"GitHub Profile" (https://github.com/MohamedAhmedAlwerdany)
