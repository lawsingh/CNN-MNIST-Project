**CNN for Handwritten Digit Classification (MNIST)**



This project implements a Convolutional Neural Network (CNN) using TensorFlow/Keras to classify handwritten digits from the MNIST dataset.



&#x20;**Project Overview**



The goal of this project is to build a deep learning model that can accurately recognize digits (0–9) from grayscale images. The model is trained on the MNIST dataset and achieves high accuracy.



**Project Structure**

CNN-MNIST-Project/

│── cnn\_model.py        # Main CNN model code

│── requirements.txt   # Dependencies

│── README.md          # Project documentation



**Technologies Used**



TensorFlow / Keras

NumPy

Python



**Dataset**

MNIST Handwritten Digits Dataset

60,000 training images

10,000 testing images

Image size: 28×28 pixels (grayscale)



**Model Architecture**



Conv2D (32 filters, 3×3, ReLU)

MaxPooling2D (2×2)

Conv2D (64 filters, 3×3, ReLU)

MaxPooling2D (2×2)

Flatten Layer

Dense Layer (64 neurons, ReLU)

Output Layer (10 neurons, Softmax)



&#x20;**How to Run the Project**

1\. Clone Repository

git clone https://github.com/your-username/CNN-MNIST-Project.git

cd CNN-MNIST-Project

2\. Install Dependencies

pip install -r requirements.txt

3\. Run the Model

python cnn\_model.py



**Results**



Training Accuracy: \~98%

Test Accuracy: \~98%



&#x20;**Key Features**

Simple and easy-to-understand CNN implementation

Beginner-friendly deep learning project

Suitable for academic and portfolio use

**Future Improvements**

Add visualization (accuracy/loss graphs)

Implement confusion matrix

Extend to custom image datasets



**Author**



Dr. Law Kumar Singh



