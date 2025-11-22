# Handwritten Digit Recognition using CNN & Streamlit

A deep learning–based web application that recognizes handwritten digits (0–9) using a **Convolutional Neural Network (CNN)** trained on the **MNIST dataset**, and deployed using **Streamlit** with an interactive drawing canvas.

## Project Overview

This project demonstrates an end-to-end machine learning workflow:

* Data preprocessing using MNIST digits
* Building and training a CNN model using TensorFlow/Keras
* Evaluating accuracy, loss, precision, recall, and confusion matrix
* Deploying the trained model as a **Streamlit web app**
* Allowing users to **draw digits** on a canvas and receive instant predictions

The final model achieves **~99% accuracy** and performs reliably on real handwritten inputs.

---

## Features

### Deep Learning Model

* CNN with convolution, max-pooling, dropout, and dense layers
* Trained on 60,000 MNIST images
* Reaches ~99.2% test accuracy
* Uses data augmentation to prevent overfitting

### Streamlit Web App

* Interactive drawing canvas (streamlit-drawable-canvas)
* Real-time predictions with confidence percentage
* Option to upload custom digit images
* Clean, responsive UI

### Deployment

* Hosted locally via Streamlit
* Accessible on other devices using **ngrok**

---

## Technologies Used

| Category      | Tools                                |
| ------------- | ------------------------------------ |
| Programming   | Python                               |
| Deep Learning | TensorFlow, Keras                    |
| Data Science  | NumPy, Matplotlib, Seaborn           |
| Web App       | Streamlit, streamlit-drawable-canvas |
| Deployment    | pyngrok                              |

---

## Folder Structure (Recommended)

```
Handwritten-Digit-Recognition/
│
├── digit_app.py               # Streamlit web application
├── mnist_cnn_model.h5         # Trained CNN model
├── training_notebook.ipynb    # Model training code (Jupyter)
├── requirements.txt           # Dependencies
├── README.md                  # Project documentation
└── assets/                    # Images, screenshots (optional)
```

---

## Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/handwritten-digit-recognition.git
cd handwritten-digit-recognition
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Streamlit app

```bash
streamlit run digit_app.py
```

### 4. (Optional) Create public URL with ngrok

```bash
ngrok http 8501
```

---

## Model Architecture (Summary)

* **Conv2D (32 filters)** – ReLU
* **MaxPooling2D**
* **Conv2D (64 filters)** – ReLU
* **MaxPooling2D**
* **Dropout (0.25)**
* **Flatten**
* **Dense (128 units)** – ReLU
* **Dropout (0.5)**
* **Dense (10 units)** – Softmax

---

## Results

* **Test Accuracy:** ~99.2%
* **Precision/Recall/F1:** ~99% across all classes
* **Confusion Matrix:** Minimal misclassification (mostly between similar digits like 4 & 9)

Visualizations include:

* Accuracy vs. Epoch
* Loss vs. Epoch
* Confusion matrix
* Sample predictions

---

## Future Enhancements

* Expand from digits → handwritten characters (A–Z) using EMNIST
* Add real-time camera-based recognition
* Convert model to TensorFlow Lite for mobile apps
* Deploy as a cloud API (AWS / GCP / Azure)
* Add eraser + multi-digit recognition in UI
* Visualization using Grad-CAM for explainability

---

## References

* TensorFlow Documentation
* Keras API
* MNIST Dataset
* Streamlit Documentation
* Ngrok Documentation

---

Note: It might not work without your sole ngrok access id. Kindly change them before using.

Thank You.
