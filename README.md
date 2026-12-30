# ML-Based Embedded System for Real-Time Condition Monitoring and Emergency Detection in Elderly Care

EG7018 — Embedded Systems for Condition Monitoring and Control | Team 6

**Authors:** Vennela Kolisetti and Sai Aditya Pallela

## Overview

Two independent Seeed XIAO nRF52840 Sense nodes perform local TinyML inference for elderly-care emergency monitoring, with OLED, RGB LED and buzzer feedback. No cloud connection is required for inference.

## Edge Impulse models

| Model | Public project | Reported configuration |
|---|---|---|
| Motion | [937508](https://studio.edgeimpulse.com/public/937508/live) | WALK, IDLE, FALL; 100 Hz, 2 s windows, FFT spectral analysis, two dense layers; K-means anomaly detection explored |
| Voice | [936576](https://studio.edgeimpulse.com/public/936576/live) | HELP, PAIN, MEDICINE, NOISE; 16 kHz, 1 s windows, 13 MFCC coefficients, 20 ms frames, 10 ms stride, 2D CNN |

The report describes at least 50 samples per motion class and at least 40 per keyword class, with 80:20 training/testing splits. Audio was recorded under varying acoustic conditions and fall recordings included different orientations.

## Hardware and tools

Two XIAO nRF52840 Sense boards, onboard LSM6DS3 IMU and PDM microphone, SSD1306 128x64 I2C OLED displays, onboard RGB LEDs, GPIO 3 buzzer, Arduino IDE, U8x8lib, PDM and LSM6DS3 libraries, exported Edge Impulse Arduino libraries.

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

Reconstructed from the report's Arduino listing, not a MATLAB Stateflow model.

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

## Reported implementation and limitations

The report describes Arduino deployment on two boards and local alert demonstrations. The voice code uses a 0.75 threshold, while motion code uses 0.6 for falls and 0.5 for walking and idle. The motion sketch uses a 5 ms acquisition delay despite the reported 100 Hz training rate; sampling consistency needs checking. Voice code handles help/danger and ok labels whereas the dataset description lists HELP and NOISE; exported model labels should be checked. Serial1 is configured at 115200 baud and sends status strings; actual ambulance calls or remote caregiver notifications are not demonstrated by those strings. BLE cooperation and central-hub notifications are future extensions.

## Report figures

The final report contains nine Edge Impulse screenshots (PDF pages 11–15) and nine system-flowchart images (pages 24–26). Original image assets are pending upload. The Mermaid diagrams above are reconstructed from the firmware and report text, not extracted originals.

## Evaluation

The coursework target was at least 70% accuracy. Exact classifier and held-out test metrics should be transcribed from the original screenshots rather than inferred. The report describes iterative improvement through varied acoustic conditions and fall orientations.

## Safety

Academic prototype only; not a validated medical device or emergency response service.
