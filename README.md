# MNIST Handwritten Digit Classification using ANN & CNN

## Overview
This project focuses on handwritten digit recognition using Deep Learning. The MNIST dataset is used to train and evaluate three different models: Perceptron, Artificial Neural Network (ANN), and Convolutional Neural Network (CNN).

The main objective is to understand how different neural network architectures perform on image classification tasks and compare their results.

## Models Implemented

- **Perceptron:** Basic baseline classification model.
- **ANN:** Fully connected neural network using Dense layers.
- **CNN:** Convolutional Neural Network using convolution and pooling layers for image feature extraction.

## Technologies & Libraries

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Dataset

MNIST Handwritten Digits Dataset.

- 28 × 28 grayscale images
- 10 classes (digits 0–9)
- 60,000 training images
- 10,000 testing images

## Model Performance

| Model | Test Accuracy |
|---|---:|
| Perceptron | 92.01% |
| ANN | 97.81% |
| CNN | **99.29%** |

## CNN Architecture

- Conv2D (32 filters, 3×3 kernel)
- MaxPooling2D (2×2)
- Conv2D (64 filters, 3×3 kernel)
- MaxPooling2D (2×2)
- Flatten
- Dense (128 neurons, ReLU)
- Dropout (0.5)
- Output Dense (10 neurons, Softmax)

## Key Concepts Learned

- Image preprocessing and normalization
- Reshaping image data
- One-hot encoding
- Artificial Neural Networks
- Convolutional layers
- Kernel size and feature extraction
- Max Pooling
- Flattening
- Dropout and overfitting prevention
- Model training and evaluation
- Comparing neural network performance

## Project Structure

```text
MNIST-Handwritten-Digit-Classification/
│
├── cnn.ipynb
├── mnist_train.csv
├── mnist_test.csv
└── README.md
```

## Learning Outcome

Built as a hands-on learning project during my Deep Learning journey to understand CNN architecture, image classification, and the performance differences between traditional neural networks and convolutional neural networks.

**Best Result: 99.29% test accuracy using CNN.**
