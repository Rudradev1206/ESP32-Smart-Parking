# IoT Smart Parking System (ESP32)

An automated parking management prototype built with an **ESP32** microcontroller, two IR obstacle sensors, an SG90 servo barrier gate, status LEDs, a 16×2 I2C LCD display, and a local Wi-Fi web dashboard.

![Circuit Diagram](./Circuit%20_Diagram_youtube.png)

## Repository Contents

| File | Description |
| :--- | :--- |
| `ioT_Code.txt` | ESP32 firmware with a Tailwind CSS real-time JSON web dashboard (matches `Circuit _Diagram_youtube.png`). |
| `Circuit _Diagram_youtube.png` | Fritzing wiring diagram (Eliyas Science Info layout). |
| `CODES_smartpark.pdf` | Printable single-page A4 firmware sheet (`Fig. 3`) with a 3-LED traffic-light setup and offline fallback. |
| `Lab_Record_smartpark.pdf` | 5-page laboratory record (`OUTR, Bhubaneswar` — Experiment No. 08). |
| `Procedure_smartpark.pdf` | Step-by-step hardware assembly, wiring, and testing guide. |

## Hardware Requirements

* ESP32 Development Board (30-pin / DevKit)
* 2× IR Obstacle Sensor Modules (Entry & Exit)
* SG90 Micro Servo Motor (boom barrier gate)
* 16×2 Alphanumeric LCD with PCF8574 I2C Adapter (`0x27`)
* Status LEDs (Red, Green — and Yellow if using the 3-LED variant)
* Breadboard, jumper wires, and a 5V DC power supply

## Pin Configuration Note

The files in this repository reflect slightly different hardware revisions. Match your wiring to whichever firmware or document you are using:

| Component | `ioT_Code.txt` & Diagram | `CODES_smartpark.pdf` | `Lab_Record_smartpark.pdf` |
| :--- | :--- | :--- | :--- |
| **Entry IR Sensor** | GPIO 18 | GPIO 14 | GPIO 32 |
| **Exit IR Sensor** | GPIO 19 | GPIO 27 | GPIO 33 |
| **Barrier Servo** | GPIO 25 | GPIO 13 | GPIO 13 |
| **Red LED** | GPIO 27 | GPIO 25 | GPIO 25 |
| **Yellow LED** | — | GPIO 26 | GPIO 26 |
| **Green LED** | GPIO 26 | GPIO 33 | GPIO 27 |
| **I2C LCD (SDA / SCL)** | GPIO 21 / GPIO 22 | GPIO 21 / GPIO 22 | GPIO 21 / GPIO 22 |

## Quick Start

1. Open `ioT_Code.txt` in the **Arduino IDE** (rename it to `ioT_Code.ino` if prompted to place it in a sketch folder).
2. Install the required libraries via **Library Manager**:
   * `LiquidCrystal_I2C`
   * `ESP32Servo`
3. Update the Wi-Fi credentials (`ssid` and `password`) in the sketch with your own local network details.
4. Select your **ESP32 Dev Module** board and COM port, then click **Upload**.
5. Open the **Serial Monitor** at `115200` baud to view the assigned IP address, and open it in a browser on the same network to access the live dashboard.

> **Security Note:** Do not commit personal Wi-Fi passwords to a public repository—replace them with placeholders before pushing updates.
