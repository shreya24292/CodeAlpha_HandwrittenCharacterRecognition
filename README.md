#  Handwritten Character Recognition — CodeAlpha Internship

##  Overview
This project implements a **Convolutional Neural Network (CNN)** to recognize handwritten digits (0–9) using the **MNIST dataset**.

It is part of my **CodeAlpha Machine Learning Internship** and aims to demonstrate skills in deep learning, computer vision, and model evaluation.

---

##  Dataset
- **Name**: MNIST
- **Description**: A large database of handwritten digits used for training image processing systems
- **Size**: 60,000 training images, 10,000 test images
- **Image Shape**: 28x28 pixels, grayscale
- **Source**: Loaded directly from TensorFlow/Keras datasets

---

##  Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib & Seaborn
- Scikit-learn



##  Model Architecture
1. **Input Layer**: 28×28×1 grayscale image
2. **Conv2D Layer**: 32 filters, 3×3 kernel, ReLU activation
3. **MaxPooling2D**: 2×2 pool size
4. **Conv2D Layer**: 64 filters, 3×3 kernel, ReLU activation
5. **MaxPooling2D**
6. **Flatten Layer**
7. **Dense Layer**: 128 neurons, ReLU activation
8. **Dropout**: 30% to prevent overfitting
9. **Output Layer**: 10 neurons (softmax activation for multi-class classification)

---

##  Results
- **Test Accuracy**: ~99%
- **Evaluation Metrics**:
  - Classification Report (Precision, Recall, F1-score)
  - Confusion Matrix
- **Visualizations**:
  - Training vs Validation Accuracy
  - Training vs Validation Loss
  - Heatmap of Confusion Matrix

---

##  How to Run
1. **Install Dependencies**:
   ```bash
   pip install tensorflow numpy matplotlib seaborn scikit-learn
