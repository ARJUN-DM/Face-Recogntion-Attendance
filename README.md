# 🎯 Face Recognition Attendance System

A real-time, automated attendance system that uses **computer vision** and **facial recognition** to identify individuals from a live webcam feed and log their attendance with timestamps to a CSV file.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/OpenCV-4.x-green?logo=opencv&logoColor=white" alt="OpenCV"/>
  <img src="https://img.shields.io/badge/face__recognition-dlib-orange" alt="face_recognition"/>
  <img src="https://img.shields.io/badge/NumPy-Scientific-blue?logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/License-MIT-yellow" alt="License"/>
</p>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [System Architecture](#-system-architecture)
- [How It Works](#-how-it-works)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [Configuration](#-configuration)
- [Future Improvements](#-future-improvements)

---

## 🔍 Overview

This project automates the traditional attendance process using **face recognition**. Instead of manual roll calls or fingerprint scanners, the system:

1. Loads a database of known faces from images.
2. Generates unique **128-dimensional face encodings** for each person.
3. Captures a live video stream from the webcam.
4. Detects and matches faces in real time.
5. Automatically records the recognized person's name and entry time in a CSV log.

---

## ✨ Features

- 🎥 **Real-time face detection** from a live webcam feed
- 🧠 **128-d face encodings** powered by dlib's deep learning model
- 📊 **Automated attendance logging** to CSV with timestamps
- 🚫 **Duplicate prevention** — a person is logged only once per session
- 🎯 **Confidence thresholding** to distinguish known vs. unknown faces
- 🖼️ **On-screen visualization** with bounding boxes and name labels

---

## 🛠 Tech Stack

| Category | Technology |
|----------|-----------|
| Language | Python 3.10 |
| Computer Vision | OpenCV (`cv2`) |
| Face Recognition | `face_recognition` (dlib) |
| Numerical Computing | NumPy |
| Data Storage | CSV |

---

## 🏗 System Architecture

```mermaid
flowchart TD
    A[📁 Images_Attendance Folder] --> B[Load Known Images]
    B --> C[Generate 128-d Face Encodings]
    C --> D[(Known Encodings Database)]

    E[🎥 Webcam Live Feed] --> F[Capture Frame]
    F --> G[Resize & Convert BGR → RGB]
    G --> H[Detect Face Locations]
    H --> I[Encode Current Faces]

    D --> J{Compare Faces\nEuclidean Distance}
    I --> J
    J -->|Distance < 0.51| K[✅ Match Found]
    J -->|Distance ≥ 0.51| L[❓ Unknown Person]

    K --> M[Mark Attendance in CSV]
    K --> N[Draw Green Box + Name]
    L --> N
    N --> O[🖥 Display Output Window]
```

---

## ⚙️ How It Works

```mermaid
sequenceDiagram
    participant U as User
    participant CAM as Webcam
    participant APP as Attendance.py
    participant FR as face_recognition
    participant CSV as Attendance.csv

    APP->>APP: Load known images & encode faces
    U->>CAM: Stands in front of camera
    CAM->>APP: Streams video frame
    APP->>FR: Detect & encode face in frame
    FR-->>APP: Returns face encoding
    APP->>APP: Compare with known encodings
    alt Match (distance < 0.51)
        APP->>CSV: Log name + timestamp
        APP->>U: Display name with green box
    else No Match
        APP->>U: Display "Unknown_Person"
    end
```

### The Recognition Pipeline

1. **Encoding Phase** — Each image in `Images_Attendance/` is read, converted to RGB, and passed through dlib's model to produce a 128-dimensional feature vector.
2. **Detection Phase** — Each webcam frame is preprocessed (resized and color-converted) to speed up inference.
3. **Matching Phase** — `face_distance` computes the Euclidean distance between the live face and each known encoding. `np.argmin` selects the closest match.
4. **Decision** — If the smallest distance is below the **0.51 threshold**, the person is recognized; otherwise they are labeled `Unknown_Person`.
5. **Logging** — Recognized names are written to `Attendance.csv` with the current time, skipping anyone already logged.

---

## 📂 Project Structure

```
Face_Recognition_Attendance/
│
├── Attendance.py           # Main application — real-time recognition & logging
├── basics.py               # Demo script comparing two faces (learning/testing)
├── Attendance.csv          # Output log of attendance records
├── Images_Attendance/      # Database of known faces (one image per person)
│   ├── ADII.jpg
│   ├── Bill_Gates.jpg
│   └── Elon_Musk.jpg
└── README.md
```

---

## 🚀 Installation

> **Note:** The `face_recognition` library depends on `dlib`, which requires CMake and a C++ compiler.

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd Face_Recognition_Attendance

# 2. (Recommended) Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS/Linux

# 3. Install dependencies
pip install opencv-python numpy cmake dlib face_recognition
```

---

## ▶️ Usage

1. Add a clear, front-facing photo of each person to the `Images_Attendance/` folder.
   The **filename becomes the person's name** in the attendance log (e.g., `Elon_Musk.jpg` → `ELON_MUSK`).

2. Run the main application:

   ```bash
   python Attendance.py
   ```

3. Look into the webcam. When recognized, your name appears with a green bounding box and is logged to `Attendance.csv`.

4. To test face matching between two static images, run:

   ```bash
   python basics.py
   ```

---

## 🔧 Configuration

| Parameter | Location | Description |
|-----------|----------|-------------|
| `path` | `Attendance.py` | Folder containing known face images |
| Confidence threshold | `Attendance.py` (`faceDis[matchIndex] < 0.51`) | Lower = stricter matching |
| Resize scale | `Attendance.py` (`0.25`) | Frame downscale factor for faster processing |

---

## 🔮 Future Improvements

- 🗃️ Replace CSV with a relational database (SQLite / PostgreSQL)
- 🌐 Build a web dashboard (Flask / Streamlit) to view attendance records
- 🕒 Add date-based logging and check-in / check-out tracking
- 🔒 Add anti-spoofing / liveness detection to prevent photo-based fraud
- ⚡ GPU acceleration for higher frame rates with many faces

---

## 📜 License

This project is licensed under the MIT License.

---

<p align="center">Made with ❤️ using Python &amp; OpenCV</p>
