# Edge-AI Based Severity-Aware Semiconductor Defect Inspection

## Overview
This project presents a simulation-first, Edge-AI based framework for semiconductor defect inspection. A lightweight CNN is used to detect defects from inspection images, followed by a severity-aware decision layer to prioritize defects based on impact.

## Key Highlights
- Severity-aware defect inspection beyond binary classification
- Lightweight CNN optimized for edge deployment
- Simulation-based validation without proprietary fab hardware
- Scalable and fab-agnostic inspection workflow

## Technologies Used
- Python
- TensorFlow / PyTorch
- OpenCV
- Public wafer defect datasets (e.g., WM-811K)

## Project Status
- Architecture and methodology finalized  
- Simulation completed in Google Colab  
- Edge optimization planned

## Simulation code
```
import tensorflow as tf
import numpy as np
data_path = "/content/drive/MyDrive/EdgeAIProject/DataSet"

img_size = (128,128)
batch_size = 16

train_ds = tf.keras.preprocessing.image_dataset_from_directory(
    data_path,
    validation_split=0.2,
    subset="training",
    seed=123,
    image_size=img_size,
    batch_size=batch_size,
    color_mode="grayscale"
)

val_ds = tf.keras.preprocessing.image_dataset_from_directory(
    data_path,
    validation_split=0.2,
    subset="validation",
    seed=123,
    image_size=img_size,
    batch_size=batch_size,
    color_mode="grayscale"
)

class_names = train_ds.class_names
print("Classes:", class_names)
```
## Hackathon
IESA DeepTech Hackathon
