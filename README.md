# Brain Tumor Segmentation and Classification

A deep learning project that performs pixel-level brain tumor segmentation on MRI scans using an Attention U-Net architecture, combined with binary tumor classification.

## Overview

MRI-based brain tumor detection is a critical step in diagnosis. This project trains a segmentation model that produces pixel-level tumor masks from MRI images, along with a classifier that determines whether a tumor is present.

## Model Architecture

**Attention U-Net** — an encoder-decoder convolutional network with attention gates that allow the model to focus on tumor regions and suppress irrelevant background activations. This improves segmentation accuracy compared to standard U-Net, especially for small or irregularly shaped tumors.

Key components:
- Encoder path with max-pooling for spatial downsampling
- Bottleneck with dropout regularization
- Decoder path with transposed convolutions and skip connections
- Attention gates on each skip connection

## Dataset

**BRISC2025 Brain MRI Dataset** (sourced from Kaggle)
- Brain MRI images with corresponding binary tumor masks
- Preprocessed to consistent dimensions with normalization

## Training Details

| Parameter | Value |
|-----------|-------|
| Loss function | Dice Loss |
| Optimizer | Adam |
| Input size | 128×128 |
| Framework | TensorFlow / Keras |

Dice Loss is used instead of binary cross-entropy because it directly optimizes the overlap between prediction and ground truth mask, which is critical for imbalanced segmentation tasks where the tumor region is much smaller than the background.

## Tech Stack

- Python, TensorFlow, Keras
- NumPy, OpenCV (image preprocessing)
- Matplotlib (visualization)
- Kaggle Notebooks

## Usage

Open `brain_tumor_segmentation.ipynb` in Jupyter Notebook, Google Colab, or Kaggle.

Install dependencies:
```bash
pip install tensorflow numpy opencv-python matplotlib scikit-learn
```

## Course

CSE428 — Image Processing, BRACU
