MNIST Digit Classification with CNN & Custom Augmentation.
This project implements a Convolutional Neural Network (CNN) to classify handwritten digits from the famous MNIST dataset. 
Built using Keras and TensorFlow, this implementation features a custom image preprocessing pipeline that introduces rotation, translation, and noise to improve model robustness.
The goal of this project is to build a high-accuracy classifier for the MNIST dataset (grayscale images of digits 0-9). 
Unlike standard implementations, this project manually applies data augmentation techniques using the Python Imaging Library (PIL) and NumPy before feeding the data into the network.
Here is a comprehensive README.md file tailored specifically to the code and logic found in your MNIST_CNN.ipynb notebook.

MNIST Digit Classification with CNN & Custom Augmentation
This project implements a Convolutional Neural Network (CNN) to classify handwritten digits from the famous MNIST dataset. 
Built using Keras and TensorFlow, this implementation features a custom image preprocessing pipeline that introduces rotation, translation, and noise to improve model robustness.


The goal of this project is to build a high-accuracy classifier for the MNIST dataset (grayscale images of digits 0-9). 
Unlike standard implementations, this project manually applies data augmentation techniques using the Python Imaging Library (PIL) and NumPy before feeding the data into the network.

Key Features
Data Visualization: Analysis of class distribution and sample imagery.
Custom Data Augmentation: A manual preprocessing pipeline including:
Random Rotation (0° to 45°)
Random Translation (Offsetting image on a larger canvas)
Gaussian Noise Injection
Deep CNN Architecture: A multi-layer convolutional network with Dropout for regularization.
Performance Analysis: Confusion matrix generation and visualization of misclassified predictions.
