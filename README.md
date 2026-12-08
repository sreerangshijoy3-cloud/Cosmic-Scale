# Universal Unit Converter

A simple, lightweight web application that converts any measurement into multiple equivalent units at the same time. Built using plain HTML, CSS, and JavaScript with no external libraries or frameworks.

## Features

- **Real-Time Conversion:** Results update instantly as you type a number or change the unit.
- **Multiple Categories:** Supports **Length**, **Weight**, **Temperature**, and **Time**.
- **All-in-One View:** Displays every equivalent unit in the selected category at once (e.g., typing `1 cm` simultaneously shows millimeters, meters, kilometers, inches, and feet).
- **Zero Dependencies:** Runs directly in any web browser offline without needing internet access or external packages.

## How It Works

Instead of writing separate conversion formulas between every possible pair of units, the JavaScript logic uses a **Base Unit** approach:

1. **Convert to Base Unit:** The user's input is first multiplied by a conversion factor to turn it into a standard base unit (`meters` for length, `kilograms` for weight, and `seconds` for time).
2. **Convert to Target Units:** That base value is then divided by each target unit's factor to calculate all the other measurements in the list.
3. **Temperature Handling:** Because temperature scales do not start at zero in the same place, Celsius, Fahrenheit, and Kelvin use standard offset formulas (`(C × 9/5) + 32` and `C + 273.15`).

## Project Structure

```text
cosmic scale/
├── index.html   
└── README.md   
