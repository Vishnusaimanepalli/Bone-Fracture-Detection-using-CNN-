# Bone Fracture Detection using CNN

This project implements a **Convolutional Neural Network (CNN)** to automatically detect bone fractures from X-ray images. The model classifies X-ray images into two categories: **fractured** and **non-fractured**.

## Overview

Bone fracture diagnosis is traditionally performed by radiologists through manual analysis of X-ray images. This process can be time-consuming and prone to human error, especially when fractures are subtle.

This project explores the use of **deep learning** to assist in fracture detection by training a CNN model on labeled X-ray images.

## Technologies Used

- Python  
- TensorFlow  
- Keras  
- NumPy  
- Matplotlib  
- Google Colab  

## Dataset

The model was trained on an X-ray dataset obtained from **Kaggle** containing approximately **2000 labeled images** of fractured and non-fractured bones.

### Preprocessing Steps

- Image resizing to **224 × 224 pixels**
- Pixel normalization
- Data augmentation (rotation, flipping, zoom)

These steps help improve model generalization and prevent overfitting.

## Model Architecture

The system uses a custom **Convolutional Neural Network** architecture consisting of:

- Convolutional layers
- ReLU activation functions
- Max pooling layers
- Fully connected layers
- Sigmoid output layer for binary classification

The model learns spatial patterns from X-ray images to detect fracture characteristics.

## Training Configuration

- Optimizer: **Adam**
- Loss Function: **Binary Cross Entropy**
- Batch Size: **32**
- Epochs: **20**
- Training Environment: **Google Colab GPU**

## Performance

The trained model achieved the following results:

- **Accuracy:** 95.6%
- **Precision:** 0.93
- **Recall:** 0.98
- **F1 Score:** 0.96

The high recall value indicates strong performance in detecting fracture images.

