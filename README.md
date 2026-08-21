# Gesture-Based Virtual P2P Content Sharing and Control System

An innovative, touchless computer vision application designed to facilitate secure, peer-to-peer file transfers and system control using real-time human hand gestures. This application leverages advanced machine learning models to eliminate the need for physical mice or keyboards, creating a seamless, sanitary, and futuristic human-computer interaction experience.

## 🚀 Key Features

*   **Touchless Interface:** Complete system navigation using standard webcams without physical input hardware.
*   **Dynamic Gesture Mapping:** Real-time translation of 21 explicit hand-joint spatial coordinates into custom system commands.
*   **Encrypted P2P Architecture:** Highly secure network pipeline executing point-to-point transfers protected by TLS/SSL layers.
*   **Resource Optimized:** High FPS rendering and processing suitable for standard consumer laptops.

## 🛠️ Tech Stack & Libraries

*   **Programming Language:** Python
*   **Computer Vision Framework:** Google MediaPipe (Hand Tracking Engine)
*   **Image Processing:** OpenCV (Open Source Computer Vision Library)
*   **Network & Security:** Sockets, TLS/SSL Wrapper Protocols

## 🧠 Gesture Logic & Architecture

The application calculates mathematical distances and tracking coordinates extracted from **21 unique landmark joints** on the user's hand:

1.  **Cursor Traversal:** Tracks the precise `(x, y)` coordinate matrix of **Landmark 8** (Index Finger Tip) and mirrors it dynamically to native display pixels.
2.  **Selection Execution (Click):** Implements **Euclidean distance** algorithms between **Landmark 4** (Thumb Tip) and **Landmark 8** (Index Finger Tip). A register drop below a calibrated pixel threshold triggers a mouse click.
3.  **Data Operations (Copy/Paste):** Parses the `y`-axis positions of finger tips relative to lower knuckles. A closed palm configurations fires a clipboard `Copy` hook, while an open palm executes a `Paste` action.

## 💻 Installation & Setup

1. Clone the repository to your local system:
   ```bash
   git clone https://github.com
   cd your-repo-name
   ```

2. Install the required external dependencies:
   ```bash
   pip install opencv-python mediapipe
   ```

3. Initialize the application engine:
   ```bash
   python main.py
   ```

---
Developed with dedication by **Vishal Iragouda Patil**
