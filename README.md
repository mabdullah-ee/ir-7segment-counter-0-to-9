# Digital Counter Using IR Sensor (0–9)

An **Arduino Uno** digital object counter that increments a **0–9** count on a seven-segment display when objects pass an **IR sensor**, paired with push-button controls (`upPin` on D3, `downPin` on D2) and an indicator LED (`l` on D4)[cite: 49, 50, 52, 53].

## Hardware & Circuit Overview

- **Microcontroller:** Arduino Uno controlling seven-segment pins (`a`–`g` on D11–D5), an indicator LED on D4, an IR sensor input on D12, and debounced input-pullup push buttons on D2 and D3[cite: 50, 52, 53].
- **Sensors & Indicators:** IR sensor module (`irSensorPin`), single seven-segment display, status LED, and a `240 Ω` resistor in the circuit schematic[cite: 49, 50, 52, 53].
- **Power & Build:** Powered via USB (PC, laptop, or power bank) or battery; prototyped on a breadboard and transferred to Veroboard[cite: 54].

## Firmware & Control Logic

- **IR Detection:** `sensor_check()` reads `irSensorPin` (`LOW` state) to increment the count (wrapping `> 9` back to `0`) and update the seven-segment display[cite: 52].
- **Button Handling:** `checkupxButtonPress()` and `checkdownxButtonPress()` monitor state changes with `100 ms` debounce delays[cite: 52, 53].
- **Display Driving:** `segmentdigit()` maps digits `0–9` to active segments (`a`–`g`), and `turnOff()` clears the display[cite: 52, 53, 54].

## Repository Contents

- `Arduino_Code.ino` — Arduino sketch handling IR sensing, button debouncing, and seven-segment digit rendering[cite: 49, 52, 53].
- `Circuit Diagram.png` — Schematic diagram of the Arduino Uno, IR sensor, seven-segment display, LED, resistor, and push buttons[cite: 49, 53].
- `Report.pdf` — IF-102 project report with component list, applications, code overview, and hardware photos[cite: 49, 50, 51, 54].
