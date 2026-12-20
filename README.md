# ESP32 Smart Parking System

An IoT-based smart parking prototype built with an ESP32 microcontroller, two IR obstacle sensors, an SG90 servo barrier gate, status LEDs, a 16×2 I2C LCD display, and a local Wi-Fi web dashboard.

## Included Files
* **`ioT_Code.txt`** — ESP32 firmware with a Tailwind CSS real-time JSON web dashboard (matches `Circuit _Diagram_youtube.png`).
* **`Circuit _Diagram_youtube.png`** — Fritzing wiring diagram (Eliyas Science Info layout).
* **`CODES_smartpark.pdf`** — Printable single-page A4 firmware sheet (`Fig. 3`) with a 3-LED traffic-light configuration and offline fallback.
* **`Lab_Record_smartpark.pdf`** — Official 5-page laboratory record (`OUTR, Bhubaneswar` — Experiment No. 08).
* **`Procedure_smartpark.pdf`** — Step-by-step hardware assembly, wiring, and testing guide.

## Pin Configuration Note
The included files reflect two slightly different hardware revisions:
| Component | `ioT_Code.txt` & Diagram | `CODES_smartpark.pdf` |
| :--- | :--- | :--- |
| Entry IR Sensor | GPIO 18 | GPIO 14 |
| Exit IR Sensor | GPIO 19 | GPIO 27 |
| Barrier Servo | GPIO 25 | GPIO 13 |
| Red LED | GPIO 27 | GPIO 25 |
| Yellow LED | — | GPIO 26 |
| Green LED | GPIO 26 | GPIO 33 |
| I2C LCD (SDA / SCL) | GPIO 21 / GPIO 22 | GPIO 21 / GPIO 22 |

> **Security Tip:** Replace the Wi-Fi SSID and password in the code with your own network credentials before flashing.
