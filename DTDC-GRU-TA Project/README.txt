 ## DTDC-GRU-TA: A Dilated CNN–GRU Temporal Attention Network for Spatiotemporal Human Activity Recognition

## Overview
This repository contains the implementation of a deep learning framework for **Human Activity Recognition (HAR)** from surveillance videos.

The proposed model, **Attention-HAR-Dilated**, integrates:
- Dilated TimeDistributed Convolutional Neural Networks
- ConvLSTM for spatiotemporal feature extraction
- GRU for temporal sequence modeling
- Temporal Attention mechanism for feature refinement

The model is evaluated on the **UCF101 dataset**, a widely used benchmark for video-based action recognition.

---

 Key Features
- Multi-scale dilated convolution for enhanced spatial feature extraction
- ConvLSTM for spatiotemporal learning
- GRU-based temporal modelling
- Temporal attention mechanism for important frame selection
- 5-Fold Stratified Cross-Validation
- Explainable AI using Grad-CAM
- Full evaluation: Confusion Matrix, ROC Curves, F1-score, AUC
- Misclassified sample analysis

---

## Dataset
The model is trained and tested on the publicly available UCF101 dataset:

🔗 http://crcv.ucf.edu/data/UCF101.php

Only selected action classes are used for experimental evaluation.

---

##  Model Architecture
The proposed architecture consists of:

1. **Frame-level feature extraction** using TimeDistributed CNN with dilated convolutions  
2. **Spatiotemporal modelling** using ConvLSTM  
3. **Temporal sequence learning** using GRU  
4. **Attention mechanism** to highlight important time steps  
5. **Fully connected layers** for final classification  

---
