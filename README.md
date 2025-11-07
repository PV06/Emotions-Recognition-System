# Emotions-Recognition-System
Detects emotion from facial expressions, voice tone, and heart-rate input. If any parameter crosses a threshold, the system triggers a voice alert.

# Emotion Recognition and Regulation System

An AI-driven system that detects human emotions through facial expressions, voice tone, and (optional) heart rate monitoring designed to identify emotional spikes and provide real-time feedback using speech alerts.

## Overview

The Emotion Recognition and Regulation System integrates computer vision, audio signal processing, and deep learning to interpret a person’s emotional state.  
It can be used for mental wellness monitoring, child emotion analysis, or assistive therapy environments.

The system captures:
- 🎥 Facial emotion using a CNN (Convolutional Neural Network)  
- 🎙️ Voice tone using energy-based intensity detection  
- ❤️ Heart rate (simulated or from a pulse sensor)  

If the detected emotion or physiological signal indicates stress or anger, the system delivers a voice alert to help regulate emotions.

---

## Features

Real-time emotion recognition from webcam  
Speech tone detection using microphone input  
Simulated or sensor-based heart rate monitoring  
Voice alert system via text-to-speech (PyTTSx3)  
Built using TensorFlow, OpenCV, and Keras  
Modular and easy to extend for new features  

---

## System Flow

flowchart TD
A[Capture Face / Voice / Heart Rate] --> B[Preprocess Inputs]
B --> C[Emotion Detection (CNN + Audio Analysis)]
C --> D[Compare to Thresholds]
D -->|Emotion Spike| E[Trigger Voice Alert]
D -->|Normal| F[Continue Monitoring]

