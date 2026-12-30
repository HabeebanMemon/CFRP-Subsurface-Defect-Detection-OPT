# Machine Learning-Based Subsurface Defect Detection in CFRP Using Optical Pulse Thermography

### An AI-Based Non-Destructive Testing Framework for CFRP Composite Inspection

## 📖 Project Overview

This project focuses on the detection and segmentation of subsurface defects in Carbon Fiber Reinforced Polymer (CFRP) composites using Optical Pulse Thermography (OPT) and machine learning techniques.

CFRP composites are widely used in aerospace, automotive, and other engineering applications because of their high strength-to-weight ratio and lightweight properties. However, internal defects such as delaminations, voids, and inclusions can affect their structural integrity and reliability.

Optical Pulse Thermography is a non-destructive testing (NDT) technique that uses thermal responses to identify hidden defects without damaging the inspected material.

This research presents a machine learning and deep learning-based approach to improve automated subsurface defect inspection through thermal image preprocessing, feature extraction, object detection, and semantic segmentation.

## 🎯 Research Objectives

- Develop an automated framework for subsurface defect detection in CFRP composites.
- Analyze thermal responses obtained through Optical Pulse Thermography.
- Apply image processing techniques to enhance thermal image representations.
- Investigate deep learning models for defect localization and segmentation.
- Evaluate model performance for reliable defect identification.

## 🏗️ Proposed Methodology

The overall workflow consists of the following stages:

1. **Thermal Data Acquisition:** Collection of thermal image sequences from CFRP composite specimens using Optical Pulse Thermography.
2. **Data Preprocessing:** Preparation and processing of thermal image sequences for deep learning.
3. **Feature Representation:** Extraction of informative thermal patterns using techniques such as Principal Component Analysis (PCA) and other thermal signal processing methods.
4. **Dataset Preparation:** Generation of image representations, annotations, and segmentation masks.
5. **Defect Detection:** Application of object detection models to localize subsurface defects.
6. **Defect Segmentation:** Pixel-level identification of defect regions using semantic segmentation architectures.
7. **Model Evaluation:** Assessment of model performance using standard evaluation metrics.

## 🔬 Image Processing and Feature Extraction

Thermal image processing plays an important role in identifying subsurface defects.

The project explores different thermal image representations, including:

- Raw Thermal Images
- Principal Component Analysis (PCA)
- Thermographic Signal Reconstruction (TSR)

These representations help capture thermal variations and defect-related patterns that may not be easily distinguishable in individual raw thermal frames.

A multi-channel image representation is also investigated by combining different thermal feature representations.

## 🤖 Deep Learning Models

### 1. Object Detection

Object detection models are investigated to identify and localize subsurface defects in thermal images.

- YOLO-based object detection architectures

### 2. Semantic Segmentation

Semantic segmentation models are used to identify defect regions at the pixel level.

The architectures explored in this research include:

- U-Net with ResNet50 encoder
- DeepLabV3+
- Feature Pyramid Network (FPN)
- U-Net 3+

These architectures are investigated for their ability to capture defect boundaries and spatial features in thermal images.

## 📦 Datasets

The research utilizes publicly available CFRP thermography datasets.

### Erazo-Aux Dataset

The dataset contains pulsed thermography measurements of CFRP composite specimens with artificial subsurface defects.

### Ahmed Dataset

This dataset includes thermographic measurements of CFRP specimens with different defect configurations, including flat and elbow-shaped samples.

The datasets provide thermal information for investigating defect detection and segmentation under different specimen configurations.

## 📊 Evaluation Metrics

The performance of detection and segmentation models is assessed using standard evaluation metrics.

| Metric | Purpose |
|---|---|
| Precision | Measures the correctness of positive predictions |
| Recall | Measures the ability to identify actual defects |
| F1-Score | Provides a balance between precision and recall |
| Accuracy | Measures overall prediction correctness |
| Intersection over Union (IoU) | Evaluates overlap between predicted and ground-truth regions |
| Dice Coefficient | Measures segmentation similarity |

## 🛠️ Technologies Used

- Python
- PyTorch
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Ultralytics YOLO
- Image Processing
- Deep Learning
- Computer Vision

## 📁 Repository Structure

```text
CFRP-OPT-Defect-Detection/
│
├── notebooks/
│   ├── preprocessing/
│   ├── object_detection/
│   └── segmentation/
│
├── datasets/
│
├── results/
│
├── thesis/
│
└── README.md
```

*The directory structure may vary according to the uploaded project files.*

## 🌍 Applications

The proposed research has potential applications in:

- Aerospace composite inspection
- Structural health monitoring
- Non-destructive testing and evaluation
- Industrial quality control
- Automated defect inspection of composite materials

## 📚 Research Contribution

This research investigates the integration of Optical Pulse Thermography with machine learning and deep learning techniques for automated subsurface defect inspection in CFRP composites.

By combining thermal image processing, feature representation, object detection, and semantic segmentation, the project aims to support more efficient and reliable non-destructive inspection of composite materials.

## 👩‍💻 Author

**Habeeban Memon**

B.E. Computer Systems Engineering

Research Areas:
- Machine Learning
- Deep Learning
- Computer Vision
- Image Processing
- Non-Destructive Testing (NDT)
- Thermal Imaging

---

**Project:** Machine Learning-Based Subsurface Defect Detection in CFRP Using Optical Pulse Thermography

**Domain:** Artificial Intelligence | Computer Vision | Non-Destructive Testing
