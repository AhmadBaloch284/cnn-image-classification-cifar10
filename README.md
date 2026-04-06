# CNN Image Classification using CIFAR-10

This repository contains a Deep Learning project that implements a Convolutional Neural Network (CNN) to classify images from the CIFAR-10 dataset. The model is built using TensorFlow and Keras.

## Project Overview
The goal of this project is to accurately categorize 32x32 color images into one of ten classes:
* Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, Truck.

## Dataset
The **CIFAR-10** dataset consists of 60,000 images:
- **Training Set:** 50,000 images
- **Test Set:** 10,000 images
- **Classes:** 10 unique labels

## Model Architecture
The CNN model includes the following key components:
- **Convolutional Layers:** For feature extraction from images.
- **Pooling Layers:** To reduce spatial dimensions and computational load.
- **Dropout (0.4):** Implemented to prevent overfitting by randomly deactivating neurons during training.
- **Dense Layers:** Final fully connected layers for classification.
- **Softmax Activation:** Used in the output layer for multi-class probability.

##Performance
- **Accuracy:** Reached ~70% on validation data.
- **Optimization:** Used Adam optimizer and Sparse Categorical Crossentropy loss.
- **Stable Training:** Loss and accuracy graphs show smooth convergence, indicating a well-generalized model without significant overfitting.

## 📁 Files in this Repository
- `cnn_image_classification_.ipynb`: The complete Jupyter Notebook containing data preprocessing, model building, training, and evaluation.
- `requirements.txt`: List of necessary Python libraries.
