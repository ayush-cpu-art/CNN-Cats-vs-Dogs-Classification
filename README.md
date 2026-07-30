# 🐱🐶 CNN Cats vs Dogs Image Classification

A deep learning project that classifies images of cats and dogs using a Convolutional Neural Network (CNN) built with TensorFlow and Keras.

---

## 📌 Objective

The objective of this project is to build a Convolutional Neural Network (CNN) capable of accurately classifying images into two categories: **Cat** and **Dog**. The project demonstrates the complete deep learning workflow, including data preprocessing, model development, training, evaluation, and performance visualization.

---

## 📂 Dataset

**Cats vs Dogs Dataset**

https://www.kaggle.com/datasets/bhavikjikadara/dog-and-cat-classification-dataset

---

## 🛠 Libraries Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📁 Project Structure

```text
CNN-Cats-vs-Dogs-Classification/
│
├── data/
├── models/
│   └── cnn_model.keras
│
├── notebooks/
│   └── Assignment-9.ipynb
│
├── outputs/
│   ├── sample_images.png
│   ├── preprocessed_images.png
│   ├── accuracy_curve.png
│   ├── loss_curve.png
│   ├── confusion_matrix.png
│   └── classification_report.txt
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

## 🔍 Methodology

1. Load the Cats vs Dogs dataset.
2. Explore the dataset structure and visualize sample images.
3. Resize images to **128 × 128** pixels.
4. Normalize pixel values to **0–1**.
5. Create TensorFlow data generators.
6. Build a Convolutional Neural Network.
7. Train the model using the Adam optimizer.
8. Evaluate the model using multiple performance metrics.
9. Visualize the training history and confusion matrix.

---

## 🧠 CNN Architecture

```
Input (128×128×3)

↓

Conv2D (32 filters, ReLU)

↓

MaxPooling2D

↓

Conv2D (64 filters, ReLU)

↓

MaxPooling2D

↓

Conv2D (128 filters, ReLU)

↓

MaxPooling2D

↓

Flatten

↓

Dense (128, ReLU)

↓

Dense (1, Sigmoid)
```

---

## 📊 Results

The trained CNN achieved strong performance in classifying cat and dog images. Model performance was evaluated using:

- Test Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Accuracy vs Epoch Graph
- Loss vs Epoch Graph

---

## 📈 Outputs

The `outputs/` directory contains:

- Sample Images
- Preprocessed Images
- Accuracy Curve
- Loss Curve
- Confusion Matrix
- Classification Report

---

## 🎯 Conclusion

The CNN successfully learned important visual features from the images and produced accurate predictions for binary image classification. Convolution and pooling layers effectively extracted spatial features while reducing computational complexity. Compared to a traditional Artificial Neural Network (ANN), CNNs provide significantly better performance for image-related tasks by preserving spatial information. However, CNNs require larger datasets and higher computational resources for effective training.

---

## 👨‍💻 Author

**Ayush Dev**

B.Tech CSE (AI & ML)