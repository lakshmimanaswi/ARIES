# AI-Powered Navigation Assistant for Visually Impaired People

## 📌 Project Overview

The AI-Powered Navigation Assistant is designed to help visually impaired individuals navigate safely in both indoor and outdoor environments. Unlike traditional navigation systems that rely on GPS, predefined landmarks, or special infrastructure, this project uses Artificial Intelligence, Computer Vision, and Machine Learning to provide infrastructure-free navigation.

The system detects nearby obstacles, identifies people and vehicles, estimates their distance, and provides real-time voice guidance to assist users in moving safely and independently.

---

## ✨ Features

- 🚶 Infrastructure-free navigation
- 👤 Real-time person detection
- 🚗 Vehicle and obstacle detection
- 📏 Distance estimation using AI
- 🔊 Voice-based navigation instructions
- 🧠 Machine Learning-based navigation decision system
- 📊 CSV dataset training and prediction
- 💻 Google Colab implementation

---

## 🛠️ Technologies Used

- Python
- Google Colab
- YOLOv8 (Object Detection)
- OpenCV
- Scikit-learn
- Random Forest Classifier
- Pandas
- NumPy
- Matplotlib
- gTTS (Google Text-to-Speech)

---

## 📂 Project Structure

```
AI_ASSISTANT_FOR_IMPAIRED_PEOPLE.ipynb
dataset.csv
object detection.png
decision.mp3
street.jpg.png
README.md
```

---

## ⚙️ Workflow

```
Camera/Input Image
        │
        ▼
YOLOv8 Object Detection
        │
        ▼
Feature Extraction
        │
        ▼
Machine Learning Model
(Random Forest)
        │
        ▼
Navigation Decision
        │
        ▼
Voice Guidance
```

---

## 🚀 How to Run

1. Clone this repository

```bash
git clone https://github.com/yourusername/ARIES.git
```

2. Install required libraries

```bash
pip install ultralytics
pip install opencv-python
pip install scikit-learn
pip install pandas
pip install matplotlib
pip install gtts
```

3. Open the notebook

```
AI_ASSISTANT_FOR_IMPAIRED_PEOPLE.ipynb
```

4. Upload the dataset

```
dataset.csv
```

5. Run all notebook cells sequentially.

---

## 📊 Dataset

The project uses a CSV dataset containing navigation-related features such as:

- Object information
- Obstacle positions
- Distance estimation
- Movement status
- Navigation decision labels

These features are used to train a Random Forest Classifier that predicts navigation actions.

---

## 🎯 Objectives

- Improve mobility for visually impaired users
- Detect obstacles in real time
- Provide voice-based navigation assistance
- Enable infrastructure-free navigation
- Increase user safety and independence

---

## 📈 Future Enhancements

- Live webcam navigation
- GPS integration
- Face recognition for familiar people
- Mobile application development
- Raspberry Pi deployment
- ESP32-CAM integration
- Wearable smart glasses support

---

## 👩‍💻 Author

**JAMPANI Lakshmi Manaswi**

B.Tech Computer Science and Engineering

---

## 📄 License

This project is developed for educational and research purposes.
