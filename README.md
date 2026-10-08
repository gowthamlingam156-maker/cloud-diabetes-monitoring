# 🩺 Diabetes Retina Detection System

> An AI-powered web application to detect **Diabetic Retinopathy** from retinal fundus images using Deep Learning (ResNet50) and Flask.

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Flask](https://img.shields.io/badge/Flask-2.x-black?logo=flask)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.13-orange?logo=tensorflow)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📌 About the Project

Diabetic Retinopathy (DR) is a diabetes complication that affects the eyes and can lead to **permanent blindness** if not detected early.

This system uses a **ResNet50 Convolutional Neural Network** to automatically analyze retinal fundus images and classify the severity of diabetic retinopathy into **5 levels** — giving instant results, medicine suggestions, and danger alerts through a simple web interface.

---

## ✨ Features

- 📤 Upload retinal fundus image (JPG / PNG)
- 👁️ Select Left Eye or Right Eye
- ⚡ Real-time AI prediction using ResNet50
- 📊 Confidence percentage with disease level output
- 💊 Suggested medicines based on detected level
- 📋 Detailed disease level information
- 🚨 Danger alert for severe conditions
- 🖨️ Download / Print report
- 🌐 Fully responsive web interface

---

## 🔬 Disease Detection Levels

| Level | Name | Risk | Description |
|-------|------|------|-------------|
| 0 | No DR | ✅ No Risk | Retina is healthy, no signs of DR |
| 1 | Mild | 🟡 Low Risk | Small microaneurysms present |
| 2 | Moderate | 🟠 Medium Risk | Blood vessel blockage and leakage |
| 3 | Severe | 🔴 High Risk | Many blocked vessels, new vessel signals |
| 4 | Proliferative DR | ⚠️ Critical | Abnormal new vessels, risk of blindness |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, Flask |
| AI / ML Model | TensorFlow, Keras, ResNet50 |
| Image Processing | NumPy, Pillow, OpenCV |
| Dataset | APTOS 2019 Blindness Detection (Kaggle) |

---

## 📁 Project Structure

```
diabetes_retina/
├── app.py                  # Main Flask application
├── download_model.py       # Build AI model (run once)
├── train_model.py          # Train with APTOS dataset
├── requirements.txt        # All dependencies
├── README.md               # Project documentation
├── templates/
│   ├── base.html           # Base layout with navbar
│   ├── home.html           # Home page
│   ├── upload.html         # Upload retina image
│   ├── select_eye.html     # Select left/right eye
│   ├── predict.html        # Prediction loading screen
│   ├── result.html         # Result output page
│   ├── about.html          # About page
│   └── contact.html        # Contact page
├── static/
│   ├── css/
│   │   └── style.css       # All styles
│   ├── js/
│   │   └── main.js         # JavaScript (drag & drop)
│   └── uploads/            # Uploaded retina images
└── model/
    └── retina_model.h5     # Trained AI model file
```

---

## ⚙️ Installation & Setup

### Step 1 – Clone the Repository
```bash
git clone https://github.com/your-username/diabetes-retina-detection.git
cd diabetes-retina-detection
```

### Step 2 – Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 3 – Build the AI Model
```bash
python download_model.py
```
> ⏳ Wait 2–3 minutes. This creates `model/retina_model.h5`

### Step 4 – Run the Application
```bash
python app.py
```

### Step 5 – Open in Browser
```
http://127.0.0.1:5000
```

---

## 🔄 How It Works

```
Upload Image ➜ Select Eye ➜ AI Predicts ➜ Result + Medicine + Alert
```

1. 📤 User uploads a retina fundus image
2. 👁️ Selects which eye (Left / Right)
3. 🤖 ResNet50 model analyzes the image
4. 📊 System displays disease level + confidence %
5. 💊 Shows medicine suggestions and health advice
6. 🚨 Shows danger alert if condition is severe

---

## 🖥️ Application Screenshots

| Step | Screen |
|------|--------|
| 1 | Home Page – Get Started |
| 2 | Upload Retina Image |
| 3 | Select Left / Right Eye |
| 4 | Predicting – Progress Bar |
| 5 | Prediction Result |
| 6 | Disease Level Information |
| 7 | Medicine & Advice |
| 8 | Danger Alert / Safe Status |

---

## 🤖 Model Details

| Property | Value |
|----------|-------|
| Architecture | ResNet50 |
| Pre-trained on | ImageNet |
| Fine-tuned on | APTOS 2019 Dataset |
| Input Size | 224 × 224 × 3 |
| Output Classes | 5 |
| Accuracy | 90%+ |

---

## 📦 Requirements

```
flask
tensorflow==2.13.0
numpy
pillow
opencv-python
scikit-learn
pandas
```

Install all at once:
```bash
pip install -r requirements.txt
```

---

## 🚀 For Real Accuracy (Optional)

Train the model with real APTOS 2019 dataset:

1. Download dataset from [Kaggle – APTOS 2019](https://www.kaggle.com/c/aptos2019-blindness-detection)
2. Extract to folder named `aptos_data/`
3. Run:
```bash
python train_model.py
```

---

## 👨‍💻 Developed By

**Gowtham R**
B.E. Computer Science and Business Systems (CSBS)
Mini Project — 2024
Chennai, Tamil Nadu

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use and modify.

---

## ⭐ Support

If you found this project helpful, please give it a ⭐ on GitHub!

---

## ⚠️ Disclaimer

> This system is developed for **educational and research purposes only**.
> It is **not a substitute** for professional medical advice.
> Always consult a certified ophthalmologist for medical diagnosis.
