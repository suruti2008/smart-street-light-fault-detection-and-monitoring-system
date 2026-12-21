# Smart Street Light Fault Detection and Monitoring System

**Team Green Wave – Smart Mobility and Transportation**
KPR Institute of Engineering and Technology (Autonomous), Coimbatore – Anna University, Chennai

An IoT-based system built on the ESP32 that switches street lights ON/OFF automatically, detects faults in individual lamps, reports the exact lamp number and fault type in real time, and alerts the operator when the Wi-Fi link itself fails.

## Team

| Name | Department |
|------|------------|
| Tharanitharan | AIML |
| Shruthi | AIML |
| Samyuktha | CSE |
| Anbuselvan | ECE |
| Dharanidharan | CS |

## Problem

Street-light maintenance still depends on manual night patrols and citizen complaints. A failed lamp can stay dark for days, and crews do not know which lamp failed or why. This project makes lamp faults visible within seconds.

## Features

- **Automatic ON/OFF** from an ambient light sensor, with a hysteresis band (ON below 30 %, OFF above 40 %) so lamps do not flicker at dusk and dawn.
- **10 lamps monitored by one controller**, using two CD74HC4067 analog multiplexers (current + light) and two cascaded 74HC595 shift registers (lamp drivers).
- **Four fault types**, each reported with its lamp number:

| Code | Fault | Condition |
|------|-------|-----------|
| F1 | Open circuit / lamp failure | Lamp ON and current < 40 mA |
| F2 | Over-current / short circuit | Lamp ON and current > 160 mA |
| F3 | Low illumination | Current normal but light < 60 % of calibrated reference |
| F4 | Stuck-ON (driver fault) | Lamp OFF but current > 5 mA |

- **Debouncing:** a fault is confirmed only after 3 consecutive abnormal readings, which removes false alarms.
- **Wi-Fi supervision:** loss of connection is detected after 3 failed checks (1.5 s apart); the buzzer sounds and the OLED shows "Wi-Fi: LOST!".
- **Local alerts:** 0.96" SSD1306 OLED and a buzzer.
- **Web dashboard** hosted on the ESP32 (auto-refresh every 2 s) plus a JSON endpoint at `/data`.

## Hardware

| Component | Purpose |
|-----------|---------|
| ESP32 DevKit V1 | Controller, Wi-Fi, web server |
| CD74HC4067 x2 | Route 10 shunt voltages and 10 lamp-LDR signals to the ADC |
| 74HC595 x2 | 10 lamp control outputs from 3 pins |
| IRLZ44N (or equivalent) x10 | Lamp switching |
| 4.7 Ω, 1 % shunt x10 | Lamp current sensing |
| White LED + 15 Ω x10 | Street-lamp model (about 100 mA each) |
| LDR (GL5528) x11 | 1 ambient + 10 per-lamp light sensors |
| SSD1306 OLED, active buzzer | Local display and alarm |
| 5 V / 3 A adapter, AMS1117-3.3 | Power supply |

Approximate prototype cost: **Rs. 2,400** for ten lamps (about Rs. 240 per lamp).

### ESP32 pin map

| Pin | Connected to |
|-----|--------------|
| GPIO34 | Ambient LDR divider (ADC) |
| GPIO35 | MUX-1 common (shunt voltages) |
| GPIO32 | MUX-2 common (lamp LDRs) |
| GPIO25 / 26 / 27 | 74HC595 data / clock / latch |
| GPIO14, 12, 13, 15 | MUX select lines S0–S3 |
| GPIO18 | Buzzer |
| GPIO21 / 22 | OLED SDA / SCL (I2C) |
| GPIO2 | Wi-Fi status LED |

## Getting Started

1. Install the Arduino IDE with the **ESP32 board package**.
2. Install the **Adafruit GFX** and **Adafruit SSD1306** libraries.
3. Open the firmware (Appendix I of the report) and set your Wi-Fi credentials:
   ```cpp
   const char* WIFI_SSID = "your-ssid";
   const char* WIFI_PASS = "your-password";
   ```
4. Select the **ESP32 Dev Module** board, upload, and open the serial monitor at 115200 baud.
5. Power on with all lamps healthy and wait about 3 seconds for calibration. Do not cover the lamp sensors during this time.
6. Open the IP address printed on the serial monitor in a browser on the same network to see the dashboard.

Dashboard tiles: green = working, red = hard fault, orange = low illumination.

## Test Results (bench prototype, 10 lamps)

| Parameter | Result |
|-----------|--------|
| Overall fault detection accuracy | 98.5 % (197 / 200 trials) |
| Fault location accuracy | 100 % of detected faults |
| Detection time (electrical faults) | 0.9 – 1.6 s |
| Detection time (low illumination) | about 2.4 s |
| Wi-Fi loss alert time | about 4.8 s |
| False alarms in 30-minute run | 0 |
| Energy saving vs. fixed 12 h timer | about 13 % |

The three missed detections were low-illumination trials affected by strong sunlight near a window.

## Limitations

- The prototype uses 5 V LED modules. A mains version needs isolated current sensors (Hall-effect or CT) and a safe enclosure.
- It depends on a local Wi-Fi network; LoRa or cellular would be needed for wide areas.
- The light reference is calibrated once and does not compensate for LDR ageing.
- The dashboard is local; there is no cloud storage or history yet.

## Future Work

Cloud dashboard over MQTT, SMS/e-mail alerts, LoRa/NB-IoT nodes, adaptive dimming, AI-based predictive maintenance, GPS tagging of poles, mains-level implementation and solar-powered nodes.

## Documentation

The full project report, including design, firmware listing, results and references, is in `docs/Smart_Street_Light_Project_Report.pdf`.

## SDG Relevance

SDG 7 (Affordable and Clean Energy), SDG 9 (Industry, Innovation and Infrastructure), SDG 11 (Sustainable Cities and Communities), SDG 13 (Climate Action).
