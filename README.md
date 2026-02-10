# Neural Networks Basics – ANN / FNN from Scratch

This repository demonstrates the fundamentals of **Artificial Neural Networks (ANN)** and **Feedforward Neural Networks (FNN)** using Python.  
The focus is on understanding **how neural networks learn**, rather than treating them as black-box models.

---

## 📌 What This Project Covers

- Conceptual foundations of ANN and FNN
- Mathematical intuition behind forward propagation and backpropagation
- Implementation of a Feedforward Neural Network
- Binary classification use case
- Model evaluation using accuracy and confusion matrix

> ❌ Single Layer Perceptron is intentionally excluded.  
> ✔ Focus is on **multi-layer neural networks**.

---

## 🧠 Core Concepts Explained

### 1. Artificial Neural Network (ANN)

An ANN is a computational model inspired by the human brain.  
It consists of interconnected units called **neurons**, arranged in layers.

Each neuron performs:

---

### 2. Feedforward Neural Network (FNN)

A **Feedforward Neural Network** is a type of ANN where:

- Data flows **only forward**
- No loops or cycles
- Layers are strictly ordered

**Architecture:**

This is the most basic and widely used neural network architecture.

---

### 3. Hidden Layers & Non-Linearity

Hidden layers allow the network to learn **complex patterns**.

Without hidden layers:
- Model behaves like linear regression

With hidden layers + activation functions:
- Model can learn non-linear decision boundaries

---

### 4. Activation Functions

Activation functions introduce **non-linearity**.

Common choices:

- **ReLU**
Used in binary classification output layer

---

### 5. Forward Propagation

Forward propagation computes predictions:

1. Input is passed to first hidden layer
2. Weighted sum + bias is calculated
3. Activation function is applied
4. Output is passed to next layer
5. Final prediction is produced

---

### 6. Loss Function

The loss function measures **how wrong the model is**.

For binary classification:

Lower loss = better model.

---

### 7. Backpropagation

Backpropagation updates weights using gradients.

Steps:
1. Compute loss
2. Calculate gradients using chain rule
3. Update weights using gradient descent

This is how the network **learns from mistakes**.

---

### 8. Gradient Descent

Gradient Descent minimizes loss:


- Learning rate controls step size
- Too high → unstable
- Too low → slow learning

---

### 9. Training Process

Training consists of:
- Forward propagation
- Loss computation
- Backpropagation
- Weight updates

Repeated over many **epochs**.

---

### 10. Model Evaluation

Used metrics:
- Accuracy
- Confusion Matrix

These help understand model performance beyond just loss.

---

## 🛠 Tools & Libraries Used

- Python
- NumPy
- Pandas
- Scikit-learn
- TensorFlow / Keras
- Google Colab

---

## 📂 File Structure

---

## 🎯 Learning Outcomes

After completing this project, you will:
- Understand ANN and FNN from first principles
- Know how neural networks learn
- Be comfortable implementing and training neural networks
- Be ready to move toward CNNs and Deep Learning

---

## 🚀 Future Improvements

- Add multi-class classification
- Hyperparameter tuning
- Visualize learning curves
- Extend to CNNs and RNNs

---

## ✍️ Author

**Abdulla Basheer**  
ML Enthusiast | Physics Graduate with Data Science Minor  

