# Ultrasonic Distance Detection & Traffic Light Alert System

An Arduino-based distance detection project using an HC-SR04 ultrasonic sensor and three LEDs to indicate how close an object is.

## Tinkercad Simulation

[Open the project simulation](https://www.tinkercad.com/things/iMhbZLtCI5J-sizzling-waasa?sharecode=VNfh3kU19xSkTvAalIIOewJ3EseyREQifaT6bO9E1YQ)

## Components

- Arduino Uno
- HC-SR04 ultrasonic sensor
- Red, yellow, and green LEDs
- Breadboard and jumper wires
- Current-limiting resistors for the LEDs

## Pin Connections

| Component | Arduino pin |
|---|---:|
| HC-SR04 Trig | 2 |
| HC-SR04 Echo | 3 |
| Red LED | 6 |
| Yellow LED | 5 |
| Green LED | 4 |

Connect HC-SR04 VCC to 5V and GND to GND. Connect each LED through a suitable current-limiting resistor, with its cathode connected to GND.

## How It Works

1. The Arduino sends a trigger pulse to the HC-SR04.
2. The sensor returns an echo pulse.
3. The program converts the echo duration into a distance in centimeters.
4. The LEDs respond to the measured distance:

| Distance | Indicator |
|---|---|
| Less than 10 cm | Red LED |
| 10 cm to less than 20 cm | Yellow LED |
| 20 cm to 30 cm | Green LED |
| Greater than 30 cm | All LEDs off |

The measured distance is printed to the Serial Monitor at 9600 baud.

## Source Code

The original supplied sketch is in `src/Ultrasonic_Distance_Detection.ino`. Open it in Arduino IDE, select the correct board and port, then upload it to the Arduino Uno.

## Notes

- The sketch is preserved as supplied; its logic has not been changed.
- Pin mapping and thresholds above are read from the supplied sketch.
- The actual Tinkercad wiring should be checked against this pin mapping before building the physical circuit.
- `pulseIn()` is used without an explicit timeout, matching the supplied sketch.

## Technologies

Arduino Uno, C/C++, HC-SR04 Ultrasonic Sensor, Embedded Systems, Tinkercad Circuits.
