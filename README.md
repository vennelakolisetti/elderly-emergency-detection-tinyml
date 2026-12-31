# ML-Based Embedded System for Real-Time Condition Monitoring and Emergency Detection in Elderly Care

EG7018 — Embedded Systems for Condition Monitoring and Control | Team 6

**Authors:** Vennela Kolisetti and Sai Aditya Pallela

## Overview

Two independent Seeed XIAO nRF52840 Sense nodes perform local TinyML inference for elderly-care emergency monitoring, with OLED, RGB LED and buzzer feedback. No cloud connection is required for inference.

## Edge Impulse models

| Model | Edge Impulse project | Configuration |
|---|---|---|
| Motion | [937508](https://studio.edgeimpulse.com/public/937508/live) | WALK, IDLE, FALL; 100 Hz, 2 s windows, FFT spectral analysis, two dense layers; K-means anomaly detection explored |
| Voice | [936576](https://studio.edgeimpulse.com/public/936576/live) | HELP, PAIN, MEDICINE, NOISE; 16 kHz, 1 s windows, 13 MFCC coefficients, 20 ms frames, 10 ms stride, 2D CNN |

The dataset has at least 50 samples per motion class and at least 40 per keyword class, split 80:20 for training and testing. Audio was recorded in varying acoustic conditions, and falls were recorded in different orientations.

## Hardware and tools

- **Boards:** two Seeed XIAO nRF52840 Sense, with onboard LSM6DS3 IMU, PDM microphone and RGB LED
- **Display:** SSD1306 128x64 I2C OLED on each node
- **Alert:** buzzer on GPIO 3
- **Software:** Arduino IDE, Edge Impulse Arduino libraries, U8x8lib, PDM and LSM6DS3 libraries

## System architecture

```mermaid
flowchart TD
 A[PDM microphone] --> B[Voice node: MFCC and CNN]
 C[LSM6DS3 accelerometer] --> D[Motion node: spectral features and classifier]
 B --> E[Voice OLED, LED and buzzer]
 D --> F[Motion OLED, LED and buzzer]
 D --> G[Serial1 status messages]
```

## Voice firmware flow

```mermaid
flowchart TD
 A[Initialize OLED, PDM and classifier] --> B[Record audio slice]
 B --> C[Continuous inference]
 C --> D{Prediction confidence at least 0.75?}
 D -- No --> B
 D -- Yes --> E{Keyword}
 E -- help or danger --> F[Emergency: red LED and 2500 Hz buzzer]
 E -- pain --> G[Attention: blue LED]
 E -- medicine --> H[Medicine: green LED]
 E -- ok --> I[Safe: green LED]
 F --> B
 G --> B
 H --> B
 I --> B
```

## Motion firmware state logic

```mermaid
flowchart TD
 A[Initialize IMU, OLED and UART] --> B[Reset LEDs and acquire XYZ buffer]
 B --> C[Run classifier]
 C --> D{FALL score above 0.6?}
 D -- Yes --> E[Red LED, buzzer, fall alert]
 D -- No --> F{WALK score above 0.5?}
 F -- Yes --> G[Green LED, safe, reset idle timer]
 F -- No --> H{IDLE score above 0.5?}
 H -- No --> I[Unknown / low confidence]
 H -- Yes --> J{Idle duration above 5 seconds?}
 J -- Yes --> K[Blue LED, inactivity warning]
 J -- No --> L[Blue LED, monitoring]
 E --> M[Send status over Serial1]
 G --> M
 I --> M
 K --> M
 L --> M
 M --> B
```

## Alert thresholds

| Node | Class | Minimum score |
|---|---|---|
| Voice | Any keyword | 0.75 |
| Motion | FALL | 0.6 |
| Motion | WALK, IDLE | 0.5 |

The motion node also sends its status as text over Serial1 at 115200 baud.

## Project status and limitations

- The Arduino sketches and measured accuracy results are not in this repository yet. The coursework target was at least 70% accuracy.
- The motion sketch uses a 5 ms delay between samples, while the model was trained on 100 Hz data, so the live sampling rate may not match the training rate.
- The voice sketch handles `danger` and `ok` labels that are not in the dataset classes listed above.
- Alerts are local only. The system does not call an ambulance or notify a caregiver remotely.

## Future improvements

- Link the two nodes over BLE.
- Send notifications to a central hub.

## Safety

Academic prototype only. It is not a validated medical device or emergency response service.
