# Coin Detection Using Computer Vision

A MATLAB-based computer vision system for detecting, measuring, and classifying coins in digital images. The full pipeline integrates image calibration, geometric correction, circular object detection, feature extraction, and supervised classification.

---

## 🚀 Project Overview

This project implements a complete workflow for detecting and classifying coins into six predefined categories. It performs:

* **Image Calibration** (bias, dark, flat-field)
* **Geometric Calibration** (checkerboard-based scaling)
* **Circular Object Detection** (coin candidate detection)
* **Feature Extraction** (shape and intensity features)
* **Classification** (six-class coin identification)

---

## 📂 File Structure

```
├── estim_coins.m              % Main script for detection and classification
├── calibration_measurement.m  % Image calibration
├── circle_detection.m         % Circular object detection
├── norm_factor.m              % Real-world scaling
├── features_extractor.m       % Feature extraction
└── classifier.m               % Six-class coin classifier
```

> All helper functions must exist in the same directory for the pipeline to run.

---

## 🧠 How It Works

### 1️⃣ Image Preprocessing

* All input images are resized to a height of **520 px** for consistent processing.

### 2️⃣ Calibration

* Bias, dark, and flat-field frames correct imaging artifacts.
* Checkerboard detection enables spatial calibration and pixel-to-mm scaling.

### 3️⃣ Circular Object Detection

* Circular Hough Transform (or similar) identifies round regions.
* Filters remove non-coin detections.

### 4️⃣ Feature Extraction

Extracted features may include:

* Diameter
* Intensity statistics
* Circularity & eccentricity
* Texture descriptors

### 5️⃣ Classification

* Coins are assigned to **six categories**.
* Output is a **1×6** vector listing the count per class.

---

## ▶️ Usage

```matlab
% Basic call
coins = estim_coins(measurement, bias, dark, flat);

% Inputs:
%   measurement - Image containing coins
%   bias        - Bias calibration frame
%   dark        - Dark-field frame
%   flat        - Flat-field frame

% Output:
%   coins - 1x6 vector with counts for each coin class
```

---

## 📦 Requirements

* MATLAB
* Image Processing Toolbox
* Computer Vision Toolbox

---

## 📌 Applications

* Automated coin counting & sorting
* Currency recognition systems
* Archaeological artifact analysis
* Educational demos for computer vision

---

## 📝 Notes

This implementation assumes the presence of helper functions for calibration, detection, feature extraction, and classification.

If you want, I can add examples, images, diagrams, or installation instructions.
