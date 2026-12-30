# Emergency Detection System for Elderly Individuals Living Alone

![TinyML](https://img.shields.io/badge/TinyML-Edge%20AI-blue) ![Edge Impulse](https://img.shields.io/badge/ML-Edge%20Impulse-purple)

## Project overview

An academic embedded AI project exploring motion and voice recognition to support emergency detection for elderly individuals living alone. The project uses two independent TinyML pipelines developed in Edge Impulse.

## Edge Impulse models

| Model | Application | Public project |
| --- | --- | --- |
| Motion detection | IMU-based motion classification and anomaly detection | [Project 937508](https://studio.edgeimpulse.com/public/937508/live) |
| Voice detection | Audio classification and keyword spotting | [Project 936576](https://studio.edgeimpulse.com/public/936576/live) |

## System concept

```mermaid
flowchart TD
    A[IMU motion data] --> B[Motion detection model]
    C[Microphone audio] --> D[Voice detection model]
    B --> E[Emergency decision logic]
    D --> E
    E --> F[Potential emergency indication]
```

## Technologies

- Edge Impulse and TinyML
- Embedded C/C++ and Arduino development
- IMU sensor data processing
- Audio signal processing and keyword spotting
- Embedded inference and anomaly detection

## Repository status

The public Edge Impulse projects are linked above. Firmware, hardware configuration, training metrics, confusion matrices and deployment measurements will be documented when the corresponding project files and verified results are available. The diagram represents the intended system concept, not a verified integrated implementation.

## Limitations

This is an academic prototype, not a validated medical or emergency-response device. It should not be relied upon as a substitute for professional monitoring or emergency services.

## Author

Vennela Kolisetti
