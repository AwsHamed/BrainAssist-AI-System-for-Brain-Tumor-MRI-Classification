# Brain Tumor MRI Classification using Deep Learning

## Project Overview

This project presents an end-to-end Artificial Intelligence system for classifying brain MRI images into different tumor categories using Deep Learning techniques.

The project implements two different deep learning approaches:

1. **Convolutional Neural Network (CNN) from Scratch**
2. **Transfer Learning and Fine-Tuning using MobileNetV2**

To make the system practical, the project also includes:

* **FastAPI** for serving predictions through a REST API.
* **Streamlit** for an interactive web application.
* **Qwen2.5-3B-Instruct** to automatically generate a professional AI-assisted radiology report.

---

# Dataset

Dataset:

**Brain Tumor MRI Dataset**

Source:

https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset

The dataset contains four classes:

* Glioma
* Meningioma
* Pituitary
* No Tumor

---

# Project Structure

```text
brain_tumor_project/
│
├── data/
│   ├── Training/
│   └── Testing/
│
├── from_scratch.py
├── transfer_learning.py
├── app.py
├── streamlit_app.py
├── brain_tumor_cnn.h5
├── requirements.txt
├── README.md
└── saved_models/
```

---

# Technologies Used

* Python
* TensorFlow / Keras
* MobileNetV2
* NumPy
* Pandas
* Matplotlib
* Pillow (PIL)
* Transformers (Hugging Face)
* Qwen2.5-3B-Instruct
* FastAPI
* Streamlit

---

# Features

* Brain MRI classification.
* CNN model built completely from scratch.
* Transfer Learning using MobileNetV2.
* Fine-Tuning to improve classification accuracy.
* Data Augmentation.
* Early Stopping.
* Classification Report.
* Confusion Matrix.
* Automatic AI-generated radiology report.
* REST API using FastAPI.
* Interactive web interface using Streamlit.

---

# Model Training

## 1. CNN from Scratch

A custom Convolutional Neural Network was developed and trained directly on the MRI dataset.

Main layers include:

* Conv2D
* MaxPooling
* Dropout
* GlobalAveragePooling
* Dense Softmax Output

---

## 2. Transfer Learning

MobileNetV2 pre-trained on ImageNet was used as a feature extractor.

The workflow includes:

* Freeze pretrained layers.
* Train the classification head.
* Fine-Tune deeper layers.
* Evaluate the final model.

---

# Data Augmentation

The following augmentation techniques were applied:

* Random Rotation
* Random Zoom
* Random Translation

These augmentations improve the model's ability to generalize.

---

# AI Medical Report Generation

After predicting the tumor class, the application automatically generates a concise AI-assisted radiology report using the **Qwen2.5-3B-Instruct** Large Language Model.

The generated report:

* Mentions that the prediction is AI-assisted.
* Avoids inventing MRI findings.
* Avoids definitive diagnosis.
* Provides general clinical recommendations.
* Maintains a professional radiology reporting style.

---

# Running the Project

## Install dependencies

```bash
pip install -r requirements.txt
```

---

## Run FastAPI

```bash
uvicorn app:app --reload
```

Open:

```
http://127.0.0.1:8000/docs
```

---

## Run Streamlit

```bash
streamlit run streamlit_app.py
```

---

# API Endpoint

## POST /predict

Upload a brain MRI image.

### Response

```json
{
  "prediction": "glioma",
  "confidence": 0.97,
  "report": "AI-assisted medical report..."
}
```

---

# Model Evaluation

Evaluation metrics include:

* Test Accuracy
* Test Loss
* Classification Report
* Confusion Matrix

---

# Future Improvements

* Grad-CAM visualization.
* EfficientNetV2 implementation.
* Vision Transformer (ViT).
* Independent validation dataset.
* Model checkpointing.
* ROC curves for multiclass classification.
* Docker deployment.
* Cloud deployment (AWS, Azure, or GCP).

---

# Disclaimer

This application is intended for educational and research purposes only.

The generated predictions and reports are AI-assisted preliminary assessments and **must not** be used as a substitute for professional medical diagnosis or clinical decision-making. All results should be interpreted by qualified healthcare professionals in conjunction with clinical findings and additional diagnostic evaluations.

---

# Author

Aws Hamed

Artificial Intelligence Engineering Student

Brain Tumor MRI Classification Project
