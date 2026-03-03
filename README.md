<div align="center">

# 🧠 Improving the Performance of a Neural Network

### A Deep Learning Practice Project

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![Keras](https://img.shields.io/badge/Keras-Deep%20Learning-D00000?style=for-the-badge&logo=keras&logoColor=white)](https://keras.io/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)](LICENSE)

<br/>

> *A hands-on exploration of key techniques used to tune, regularize, and optimize Artificial Neural Networks (ANNs) for better generalization and performance.*

<br/>

[📖 Overview](#-overview) • [✨ Techniques Covered](#-techniques-covered) • [📁 Project Structure](#-project-structure) • [🚀 Getting Started](#-getting-started) • [📊 Dataset](#-dataset) • [🔧 Requirements](#-requirements)

---

</div>

## 📖 Overview

This project is a structured deep-dive into the most impactful strategies for improving the performance of Artificial Neural Networks (ANNs). Rather than simply building a model and hoping for the best, this repository systematically explores **why** neural networks underperform and **how** to fix it — using proven deep learning optimization techniques.

Each notebook is self-contained and focuses on one specific improvement strategy, making this an ideal reference for students and practitioners learning deep learning fundamentals.

<br/>

## ✨ Techniques Covered

| # | Technique | Notebook | Description |
|---|-----------|----------|-------------|
| 1 | **Feature Scaling** | `feature-scaling.ipynb` | Normalize inputs to speed up convergence and stabilize training |
| 2 | **Regularization (L1/L2)** | `regularization DL .ipynb` | Penalize large weights to reduce overfitting |
| 3 | **Dropout** | `dropout-classification-example DL .ipynb` | Randomly deactivate neurons to prevent co-adaptation |
| 4 | **Early Stopping** | `early-stopping DL.ipynb` | Halt training when validation performance stops improving |

<br/>

## 📁 Project Structure

```
📦 Improving-the-Performance-of-a-Neural-Network-DL
│
├── 📓 feature-scaling.ipynb                      # StandardScaler / MinMaxScaler on ANN inputs
├── 📓 regularization DL .ipynb                   # L1 & L2 weight regularization techniques
├── 📓 dropout-classification-example DL .ipynb   # Dropout layers for overfitting prevention
├── 📓 early-stopping DL.ipynb                    # EarlyStopping callback in Keras
│
├── 📄 Social_Network_Ads.csv                     # Dataset used across experiments
└── 📄 README.md
```

<br/>

## 📊 Dataset

**Social Network Ads** — A classic binary classification dataset used to predict whether a user will purchase a product based on their demographic information.

| Feature | Type | Description |
|---------|------|-------------|
| `Age` | Numerical | Age of the user |
| `EstimatedSalary` | Numerical | Estimated annual salary |
| `Purchased` | Binary (0/1) | Target variable — purchase decision |

This simple yet effective dataset makes it easy to observe how each optimization technique affects model accuracy and generalization.

<br/>

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/sanzidd/Improving-the-Performance-of-a-Neural-Network-DL.git
cd Improving-the-Performance-of-a-Neural-Network-DL
```

### 2. Install Dependencies

```bash
pip install tensorflow keras scikit-learn pandas numpy matplotlib jupyter
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Then open any of the `.ipynb` notebooks and run cells sequentially. Each notebook is standalone and includes all necessary preprocessing steps.

<br/>

## 🔧 Requirements

```
Python        >= 3.8
TensorFlow    >= 2.0
Keras         (bundled with TensorFlow 2.x)
scikit-learn  >= 0.24
pandas        >= 1.2
numpy         >= 1.19
matplotlib    >= 3.3
jupyter       >= 1.0
```

<br/>

## 🧪 Key Concepts at a Glance

```
Underfitting ──────────────────────────────────────── Overfitting
     │                                                      │
     │   ← Add more layers / neurons                        │
     │                      Regularization →                │
     │                         Dropout →                    │
     │                     Early Stopping →                 │
     │                     Feature Scaling → (helps both)   │
```

- **Feature Scaling** ensures all input features contribute equally, preventing dominant features from skewing gradient descent.
- **Regularization** adds a penalty term to the loss function, discouraging overly complex models.
- **Dropout** forces the network to learn redundant representations, improving robustness.
- **Early Stopping** monitors validation loss and automatically saves the best-performing model checkpoint.

<br/>

## 📈 Workflow

```mermaid
graph LR
    A[Raw Data] --> B[Feature Scaling]
    B --> C[Build ANN]
    C --> D{Overfitting?}
    D -- Yes --> E[Apply Dropout / Regularization]
    D -- No --> F[Apply Early Stopping]
    E --> G[Evaluate Model]
    F --> G
    G --> H[Improved Accuracy ✅]
```

<br/>

## 🤝 Contributing

Contributions, improvements, and additional technique notebooks are welcome!

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-technique`
3. Commit your changes: `git commit -m "Add: your technique"`
4. Push and open a Pull Request

<br/>

## 📄 License

This project is licensed under the **MIT License** — feel free to use, modify, and distribute.

<br/>

<div align="center">

---

Made with ❤️ by [sanzidd](https://github.com/sanzidd)

*If you found this helpful, consider giving it a ⭐ — it means a lot!*

</div>
