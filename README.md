# Emergency Detection System for Elderly Individuals Living Alone

![TinyML](https://img.shields.io/badge/TinyML-Edge%20AI-blue) ![Edge Impulse](https://img.shields.io/badge/ML-Edge%20Impulse-purple) ![Arduino](https://img.shields.io/badge/Arduino-C%2FC%2B%2B-00979D) ![Platform](https://img.shields.io/badge/Platform-XIAO%20nRF52840-blue)

## Project overview

Academic project for EG7018 — Embedded Systems for Condition Monitoring and Control. The goal is a real-time wearable emergency detection prototype for older adults living alone, combining IMU movement recognition and microphone-based keyword spotting using two independent Edge Impulse models.

## Problem definition

Older adults living alone may experience falls, sudden illness, limited mobility and situations in which manual emergency controls are difficult to reach. The project explores automatic motion monitoring and hands-free distress recognition as complementary ways to identify potential emergencies and communicate actionable information to caregivers.

## Objectives and requirements

| Requirement | Coursework target |
| --- | --- |
| Motion recognition | Two movement classes and anomaly detection |
| Voice recognition | Three words or phrases |
| Classifier and deployment accuracy | At least 70% for each model (target, not measured result) |
| Data | Self-collected and labelled IMU and voice samples |
| Embedded platform | Seeed XIAO nRF52840 development platform |
| Deployment | Two Arduino prototypes |
| Response | Local indication and simulated Wi-Fi caregiver notification |

## Public Edge Impulse projects

| Pipeline | Project ID | Live project |
| --- | --- | --- |
| Motion classification and anomaly detection | 937508 | [Explore motion model](https://studio.edgeimpulse.com/public/937508/live) |
| Voice classification and keyword spotting | 936576 | [Explore voice model](https://studio.edgeimpulse.com/public/936576/live) |

## Proposed system architecture

```mermaid
flowchart TD
    A[IMU accelerometer] --> B[Motion preprocessing]
    B --> C[Movement classifier and anomaly detection]
    D[Microphone] --> E[Audio preprocessing]
    E --> F[Keyword classifier]
    C --> G[Emergency response logic]
    F --> G
    G --> H[OLED or serial status]
    G --> I[LED or buzzer]
    G --> J[Simulated caregiver notification]
```

This diagram represents the intended architecture; integrated operation is not independently verified.

## Hardware and software

| Component | Intended role |
| --- | --- |
| XIAO nRF52840 development platform | Embedded inference and control |
| IMU | Motion data acquisition |
| Microphone | Voice data acquisition |
| MicroSD card | Lab data recording support |
| OLED display | Status and alert messages |
| LEDs / buzzer | Visual and audible indications |
| Servo motor | Optional inactivity reminder |
| Edge Impulse Studio | Dataset management, feature extraction, training and evaluation |
| Arduino IDE / C/C++ | Embedded deployment and response logic |

The exact board variant, wiring, peripheral configuration and memory consumption remain to be documented. Wi-Fi notification is a simulated requirement; the nRF52840 does not provide native Wi-Fi.

## 1. Motion detection and anomaly detection

**Model:** [Edge Impulse project 937508](https://studio.edgeimpulse.com/public/937508/live)

### Data acquisition and preprocessing

The coursework calls for recording self-collected accelerometer samples, labelling two chosen movements, and evaluating anomalous motion. Example activities from the brief include walking, sitting and standing; possible abnormal patterns include sudden jerks, falls and inactivity. These examples are not confirmed model labels.

The intended workflow is to inspect sensor traces, establish training and testing datasets, compare feature extraction methods and evaluate how well features separate movements.

### Model development

- Configure the IMU input window and sampling settings.
- Compare motion feature extraction methods.
- Train a movement classifier and evaluate anomaly detection settings.
- Inspect classification errors and potential confusion between abrupt normal movements and unusual events.
- Refine data coverage and preprocessing before embedded deployment.

### Proposed Arduino response

| Detected condition (illustrative) | Intended response |
| --- | --- |
| Normal movement | Safe status on display or serial output |
| Potential fall or anomalous movement | Warning message and buzzer or LED |
| Prolonged inactivity | Optional servo-based reminder |

An anomaly is not proof of a fall. Actual labels, thresholds and firmware behavior require verification.

## 2. Voice detection and keyword spotting

**Model:** [Edge Impulse project 936576](https://studio.edgeimpulse.com/public/936576/live)

### Data acquisition and preprocessing

The coursework requires three selected words or phrases recorded by the student. Example keywords in the report template are Help, Emergency and Stop; these are illustrative, not verified labels. The template also recommends varying voice tone and noise conditions and collecting silence or household background sounds.

### Model development

- Configure audio input windows and preprocessing.
- Explore Mel-frequency cepstral coefficients (MFCC) and their parameters.
- Compare classification models for accuracy, inference speed and memory use.
- Review misclassifications and refine the dataset.
- Evaluate the model on held-out samples before Arduino deployment.

### Proposed Arduino response

| Detected condition | Intended response |
| --- | --- |
| Emergency keyword | Display a distress alert and optionally activate buzzer or LED |
| Non-emergency sound | Neutral status |
| Recognised assistance request | Simulated message appropriate to the request |

## Development and deployment workflow

```mermaid
flowchart TD
    A[Define emergency use cases] --> B[Record and label sensor data]
    B --> C[Create training and testing datasets]
    C --> D[Configure Edge Impulse processing blocks]
    D --> E[Train and tune models]
    E --> F[Evaluate classifier and test results]
    F --> G[Export model for Arduino]
    G --> H[Integrate sensor input and inference]
    H --> I[Map predictions to output responses]
    I --> J[Test embedded prototype]
```

For reproduction, open each public Edge Impulse project, inspect its impulse configuration and deployment options, and export the appropriate Arduino library where available. Install the library and compatible board support in Arduino IDE. Use the original project firmware when available; the repository does not currently provide verified build instructions or source sketches.

## Caregiver communication and false-alarm considerations

Potential recipients include family, professional caregivers, emergency responders and community support. The design should communicate the type and urgency of the detected event. Example messages include a potential fall warning, a request for assistance or a routine check-in. The coursework calls for considering false alarms, including distinguishing rapid sitting from a fall. Representative data, confidence thresholds and repeated-event checks are possible design improvements, not confirmed implemented features.

## Evaluation and reproducibility

| Evidence | Motion | Voice |
| --- | --- | --- |
| Public Edge Impulse link | Available | Available |
| Dataset size and train/test split | Not verified | Not verified |
| Actual class labels | Not verified | Not verified |
| Input sampling and window parameters | Not verified | Not verified |
| Feature extraction parameters | Not verified | Not verified |
| Network architecture and training settings | Not verified | Not verified |
| Classifier accuracy and confusion matrix | Not verified | Not verified |
| Held-out testing accuracy | Not verified | Not verified |
| Deployment accuracy, RAM, flash and latency | Not verified | Not verified |
| Original Arduino firmware and hardware demonstration | Not supplied | Not supplied |

The 70% coursework target must not be interpreted as an achieved accuracy. A complete evaluation should include dataset screenshots, impulse design, classifier results, model testing, MFCC parameters for voice, anomaly settings for motion, and demonstration of embedded responses.

## Technical areas covered

TinyML, edge AI, embedded C/C++, Arduino, nRF52840, IMU signal processing, audio processing, keyword spotting, anomaly detection, sensor data labelling, model evaluation, embedded inference and condition monitoring.

## References and academic context

- EG7018 Session 10 laboratory instructions.
- Project 2 challenge definition worksheet.
- Project 2 full report template.
- [Edge Impulse keyword spotting tutorial](https://docs.edgeimpulse.com/tutorials/end-to-end/keyword-spotting).
- Public Edge Impulse model links above.

The academic documents describe requirements and proposed examples rather than completed experimental results. Original coursework documents are not redistributed here.

## Limitations

This is an academic prototype, not a validated medical or emergency-response device. It should not replace professional monitoring or emergency services. The two-model architecture, output mappings and notification design are described as intended functionality until implementation evidence is available.

## Author

Vennela Kolisetti
