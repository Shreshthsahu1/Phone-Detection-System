<div align="center">
  <h1>📵 No-Phone Zone System</h1>
  <p><strong>A Real-Time AI Phone Detection & Alert Mechanism</strong></p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/YOLOv8-blue?style=for-the-badge" />
</div>

<hr/>

## ✨ Overview

This intelligent application utilizes the power of **Computer Vision** (YOLOv8) to maintain a zero-distraction environment. Designed for **Focus Sessions**, **Workplaces**, or **Study Zones**, it continuously monitors the live webcam feed and triggers an auditory alert the moment a mobile phone is detected!

## 🚀 Key Features

*   **⚡ Real-Time Accuracy:** Powered by the cutting-edge `YOLOv8` nano model for highly responsive, lag-free object detection.
*   **🔊 Instant Audio Alert:** Plays immediate notification sounds when a phone enters the frame to combat distractions.
*   **🧠 Performance Optimized:** Intelligently incorporates frame-skipping and resolution scaling to ensure buttery-smooth execution even on standard laptops without dedicated GPUs.
*   **⚙️ Fully Customizable:** Effortlessly tweak confidence thresholds, detection cooldowns, and bounding-box cosmetics to suit your specific space.
*   **🛑 Smart Deactivation:** The alert continuously resets and only fires effectively when the digital distraction maintains presence.

## 🛠️ System Prerequisites

To run this application, ensure your system is equipped with:
*   🐍 **Python** (version 3.8 or above is highly recommended)
*   📷 A **Webcam** (built-in or external)
*   🔈 Functional speakers or a headset for audio alerts.

## 📦 Setting Up the Environment

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/Shreshthsahu1/Phone-Detection-System.git
    cd Phone-Detection-System
    ```
    
2.  **Install the Requirements:**
    Open your command prompt or terminal and execute the following command:
    ```bash
    pip install opencv-python ultralytics pygame
    ```

## 🚀 Ignition

Start the monitoring system by executing:
```bash
python app.py
```
*(Press the **`q`** key on your keyboard anytime to gracefully exit the application.)*

## 💡 How It Works Under The Hood
1. The camera captures consecutive frames.
2. `YOLOv8` scans strategically skipped frames for elements classified as `cell phone`.
3. If detected, boundary coordinates are calculated, marked vividly on the screen, and the asynchronous `pygame.mixer` engine is triggered to play `audio.mp3`.
4. High-performance frame-skipping maintains your CPU's speed while preserving video smoothness.

<br>
<p align="center">Built for a distraction-free world. Focus hard!</p>
