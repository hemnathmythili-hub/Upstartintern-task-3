# Upstartintern-task-3
Smart Traffic &amp; Pedestrian Crosswalk Node (Non-Blocking)
Smart Traffic Pedestrian Crossing System 🚦

Project Description

The Smart Traffic Pedestrian Crossing System is designed to improve pedestrian safety at road crossings. It uses an ESP32 microcontroller to control traffic signals and pedestrian crossing signals.

This project uses Non-Blocking Programming with the "millis()" function to perform multiple operations without stopping the program.

Components Used

- ESP32
- Red LED
- Yellow LED
- Green LED
- Pedestrian LED
- Push Button
- Resistors
- Wokwi Simulator

Working Principle

1. Initially, the vehicle signal shows green.
2. When a pedestrian presses the push button, the ESP32 detects the request.
3. The vehicle signal changes from green to yellow.
4. The vehicle signal turns red.
5. The pedestrian crossing signal turns ON.
6. After the crossing time, the pedestrian signal turns OFF.
7. The vehicle signal returns to green.

Non-Blocking Mode

- Uses the "millis()" function instead of "delay()".
- Avoids blocking the ESP32 program.
- Allows continuous button monitoring.
- Supports multiple operations simultaneously.
- Improves system responsiveness.

Features

- Automatic traffic signal control.
- Pedestrian crossing request detection.
- Non-blocking time management.
- Real-time signal switching.
- Improved pedestrian safety.

Applications

- School zones.
- College areas.
- Pedestrian crossings.
- Smart city traffic management.

Platform

Wokwi Simulator

Conclusion

This project demonstrates the use of ESP32 and non-blocking programming to develop an intelligent pedestrian crossing system. It improves responsiveness and demonstrates real-time embedded system concepts.
