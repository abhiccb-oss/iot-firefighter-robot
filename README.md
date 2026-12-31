# Fire Fighter Robot — IoT Autonomous System

An **IoT-based autonomous fire detection and extinguishing robot** powered by **Arduino UNO**, multi-directional IR flame sensors, motor control, and a servo-directed water pump mechanism.

- **Demo Video:** [Watch Project Video on YouTube](https://youtu.be/jsvAL9ogFBw?si=ThNkTDCRpyU8XcYt)
- **Project Document:** [`IOT-FireFighter-Robot-Report.pdf`](./IOT-FireFighter-Robot-Report.pdf)
- **Estimated Build Budget:** ₹2,490

## Working Principle

1. **Fire Detection:** Three 4-pin IR flame sensors continuously scan for fire direction and intensity.
2. **Autonomous Navigation:** Arduino UNO processes sensor intensity and drives 4× BO motors via an L298 motor driver toward the flame.
3. **Extinguishing System:** Activates a 5–9V water pump through a TIP-122 transistor while a mini servo sweeps the nozzle across the fire.
4. **Safety Cut-off:** Pump automatically shuts off when no flame is detected.

## Hardware Components

- Arduino UNO microcontroller
- 3× IR 4-pin Flame Sensors
- 4× BO Motors + Wheels & Chassis
- L298 Motor Driver Module
- Mini Servo Motor & 5–9V Water Pump + Tank
- 2× 3.7V 18650 Li-ion Batteries
- TIP-122 Transistor, 104 pF Capacitor, 1K Resistor, Breadboard & Jumper Wires

## Team

- **Abhishek Singh** (SYCS48) — *Group Leader*
- Aditya Yadav (SYCS56)
- Aman Singh (SYCS49)
- Ritesh Yadav (SYCS57)

---
GitHub: [@abhiccb-oss](https://github.com/abhiccb-oss) • Portfolio: https://abhiccb-oss.github.io/abhishek-portfolio/
