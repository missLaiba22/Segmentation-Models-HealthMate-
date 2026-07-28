# Medical Image Segmentation Models - HealthMate

This repository contains the deep learning segmentation notebooks developed during my **Final Year Project (FYP), HealthMate**.

HealthMate is an AI-powered healthcare project that utilizes deep learning models for automated medical image analysis. The notebooks in this repository focus on training and evaluating semantic segmentation models for different medical imaging datasets.

---

## Project Overview

The repository includes complete Jupyter notebooks covering:

- Data preprocessing
- Data augmentation
- Model training
- Model evaluation
- Performance metrics
- Medical image segmentation

Each notebook is dedicated to a different medical imaging task.

---

## Segmentation Models

### 🩺 1. Pancreas CT Scan Segmentation

**Dataset**

- NIH Pancreas CT Dataset
- 82 portal venous phase CT scans
- 53 male and 37 female patients
- Converted into 2D slices
- Image resolution: **512 × 512**
- Dataset size: **1.85 GB**

**Model**

- Encoder: EfficientNet-B0
- Decoder: U-Net

**Loss Function**

- Binary Cross Entropy (BCE)
- Focal Tversky Loss

**Performance**

| Metric | Value |
|--------|------:|
| Dice Coefficient | **83%** |
| Accuracy | **99.8%** |

---

### 🩺 2. Kidney Tumor CT Scan Segmentation

**Dataset**

- 300 kidney cancer patients
- 210 patients used for training
- 90 patients used for testing

**Model**

- ResUNet
- Residual connections to reduce vanishing gradients

**Performance**

| Metric | Value |
|--------|------:|
| Dice Coefficient | **0.89** |

---

### 🩺 3. Liver CT Scan Segmentation

**Dataset**

- 130 CT scans

> Liver cancer is the fifth most common cancer in men and the ninth most common in women.

**Model**

- ResNet-50 based segmentation network

**Performance**

| Metric | Value |
|--------|------:|
| Foreground Accuracy | **96%** |

---

### 🩺 4. Breast Ultrasound Segmentation

**Dataset**

- 600 female patients
- 780 ultrasound images

**Classes**

- Normal
- Benign
- Malignant

**Performance**

| Metric | Value |
|--------|------:|
| Mean IoU | **84.03%** |

---

### 🩺 5. Brain Tumor MRI Segmentation

**Dataset**

Glioma MRI scans using four imaging modalities:

- Native (T1)
- T1ce
- T2-weighted
- FLAIR

**Performance**

| Metric | Value |
|--------|------:|
| Mean IoU | **84.26%** |
| Dice Coefficient | **70%** |

---

## Repository Structure

```
.
├── brain-tumor-mri-segmentation.ipynb
├── breast-ultrasound-unet.ipynb
├── kidney-segmentation.ipynb
├── liver-segmentation-resnet-50.ipynb
└── pancreas-segmentation.ipynb
```

---

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- OpenCV
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## Project Purpose

These notebooks were developed as part of the **HealthMate Final Year Project**, with the objective of exploring deep learning approaches for automated medical image segmentation across multiple clinical applications.

---

## License

This repository is intended for educational and research purposes.