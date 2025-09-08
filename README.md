# 🧠 Alzheimer’s Disease Classification using Deep Learning

This project implements a **deep learning model** to classify **brain MRI scans** into four categories of Alzheimer’s disease progression using **UNet with EfficientNetB3 encoder**.

## 📂 Dataset
The dataset used is the [Alzheimer’s MRI Dataset](https://www.kaggle.com/datasets/ashrafulhossenakash/alzheimer-disease-dataset).
It contains MRI images categorized into four classes:
- **Non Demented**
- **Very Mild Demented**
- **Mild Demented**
- **Moderate Demented**

## ⚙️ Model Architecture
- **Backbone:** EfficientNetB3
- **Base:** UNet
- **Input Size:** 128×128×3
- **Output:** 4 softmax classes
- **Optimizer:** Adam (lr = 1e-4)
- **Loss:** Categorical Crossentropy
- **Metrics:** Accuracy

## 🚀 Training
- **Epochs:** 22  
- **Batch Size:** 32  
- **Framework:** TensorFlow + Keras  
- **Callbacks:** EarlyStopping, ReduceLROnPlateau, ModelCheckpoint  

## 📊 Results
- **Test Accuracy:** `99.45%`
- **Test Loss:** `0.0174`

### ✅ Confusion Matrix
The confusion matrix shows excellent performance across all classes:

- **Mild** and **Moderate Demented** → Almost perfectly classified  
- Minimal misclassifications between **Non Demented ↔ Very Mild Demented**  

