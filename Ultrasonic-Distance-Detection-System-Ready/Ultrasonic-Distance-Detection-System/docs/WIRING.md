# Wiring Reference

Pin mapping from the supplied Arduino sketch:

| Part | Signal | Arduino Uno |
|---|---|---:|
| HC-SR04 | TRIG | D2 |
| HC-SR04 | ECHO | D3 |
| Red LED | Anode through resistor | D6 |
| Yellow LED | Anode through resistor | D5 |
| Green LED | Anode through resistor | D4 |

Power and ground:
- HC-SR04 VCC -> Arduino 5V
- HC-SR04 GND -> Arduino GND
- LED cathodes -> GND
- Use a current-limiting resistor in series with each LED.

This is a textual reference, not a verified circuit diagram. Compare it with the Tinkercad simulation before wiring physical hardware.
