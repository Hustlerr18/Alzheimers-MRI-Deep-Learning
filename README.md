# 🧠 Alzheimer's Disease Classification Using Deep Learning

A deep learning project for **Alzheimer's disease classification from brain MRI scans** using 2D CNN, 3D CNN, and Hybrid 2D+3D CNN architectures.

> **Note:** This project is developed for academic and research purposes and is not intended for clinical diagnosis.

---

## 📌 Overview

The project explores deep learning techniques for automatically classifying Alzheimer's disease stages from MRI images.

Three approaches are implemented and compared:

* **2D CNN** — extracts features from individual MRI slices.
* **3D CNN** — learns spatial features directly from 3D MRI volumes.
* **Hybrid 2D + 3D CNN** — combines 2D feature extraction with 3D spatial analysis.

---

## 🎯 Objectives

* Develop an MRI-based Alzheimer's classification pipeline.
* Preprocess and normalize MRI images.
* Compare 2D and 3D CNN architectures.
* Develop a Hybrid 2D+3D deep learning model.
* Evaluate models using classification metrics.
* Apply **Grad-CAM** for model explainability.

---

## 🏗️ Workflow

```text
MRI Dataset
     ↓
Preprocessing
     ↓
 ┌───────────────┬───────────────┐
 │               │               │
 ▼               ▼               ▼
2D CNN         3D CNN       Hybrid 2D+3D
 │               │               │
 └───────────────┴───────────────┘
                 ↓
          Model Evaluation
                 ↓
             Grad-CAM
```

---

## 📂 Repository Structure

```text
Alzheimers-MRI-Deep-Learning/
│
├── README.md
├── 01_2D_CNN.ipynb
├── 02_3D_CNN.ipynb
├── 03_Hybrid_2D_3D_CNN.ipynb
└── Project_report_alz_report.pdf
```

---

## 🧪 Dataset & Preprocessing

The project uses brain MRI images for three-class classification:

```text
Normal / Non-Demented
Mild Cognitive Impairment (MCI)
Alzheimer's / Dementia
```

Preprocessing includes:

* Image resizing
* Normalization
* Skull stripping
* Bias-field correction
* Data augmentation
* MRI volume preparation for 3D models

The dataset is **not included in this repository** due to size and distribution considerations.

---

## 🧠 Models

### 2D CNN

Processes individual MRI slices and extracts spatial features using convolutional layers.

### 3D CNN

Processes complete MRI volumes to capture three-dimensional spatial relationships.

### Hybrid 2D + 3D CNN

Extracts features from MRI slices using a 2D CNN and processes the resulting feature representation using 3D operations.

---

## 📊 Evaluation

Models are evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* Training/Validation Loss
* Grad-CAM

| Model              | Accuracy | F1-Score |
| ------------------ | -------: | -------: |
| 2D CNN             |        — |        — |
| 3D CNN             |        — |        — |
| Hybrid 2D + 3D CNN |        — |        — |

> Final values can be added after completing the experiments.

---

## 🛠️ Technologies

`Python` · `TensorFlow` · `Keras` · `NumPy` · `Pandas` · `OpenCV` · `Pydicom` · `Scikit-learn` · `Matplotlib` · `Google Colab`

---

## 📄 Project Report

Detailed methodology, implementation, and experimental analysis are available in:

**`Project_report_alz_report.pdf`**

---

## 🔮 Future Scope

* Larger and more diverse MRI datasets
* Transfer learning with advanced CNN architectures
* Improved preprocessing and augmentation
* Hyperparameter optimization
* External dataset validation
* Web-based research demonstration

---

## 👨‍💻 Author

**[Your Name]**

B.Tech — Electronics and Communication Engineering

**Areas:** Deep Learning · Computer Vision · Medical Imaging · Explainable AI

---

## ⚠️ Disclaimer

This project is intended for **academic and research purposes only**. Model predictions should not be used as a substitute for professional medical diagnosis or clinical decision-making.
