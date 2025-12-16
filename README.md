# Neural Network From Scratch (NumPy)

This repository contains a **from-scratch implementation of a neural network** using only NumPy and basic Python utilities.  
The project focuses on understanding the **core building blocks of deep learning**, without relying on high-level frameworks such as TensorFlow or PyTorch.

The goal is to clearly demonstrate how neural networks work internally — from forward propagation to loss computation.

---

## 📌 Project Overview

This project implements a **multi-class neural network classifier** and evaluates it on a non-linearly separable **spiral dataset**.

Instead of using deep learning libraries, all components are implemented manually to gain a deeper understanding of:
- Matrix operations
- Activation functions
- Probability distributions
- Loss calculations
- Numerical stability issues

---

## 🧠 Architecture Implemented

The neural network follows this structure:

## ⚙️ Components Implemented From Scratch

### 1. Dense (Fully Connected) Layer
- Manual weight initialization
- Bias handling
- Forward propagation using matrix multiplication

### 2. Activation Functions
- **ReLU (Rectified Linear Unit)** for non-linearity
- **Softmax** for multi-class probability distribution
- Implemented using both raw Python and vectorized NumPy operations

### 3. Loss Function
- **Categorical Cross-Entropy**
- Supports both sparse labels and one-hot encoded targets
- Includes numerical stability techniques such as:
  - Output clipping
  - Max-value subtraction before exponentiation

### 4. Numerical Stability
Special care is taken to avoid:
- Exponential overflow
- Logarithm of zero
- Infinite loss values

---

## 📊 Dataset

- Dataset: **Spiral Dataset**
- Classes: 3
- Samples: 100 per class
- Purpose: Demonstrates why linear models fail and neural networks succeed on non-linear problems

---

## 📈 Results

- Successfully computes class probabilities using Softmax
- Produces stable loss values using categorical cross-entropy
- Clearly visualizes non-linear class separation in the input space

This implementation focuses on **forward pass correctness and conceptual clarity**, laying the groundwork for further extensions such as backpropagation and training loops.

---

## 📁 Files Included

- `Neural_Network_From_Scratch.ipynb`  
  Jupyter Notebook containing:
  - Dataset generation
  - Dense layer implementation
  - Activation functions
  - Loss calculation
  - Numerical stability handling
  - Visualization of data


