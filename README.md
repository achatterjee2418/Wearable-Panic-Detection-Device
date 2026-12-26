# Wearable-Panic-Detection-Device

## Project Overview
A smart wearable prototype designed to identify potential panic or distress situations by analysing physiological signals and other sensing inputs. The system uses an ESP32-S3 microcontroller as its central processing unit. A MAX30102 PPG sensor is used for physiological signal acquisition, enabling heart rate related analysis and heart rate variability (HRV) feature extraction. Machine learning techniques are explored to classify physiological patterns associated with normal and panic related states. The broader system architecture also incorporates an INMP441 microphone for audio-based distress detection, including the identification of scream like sounds, along with motion analysis as an additional source of contextual information. The proposed design aims to combine these sensing mechanisms to improve the identification of possible distress situations. 

## Project Objectives
- Develop a prototype capable of monitoring physiological signals using the ESP32-S3 and MAX30102 sensor.
- Analyse PPG signals and extract HRV features to identify physiological patterns associated with potential panic or distress states.
- Explore machine learning based classification for distinguishing normal and panic-related conditions.
- Incorporate audio sensing to identify distress related sounds, including screams.
- Explore motion-based monitoring to provide additional context during potential distress situations.
- Design an integrated emergency response system with GPS-based location tracking and GSM communication.
- Explore edge-based processing to support local detection and offline functionality.
- Extend the system through cloud deployment for remote monitoring and data management.

## Key Features
- **Physiological Monitoring:** PPG signal acquisition using the MAX30102 sensor.
- **HRV-Based Analysis:** Extraction of heart rate variability features from PPG signals.
- **Machine Learning:** Random Forest-based classification of physiological patterns.
- **Audio-Based Distress Detection:** Proposed microphone-based detection of scream-like and distress-related sounds.
- **Motion Analysis:** Additional movement-based information for contextual distress detection.
- **Edge Processing:** ESP32-S3-based processing architecture.
- **Emergency Location Tracking:** Planned GPS integration for sharing location during emergencies.
- **Emergency Alerts:** Planned GSM integration for sending alerts to predefined contacts.
- **Cloud Connectivity:** Planned cloud deployment for remote monitoring and data management.
- **Offline Functionality:** Intended local detection and decision-making without continuous internet connectivity.

The following image shows the hardware prototype developed using the ESP32-S3 and MAX30102 sensor:
![Wearable Panic Detection Device Hardware Prototype](Screenshot%202026-12-20%20012405.png)

## Model Performance
The project incorporates two machine learning components for physiological panic detection and audio-based distress detection.

### 1. HRV-Based Panic Detection: A Random Forest classifier analyses HRV features extracted from PPG signals to distinguish between Normal and Panic states.

| Evaluation Metric | Result |
|---|---:|
| Test Accuracy | 92.33% |
| ROC-AUC Score | 0.9375 |
| Panic Class Recall | 80% |
| Feature-Extracted Windows | 1,497 |

### 2. Audio-Based Scream Detection: The audio detection system follows a dual-gate approach:

- Gate 1: Scream Classification: Classifies audio into Child, Normal, Women, and Scream categories.
- Gate 2: Voice Biometric Verification: Compares voice embeddings to verify whether the detected voice matches the enrolled user.

| Evaluation Metric | Result |
|---|---:|
| Gate 1 Classification Accuracy | 98.17% |
| Same-Person Voice Similarity | 0.9032 |
| Automatic Verification Threshold | 0.6445 |
## Model Evaluation Results

### HRV-Based Panic Detection

![HRV ROC Curve](Screenshot%202026-12-26%20145700.png)

![HRV Confusion Matrix](Screenshot%202026-12-26%20145741.png)

### Audio-Based Scream Detection

![Audio Model Learning Curves](Screenshot%202026-12-26%20150415.png)

![Gate 1 Scream Classifier Confusion Matrix](Screenshot%202026-12-26%20150615.png)

![Gate 2 Biometric Similarity Distribution](Screenshot%202026-12-26%20150755.png)

![Scream Classification and Voice Enrollment Output](Screenshot%202026-12-26%20150904.png)

![Biometric Verification and Impostor Rejection Output](Screenshot%202026-12-26%20150914.png)


