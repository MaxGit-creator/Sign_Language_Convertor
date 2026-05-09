# Sign Language Converter

A real-time Sign Language Translation System developed to assist hearing-impaired users by converting hand gestures into spoken and written language using Computer Vision and Deep Learning techniques.

---

## Features

- Real-time hand gesture detection
- Sign language to text conversion
- Text-to-speech output
- Speech-to-text integration
- User-friendly GUI interface
- Real-time webcam-based prediction
- Deep learning based gesture classification

---

## Technologies Used

- Python
- TensorFlow
- OpenCV
- MediaPipe
- NumPy
- Tkinter / Custom GUI Libraries

---

## Project Overview

This project uses MediaPipe for accurate hand landmark detection and TensorFlow-based Convolutional Neural Networks (CNNs) for gesture classification.

The system captures live video streams using OpenCV, preprocesses hand gestures, and predicts the corresponding sign language output in real time.

To improve model performance and generalization, data augmentation techniques were applied during training.

The application also integrates:
- Speech-to-Text
- Text-to-Speech

to enable full duplex communication between hearing-impaired and non-hearing-impaired users.

---

## Model Performance

- Achieved approximately **86% accuracy**
- Real-time gesture recognition using CNN architecture
- Improved robustness through dataset augmentation

---

## Key Functionalities

### Hand Landmark Detection
Implemented using MediaPipe for accurate tracking of hand movements and finger positions.

### Gesture Classification
Used TensorFlow CNN models for sign recognition and prediction.

### Real-Time Video Processing
OpenCV handles:
- webcam access
- frame preprocessing
- segmentation
- live predictions

### Speech Integration
- Converts recognized signs into speech
- Supports voice-based interaction

---

## Folder Structure

```bash
Sign_Language/
│
├── dataset/
├── models/
├── notebooks/
├── app.py
├── train.py
├── requirements.txt
├── README.md
└── assets/
