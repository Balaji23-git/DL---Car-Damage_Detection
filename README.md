# 🚗 Vehicle Damage Detection App

An AI-powered web application that detects and classifies vehicle damage from uploaded car images using Deep Learning and Transfer Learning techniques.

Built with a fine-tuned ResNet50 model.

---

This app let's you drag and drop an image of a car and it will tell you what kind of damage it has.
The model is trained on third quarter front and rare view hence the picture should capture the third quarter front or rare view of a car. 


## 📸 Demo

Drag and drop a vehicle image into the app and receive an instant prediction of the damage category.

![App Screenshot](images/App_UI.PNG)

---

# ✨ Features

- Upload vehicle images directly through the web UI
- Real-time damage prediction
- Transfer learning using ResNet50
- Clean and interactive Streamlit interface
- Supports multiple vehicle damage categories
- Lightweight and easy to run locally

---

# 🧠 Model Overview

The model was trained using Transfer Learning with **ResNet50**.

### 🔹 Architecture
- Pretrained ResNet50 backbone
- Custom classification head
- Fine-tuned on vehicle damage dataset

### 🔹 Dataset Information
- ~1700 training images
- 6 target classes

### 🔹 Damage Categories

| Category | Description |
|---|---|
| Front Normal | No visible front damage |
| Front Crushed | Major front impact/crush damage |
| Front Breakage | Front part breakage/detachment |
| Rear Normal | No visible rear damage |
| Rear Crushed | Major rear impact/crush damage |
| Rear Breakage | Rear part breakage/detachment |

### 🔹 Model Performance
- Validation Accuracy: **~80%**

---

# ⚠️ Important Note

The model was primarily trained on:

- Third-quarter front views
- Third-quarter rear views

For best predictions, upload images captured from similar angles.

### ✅ Recommended Input

- Clear vehicle image
- Proper lighting
- Front/rear quarter angle view

### ❌ May Reduce Accuracy

- Side-only images
- Blurry images
- Very dark lighting
- Multiple vehicles in frame

---

# 📂 Project Structure

```text
project/
│
├── app.py
├── saved_model.pth
├── requirements.txt
├── README.md
├── app_screenshot.jpg
│
├── dataset/
│   ├── train/
│   └── test/
│
└── notebooks/

---

# 🖼️ Example Predictions

## Front Crushed
![Front Damage](images/front_damage_example.PNG)

## Rear Breakage
![Rear Damage](images/rear_damage_example.PNG)

---

# 🔮 Future Improvements

- Improve model accuracy with larger dataset
- Add damage localization using object detection
- Deploy on cloud platforms
- Mobile-friendly UI
- Multi-angle vehicle support

---

# 📌 Learnings From This Project

- Transfer Learning with ResNet50
- Image preprocessing and augmentation
- CNN-based image classification
- Building ML web apps with Streamlit
- Model deployment workflow

---

## 🧠 Why Transfer Learning?

The dataset used for this project contained only around **2300 total images** for training and testing combined.

Training a deep CNN model completely from scratch on a relatively small dataset can often lead to:
- Overfitting
- Poor generalization
- Longer training time

To overcome this, **Transfer Learning** was used with **ResNet50**, a pretrained convolutional neural network trained on the ImageNet dataset.

Using pretrained features from ResNet50 helped the model learn vehicle damage patterns more effectively even with limited training data.

### 📊 Model Performance
- Model Used: **ResNet50**
- Technique: **Transfer Learning**
- Dataset Size: **~2300 images**
- Overall Accuracy: **0.78 (78%)**

# 👨‍💻 Author

Developed as a Deep Learning & Computer Vision project focused on practical AI deployment.

```