# 🚗 Driver Attention Detection System

## 📌 Overview

The **Driver Attention Detection System** is a Deep Learning-based project that classifies whether a driver is **attentive or distracted** using image data.

This project uses a **Convolutional Neural Network (CNN)** to analyze driver images and predict:

* **0 → Distracted Driver**
* **1 → Attentive Driver**

It follows a complete **end-to-end AI/ML pipeline**, including data preprocessing, model training, evaluation, and prediction.

---

## 📂 Dataset Structure

```
Distracted Drivers/
│
├── train/
│   ├── 0/   # Distracted driver images
│   └── 1/   # Attentive driver images
│
├── test/    # Unlabeled test images
│
├── train_labels.csv
└── sample_submission.csv
```

---

## ⚙️ Tech Stack

* Python
* TensorFlow / Keras
* NumPy & Pandas
* Matplotlib & Seaborn
* PIL (Image Processing)

---

## 🔄 Workflow

1. Data Cleaning (remove corrupted images)
2. Data Visualization
3. Image Preprocessing & Augmentation
4. Train-Validation Split
5. CNN Model Building
6. Model Training with EarlyStopping
7. Model Evaluation (Accuracy, Precision, Recall, F1)
8. Prediction on Test Data
9. Submission File Generation

---

## 🧠 Model Architecture

```
Input (128x128x3)
↓
Conv2D (32) + MaxPooling
↓
Conv2D (64) + MaxPooling
↓
Conv2D (128) + MaxPooling
↓
Flatten
↓
Dense (128) + Dropout
↓
Dense (1, Sigmoid)
```

---

## 📊 Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC
* Confusion Matrix

---

## 🚀 How to Run (Fork Method)

### 1️⃣ Fork the Repository

* Click on the **Fork** button on the top-right of this repository
* This will create a copy in your GitHub account

---

### 2️⃣ Clone Your Forked Repository

```
git clone https://github.com/your-username/driver-attention-detection.git
```

---

### 3️⃣ Navigate to Project Folder

```
cd driver-attention-detection
```

---

### 4️⃣ Install Dependencies

```
pip install -r requirements.txt
```

---

### 5️⃣ Add Dataset

* Download the dataset
* Place it inside the project folder as:

```
Distracted Drivers/
```

---

### 6️⃣ Run the Project

#### Option A: Jupyter Notebook

```
jupyter notebook
```

Open the notebook and run all cells.

---

#### Option B: Python Script

```
python main.py
```

---

## 📁 Output

The model generates a CSV file:

```
submissions.csv

file,label
img_1.jpg,0
img_2.jpg,1
```

---

## ⭐ Features

* End-to-end Deep Learning pipeline
* Data augmentation for better generalization
* EarlyStopping to prevent overfitting
* Multiple evaluation metrics
* Clean and modular code

---

## 🚀 Future Improvements

* Use Transfer Learning (MobileNet, ResNet, EfficientNet)
* Hyperparameter tuning
* Real-time detection using webcam
* Deploy as a web application

---

## 🙌 Acknowledgements

* TensorFlow & Keras documentation
* Dataset provided for AI/ML assessment

---

## 📬 Contact

Feel free to connect for suggestions or improvements!

---
