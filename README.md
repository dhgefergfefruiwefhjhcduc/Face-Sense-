# 👁️ Face Sense  
**AI-Powered Face, Eye & Iris Analysis System**

Face Sense is an intelligent computer vision project designed to detect and analyze **faces, eyes, and irises** from images or video streams using deep learning. The system combines multiple models to provide robust, real-time visual understanding and can be integrated into security, research, or human–computer interaction applications.

---

## 🚀 Project Overview

Face Sense is built to simulate how machines can *perceive human facial features*. Instead of just detecting a face, the system goes deeper — identifying **eye regions**, **iris presence**, and **facial visibility** to make higher-level decisions.

This project demonstrates practical applications of:

- Computer Vision  
- Real-time Video Processing  
- Multi-model inference pipelines  

---

## ✨ Key Features

🔹 **Face Detection**  
Detects whether a human face is present in the frame.

🔹 **Eye Detection**  
Identifies and validates the presence of eyes inside the detected face region.

🔹 **Iris Detection**  
Performs fine-grained detection to check iris visibility and clarity.

🔹 **Multi-Stage AI Pipeline**  
Each detection stage supports the next, making the system more accurate and structured.

🔹 **Confidence-Based Predictions**  
Displays prediction probabilities for better interpretability.

---

## 🧠 How It Works

Face Sense follows a **layered detection pipeline**:

1. **Face Model**  
   Detects the presence of a face in the frame.

2. **Eye Model**  
   Once a face is detected, the eye model checks if eyes are visible and properly located.

3. **Iris Model**  
   A specialized model that zooms further into the eye region to detect the iris.

This structured approach improves reliability compared to a single-model solution.

---

## 🏗️ Tech Stack

| Category | Technology |
|---------|------------|
| Language | Python |
| Computer Vision | OpenCV, Mediapipe |
| Data Handling | NumPy, Pandas |

---

## 📁 Project Structure



```
face_landmarker.task
FaceSense.ipynb          # Demo / visualizer for running inference on videos
label_frames.ipynb       # Tools to label frames or prepare ground-truth annotations
metric.ipynb             # Evaluation notebook: computes metrics, plots, and reports
requirements.txt         # Python dependencies
data/
    Ground_truth/        # CSV ground-truth landmark annotations
        ground_truth_video1.csv
        ground_truth_video3.csv
    Prediction/          # CSV model predictions
        pred_video1.csv
        pred_video3.csv
output_video/            # Generated annotated output videos
results/                 # Numeric results and summary reports
video/                   # Raw input videos
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/face-sense.git
cd face-sense
```

### 2️⃣ Create Virtual Environment (Recommended)
```bash
python -m venv venv
source venv/bin/activate      # Mac/Linux
venv\Scripts\activate         # Windows
```

### 3️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

---


## 📊 Model Performance (Sample Results)

| Model      | Task            | Accuracy |
|-----------|-----------------|----------|
| Face Model | Face Detection | ~75%     |
| Eye Model  | Eye Detection  | ~98%     |
| Iris Model | Iris Detection | ~65%     |

> ⚠️ **Note:** Real-world accuracy may vary due to lighting, occlusions, camera quality, and labeling noise in training data.

---

## 🧪 Use Cases

✔️ Smart Attendance Systems  
✔️ Driver Drowsiness Monitoring  
✔️ Biometric Preprocessing  
✔️ Human Attention Tracking  
✔️ Research in Eye & Gaze Analysis  

---

## 🔮 Future Improvements

- 🔹 Improve iris model accuracy with better dataset  
- 🔹 Add gaze direction estimation  
- 🔹 Optimize for mobile/edge devices  
- 🔹 Add face recognition module  
- 🔹 Deploy as a REST API  
- 🔹 Add real-time alert system for closed eyes or missing iris detection  

---

## 🤝 Contributing

Contributions are welcome! If you'd like to improve Face Sense:

1. Fork the repository  
2. Create a new branch (`feature-new`)  
3. Commit your changes  
4. Push to the branch  
5. Open a Pull Request  

---

## 📜 License

This project is open-source and available under the **MIT License**.

---

## 👨‍💻 Author

**Priyanshu**  
B.Tech CSE (Data Science) | AI & Full Stack Developer  
Passionate about Computer Vision, AI Systems, and Real-World ML Applications

---

## ⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub — it helps others discover it too!
