# Anomaly Detection in IoT using CNN and MobileNet with Fox Swarm Intelligence

> **Status:** Research Implementation (Accepted for Conference Presentation)  
> **Authors:** Vanshika, Arunima Jaiswal, Tanisha Kindo, Kirti Singh — *Department of Computer Science and Engineering, Indira Gandhi Delhi Technical University for Women (IGDTUW), Delhi*

---

## 📌 Overview

This repository contains the deep learning and swarm-intelligence implementation for detecting malware anomalies in Internet of Things (IoT) devices using image-based malware representations. We evaluate baseline **Convolutional Neural Networks (CNN)** and **MobileNet** architectures against hybrid models tuned with the **Fox Optimization Algorithm (FOA)**—**FOA-CNN** and **FOA-MobileNet**—achieving **96.18%** detection accuracy.

---

## 🧠 Methodology & Pipeline

1. **Dataset & Class Balancing:**
   - Evaluated on the public **IoT Malware (`IOT_Malware`)** image dataset containing **2,486 benign** and **14,700 malicious** samples.
   - Applied duplicate removal, RGB pixel-channel analysis, oversampling to address class imbalance, `StandardScaler` normalization, and an **80% / 20% train-test split**.
2. **Deep Learning Architectures:**
   - **Baseline CNN:** Multi-layer convolutional and pooling feature extractor with fully connected classification layers.
   - **MobileNet:** Lightweight architecture utilizing depthwise separable convolutions for resource-constrained IoT environments.
3. **Hyperparameter Optimization (`FOA`):**
   - Integrated the nature-inspired **Fox Optimization Algorithm (FOA)** to tune model hyperparameters and improve classification performance.

---

## 📊 Experimental Results

### Baseline Models (Without Optimization)

| Model | Accuracy | Precision | F1-Score | Recall |
| :--- | :---: | :---: | :---: | :---: |
| **CNN** | 93.33% | 87.87% | 93.54% | **100.00%** |
| **MobileNet** | 93.97% | 94.69% | 94.33% | 93.98% |

### Hybrid Swarm-Optimized Models (With Fox Optimization Algorithm)

| Model | Accuracy | Precision | F1-Score | Recall |
| :--- | :---: | :---: | :---: | :---: |
| **FOA-CNN** | 95.83% | 96.92% | 96.18% | 95.45% |
| **FOA-MobileNet** | **96.18%** | **98.81%** | **96.33%** | 93.98% |

---

## 📂 Dataset Setup

The raw image dataset is excluded from this repository due to file size. To run the notebooks locally:
1. Download the **IoT Malware** dataset from Kaggle: [://kaggle.com](https://www.://kaggle.com)
2. Extract the `Benign` and `Malware` image folders into the repository root directory (or update the dataset path in the first notebook cell).

---

## 🛠️ Tech Stack
- **Language:** Python 3.x
- **Deep Learning & Optimization:** TensorFlow / Keras, Fox Optimization Algorithm (FOA)
- **Data Processing & Visualization:** Scikit-learn, NumPy, Pandas, Matplotlib, Seaborn

