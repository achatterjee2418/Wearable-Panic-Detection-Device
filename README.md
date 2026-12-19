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
