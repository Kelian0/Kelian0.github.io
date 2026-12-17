---
layout: project
title: "Logo Detection on Images using CNN Models"
permalink: /projects/doshisha-logo-detection/
period: "2025"
context: "Exchange Semester, Doshisha University"
description: "R-CNN-style Doshisha University logo detector combining OpenCV Selective Search region proposals, pretrained ResNet-18 512-D embeddings, and a linear SVM classifier."
importance: 4
category: "computer vision · cnn"
tags:
  - computer-vision
  - deep-learning
github_repos:
  - label: "doshisha-logo-detection"
    url: "https://github.com/Kelian0/doshisha-logo-detection"
---

## Overview

Developed as the final project for the *Advanced Pattern Recognition* course during my exchange semester at **Doshisha University** (Kyoto, Japan), this project implements a classic **R-CNN-style object detection pipeline** to localize the Doshisha University emblem in real-world photographs.

Rather than training an end-to-end detector from scratch — impractical with only a few dozen labeled logo instances — the pipeline pairs unsupervised region proposals with transfer learning from an ImageNet-pretrained CNN backbone and a lightweight linear classifier.

---

## Dataset

A custom image dataset was collected across campus scenes and standardized to a fixed width of **500 pixels** (`cv2.INTER_AREA`) to keep region proposal generation fast and consistent:

- **31 positive images** containing one or more Doshisha logos, from which **42 positive logo bounding boxes** were manually cropped.
- **16 negative images** containing no Doshisha logos, used to harvest background region proposals.
- **7 held-out test images** covering varied real-world contexts (apparel, campus posters, table stands, and book spines).

---

## Detection Pipeline

Implemented end-to-end in [`Final Report Kelian.ipynb`](https://github.com/Kelian0/doshisha-logo-detection/blob/main/Final%20Report%20Kelian.ipynb), the system follows three sequential stages:

1. **Region Proposal via Selective Search:**
   Uses OpenCV's `createSelectiveSearchSegmentation` (`switchToSelectiveSearchFast`) to hierarchically merge superpixels by color, texture, size, and shape. This produces roughly **~744 candidate regions** per test image and **43,182 negative region proposals** across the 16 negative training images.
2. **CNN Feature Extraction (`ResNet-18`):**
   Each candidate crop is resized (`Resize(256)` → `CenterCrop(224)`) and ImageNet-normalized, then passed through an ImageNet-pretrained **ResNet-18** (`torchvision.models.resnet18`) with its final classification layer removed to extract a **512-dimensional feature vector**.
3. **Binary Classification (`Linear SVM`):**
   A `scikit-learn` linear Support Vector Machine (`SVC(kernel="linear", C=1)`) is trained on the shuffled feature vectors of **42 positive crops** and **43,182 negative proposals** (an approximately **1,000:1 class imbalance**). At inference time, every Selective Search proposal in a test image is scored and positive detections are drawn onto the scene.

---

## Results & Error Analysis

<figure class="kp-figure">
  <img
    src="{{ '/assets/img/projects/doshisha-logo-detection-results.png' | relative_url }}"
    alt="Doshisha University logo detection bounding boxes across 7 test images"
    data-zoomable
    loading="lazy"
  >
  <figcaption>
    Predicted bounding boxes on all 7 held-out test images, showing successful logo localization across apparel, posters, signage, and embossed book spines.
  </figcaption>
</figure>

- **Strengths:** Despite having only 42 positive training examples and no backbone fine-tuning, the detector accurately locates the Doshisha emblem across all 7 test images, including low-contrast embossed covers and varied scales.
- **Observed limitations:** Occasional false positives occur on simple **geometric shapes**, **Kanji characters**, and **Roman letters**, reflecting the geometric simplicity of the three-triangle logo and the extreme positive/negative training imbalance.
- **Natural next steps:** Adding **Non-Maximum Suppression (NMS)** to collapse overlapping bounding boxes, applying **class weighting / hard negative mining** for the SVM, and fine-tuning the upper ResNet blocks with data augmentation.

---

## Repository

- Full notebook, README, and result figure: [`Kelian0/doshisha-logo-detection`](https://github.com/Kelian0/doshisha-logo-detection)
