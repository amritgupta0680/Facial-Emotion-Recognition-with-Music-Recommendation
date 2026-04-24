# 🎭 Real-Time Facial Emotion Recognition Based Music Recommendation System

This project presents a **real-time Facial Emotion Recognition (FER) system integrated with a music recommendation engine**, capable of dynamically suggesting songs based on the user's detected emotional state.

The system combines **deep learning, computer vision, and affective computing** to create an interactive and adaptive user experience.

---

## 📌 Abstract

Traditional music recommendation systems rely on historical user data and fail to capture **real-time emotional context**.  

This project introduces a **real-time FER-based recommendation system** using:
- EfficientNet-B0 for emotion classification  
- MTCNN for face detection  
- Confidence Gating + Temporal Voting for stability  

The system detects **7 human emotions** and maps them to a curated **Bollywood music dataset**, enabling **context-aware recommendations**.

📄 Based on research work: :contentReference[oaicite:0]{index=0}

---

## 🚀 Features

- 🎥 Real-time facial emotion detection (webcam)
- 🧠 Deep learning-based classification (EfficientNet-B0)
- 🎯 Stable predictions using temporal voting
- 🎤 Voice-based emotion input (alternative mode)
- 🎵 Emotion-aware music recommendation
- 🌐 Flask-based web application

---

## 🛠️ Tech Stack

- **Backend:** Python, Flask  
- **Deep Learning:** PyTorch  
- **Computer Vision:** OpenCV, MTCNN  
- **Frontend:** HTML, CSS  
- **Model Architecture:** EfficientNet-B0  

---

## 🧠 System Architecture

1. Webcam Input / Voice Input  
2. Face Detection using MTCNN  
3. Emotion Classification using EfficientNet-B0  
4. Confidence Gating (filters low-confidence predictions)  
5. Temporal Voting (stabilizes output)  
6. Emotion → Music Mapping  

---

## 📂 Project Structure
fer_flask_app/
│── app.py
│── model.pth
│── templates/
│── static/
│── uploads/
│── requirements.txt
│── README.md


---

## 📊 Model Details

- **Model:** EfficientNet-B0 (Transfer Learning)
- **Datasets Used:**
  - FER2013 (~35,000 images)
  - RAF-DB (~30,000 images)
- **Training Strategy:**
  - Stage 1: Train on FER2013  
  - Stage 2: Fine-tune on RAF-DB  

---

## 📈 Performance Metrics

### 🔹 Overall Accuracy
- ✅ **68% – 72% accuracy** on FER2013 validation set :contentReference[oaicite:1]{index=1}  

---

### 🔹 Class-wise F1 Scores

| Emotion   | F1 Score |
|----------|--------|
| Happy    | 0.79 |
| Surprise | 0.77 |
| Neutral  | 0.72 |
| Sad      | 0.68 |
| Angry    | 0.66 |
| Fear     | 0.60 |
| Disgust  | 0.52 |

📌 Higher accuracy observed for **Happy & Surprise**, lower for **Disgust (class imbalance issue)** :contentReference[oaicite:2]{index=2}  

---

## ⚙️ System Parameters

| Parameter | Value |
|----------|------|
| Frame Rate | 15 FPS |
| Confidence Threshold | 0.40 |
| Voting Buffer | 15 frames |
| Face Detection Interval | 1 sec |

---

## 🎯 Key Innovations

### 🔹 Confidence Gating
- Removes low-confidence predictions  
- Reduces noise in real-time inference  

### 🔹 Temporal Voting
- Uses sliding window buffer  
- Prevents emotion flickering  

👉 Result: **More stable and realistic emotion detection**

---

## 🎵 Music Recommendation System

- Maps 7 emotions → curated Bollywood dataset  
- Uses lyrics-based emotion tagging (VADER sentiment analysis)  
- Supports:
  - Emotion-based playlists  
  - Sorting by year / mood  

---

## ⚡ Real-Time Performance

- ⏱️ ~15 FPS on standard hardware  
- ⚡ Low latency pipeline  

| Component | Latency |
|----------|--------|
| Face Detection | 80–120 ms |
| Emotion Model | 25–35 ms |
| Voting Module | <5 ms |

---

## ▶️ How to Run Locally

```bash
pip install -r requirements.txt
python app.py