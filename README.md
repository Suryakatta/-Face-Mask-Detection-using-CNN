# Face Mask Detection using CNN

A Deep Learning project that detects whether a person is wearing a face mask or not using Convolutional Neural Networks (CNN) and TensorFlow/Keras.

## Project Overview

This project uses a CNN model trained on face mask image data to classify images into two categories:

* With Mask
* Without Mask

The model was trained using TensorFlow and Keras with Data Augmentation techniques to improve accuracy and generalization.

---

## Features

* Face Mask Detection using CNN
* Image Classification with Deep Learning
* Data Augmentation
* TensorFlow & Keras Implementation
* Trained on Kaggle Face Mask Dataset
* Achieved ~94% Test Accuracy

---

## Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Matplotlib
* PIL
* Scikit-learn

---

## Dataset

Dataset used from Kaggle:

Face Mask Dataset by omkargurav

---

## Model Architecture

The CNN model contains:

* Conv2D Layers
* MaxPooling2D Layers
* Flatten Layer
* Dense Layers
* Dropout Layer
* Softmax Activation

---

## Training Details

* Image Size: 128x128
* Epochs: 10
* Batch Size: 32
* Optimizer: Adam
* Loss Function: Sparse Categorical Crossentropy

---

## Results

* Training Accuracy: ~97%
* Test Accuracy: ~94%

---

## Data Augmentation Techniques

* Rotation
* Zoom
* Width Shift
* Height Shift
* Horizontal Flip

---

## Project Structure

```text
Face-Mask-Detection/
│
├── dataset/
├── models/
│   └── face_mask_detector.h5
│
├── notebooks/
│   └── face_mask_detection.ipynb
│
├── images/
├── predict.py
├── requirements.txt
└── README.md
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Face-Mask-Detection.git
```

Install required libraries:

```bash
pip install -r requirements.txt
```

---

## Run the Project

```bash
python predict.py
```

---

## Future Improvements

* Real-time Webcam Detection
* Streamlit Web App
* Transfer Learning using MobileNetV2
* Better Accuracy with Larger Dataset

---

## Author

Surya Teja

Computer Science Student | AI & Deep Learning Enthusiast
