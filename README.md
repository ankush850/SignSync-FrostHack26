# Welcome to my Project
# SignSync ✨
*Real-Time ASL Translator | FrostHack - Xpecto'26 AI/ML Project*

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python)](https://python.org)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?logo=tensorflow)](https://tensorflow.org)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Hands-green?logo=google)](https://mediapipe.dev)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-blue?logo=opencv)](https://opencv.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.md)
[![FrostHack](https://img.shields.io/badge/FrostHack-Xpecto'26-9cf)](https://frosthack.example.com)
[![Streamlit](https://img.shields.io/badge/UI-Streamlit-red?logo=streamlit)](https://streamlit.io)


## 🎯 Overview
SignSync is an AI-powered real-time sign language translator that converts American Sign Language (ASL) gestures into instant speech and text. Built for FrostHack - Xpecto'26, this project bridges communication gaps using cutting-edge computer vision and machine learning.

👉 Live Demo Video: [Coming Soon]

📁 GitHub Repository: https://github.com/ankush850/SignSync-FrostHack26.git


## Architecture

```mermaid
graph TD
    A[Webcam Input] --> B[OpenCV Capture]
    B --> C[MediaPipe Hand Detection]
    C --> D[Extract 21 Landmarks]
    D --> E[TensorFlow Model]
    E --> F{Classification Result}
    F --> G[Text Display]
    F --> H[Speech Synthesis]
    G --> I[User Interface]
    H --> I
```

## ✨ **Features**


## ✅ Core Recognition

Real-time identification of ASL letters from A to Z with high accuracy

Quick detection of numeric hand signs from 0 to 9

Hand movement tracking using 21 key points for precise gesture capture

## ✅ Output & Interface

Instant voice output that speaks the recognized sign

On-screen text showing the detected letters or numbers live

Easy-to-use web interface built with Streamlit

Optional desktop application for offline use

## ✅ Advanced Capabilities

Option to join letters together to create words and sentences

Live display of system performance such as speed and accuracy

Confidence filtering to ignore unclear or weak detections

Settings that can be adjusted based on lighting and camera conditions

## 🔄 Planned Enhancements

Support for recognizing gestures using both hands

Detection of full words or commonly used gestures

Mobile application support for Android and iOS devices

Expansion to other sign languages beyond ASL


