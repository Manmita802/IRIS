# IRIS — Vision to Voice

> A real-time American Sign Language (ASL) recognition system that converts hand gestures into spoken language using computer vision and machine learning.

---

## Overview

IRIS bridges the communication gap between the Deaf and hearing communities by capturing webcam frames, detecting hand landmarks via MediaPipe, classifying gestures using trained ML models, and outputting the result as speech — all in real time.

---

## Project Structure

```
IRIS_PROJECT/
├── backend/
│   ├── app.py                  # Flask API server
│   ├── predict.py              # Standalone webcam predictor (with TTS)
│   ├── train_model.py          # Model training script
│   ├── collect_data_1hand.py   # Data collection for letters (1 hand)
│   ├── collect_data_2hand.py   # Data collection for words (2 hands)
│   ├── generate_landmark_dataset.py
│   ├── train_digits_model.py
│   ├── predict_digits_webcam.py
│   ├── test_digits_model.py
│   ├── test_speech.py
│   ├── dataset_1hand.csv       # Letter landmark dataset
│   ├── dataset_2hand.csv       # Word landmark dataset
│   ├── asl_model.pkl           # Trained letter model (1 hand)
│   ├── word_model.pkl          # Trained word model (2 hands)
│   └── digits_model.pkl        # Trained digits model
├── frontend/
│   ├── index.html              # Main web UI
│   ├── script.js               # Camera capture & prediction logic
│   └── styles.css              # Glassmorphism dark UI styles
└── README.md
```

---

## How It Works

```
Webcam → MediaPipe (Hand Landmarks) → ML Model → Prediction → Speech Output
```

1. **Capture** — Webcam captures video frames (frontend or standalone)
2. **Track** — MediaPipe maps 21 hand landmarks per hand
3. **Classify** — RandomForest model predicts the sign:
   - 1 hand detected → **Letter model** (`asl_model.pkl`)
   - 2 hands detected → **Word model** (`word_model.pkl`)
4. **Speak** — Prediction is converted to speech via browser `speechSynthesis` (web) or `pyttsx3` (standalone)

---

## Technologies Used

| Layer | Technology |
|---|---|
| Language | Python 3, JavaScript |
| Computer Vision | OpenCV, MediaPipe |
| Machine Learning | scikit-learn (RandomForestClassifier) |
| Backend API | Flask, Flask-CORS |
| Frontend | HTML5, CSS3, Vanilla JS |
| Text-to-Speech | Web Speech API, pyttsx3 |
| Data | NumPy, Pandas |

---

## Getting Started

### Prerequisites
- Python 3.8+
- Webcam

### 1. Clone the Repository

```bash
git clone https://github.com/Manmita802/Iris_Sign_Language.git
cd Iris_Sign_Language
```

### 2. Set Up Virtual Environment

```bash
cd backend
python -m venv iris_env
iris_env\Scripts\activate        # Windows
# source iris_env/bin/activate   # macOS/Linux
```

### 3. Install Dependencies

```bash
pip install flask flask-cors opencv-python mediapipe scikit-learn numpy pandas pyttsx3
```

### 4. Run the Backend Server

```bash
cd backend
python app.py
```

Server starts at `http://127.0.0.1:5000`

### 5. Open the Frontend

Open `frontend/index.html` in your browser, navigate to the **Live Demo** section, and click **Start Camera**.

---

## Usage Modes

### Mode 1: Web App (Frontend + Flask API)
- Start `app.py` backend
- Open `index.html` in browser
- Click **Start Camera** — predictions appear on screen and are spoken via browser TTS

### Mode 2: Standalone Desktop App
```bash
cd backend
python predict.py
```
- Opens a webcam window directly
- Uses `pyttsx3` for local TTS
- Press `ESC` to exit

---

## Training our Own Models

### Step 1: Collect Data

```bash
# For letters (1 hand)
python collect_data_1hand.py
# Press the key corresponding to the letter you're signing to save a sample

# For words (2 hands)
python collect_data_2hand.py
```

### Step 2: Train the Model

```bash
python train_model.py
# Enter dataset file: dataset_1hand.csv  (or dataset_2hand.csv)
# Enter model name:   asl_model.pkl      (or word_model.pkl)
```

Model accuracy is printed after training and the `.pkl` file is saved automatically.

---

## API Reference

### `POST /predict_frame`

Accepts a base64-encoded webcam frame and returns the predicted sign.

**Request Body:**
```json
{
  "image": "data:image/jpeg;base64,/9j/4AAQ..."
}
```

**Response:**
```json
{
  "prediction": "Hello"
}
```

**Error Response:**
```json
{
  "error": "No image data provided"
}
```

---

## Future Improvements

- [ ] Add support for more gestures and signs
- [ ] Sentence-level prediction (combine letters/words over time)
- [ ] Improve model accuracy with deep learning (CNN/LSTM)
- [ ] Deploy as a cloud web application
- [ ] Support for multiple sign language systems (BSL, ISL, etc.)
- [ ] Mobile-responsive camera interface

---

## Team

| Name | Role |
|---|---|
| Manya Chaubey | Developer — 2nd Year CSE |
| Manmita Singh | Developer — 2nd Year CSE |


