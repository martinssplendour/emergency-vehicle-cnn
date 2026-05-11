# Emergency Vehicle CNN

A computer vision project that trains a convolutional neural network to classify images as emergency vehicles or non-emergency vehicles.

## Overview

This project uses TensorFlow/Keras image classification techniques to identify emergency vehicles such as ambulances, police cars, and other response vehicles. It is intended as a portfolio project for applied deep learning and image classification.

## What It Demonstrates

- Image dataset loading and preprocessing
- Data augmentation with Keras `ImageDataGenerator`
- CNN model design with convolution, pooling, dropout, and dense layers
- Binary classification with TensorFlow/Keras
- Model evaluation with accuracy, confusion matrix, and classification report
- Emergency vs non-emergency vehicle recognition workflow

## Project Structure

```text
notebooks/
  emergency_vehicle_cnn.ipynb
data/
  README.md
requirements.txt
README.md
```

## Dataset

The original training and test image datasets are not included in this repository because of size and distribution limits. See [data/README.md](data/README.md) for the expected folder structure.

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

## Run

Open the notebook:

```bash
jupyter notebook notebooks/emergency_vehicle_cnn.ipynb
```

## Notes

This is a learning and portfolio project. For production emergency-vehicle detection, the model would need a larger labeled dataset, validation across lighting/weather/camera conditions, model versioning, and deployment testing.
