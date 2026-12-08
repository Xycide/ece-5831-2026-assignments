# ece-55831-2026-assignments-A_02

Author: Errick Lisk
Class: ECE 55831
Date - 10/20/2026

This repo contains the files required for the assignments in ECE 55831 that are authored by Errick Lisk.

### A02 [Assignment 02]
The numpy-tutorials.ipynb is written in Python and is an executable format of the Python Numpy tutorials found on https://cs231n.github.io/python-numpy-tutorial/

* numpy-tutorials.ipynb

### A03 [Assignment 03]
Contains 3 files to create, test and display 5 logic gates (OR, AND, NAND, NOR, XOR) using numpy.

* logic_gate.py
* module3.py
* module3.ipynb

### A04 [Assignment 04]
Implements and tests a Multilayer Perceptron with Sigmoid and ReLU activation functions, demonstrating forward propagation using random and manual weights and biases.

* multilayer_perceptron.py
* module4.py
* module4.ipynb

### A05 [Assignment 05]
Contains two problems which use trained neural networks to recognize hand gestures and handwritten digits.

* P_01/rock-paper-scissors.ipynb - Loads a model trained using Teachable Machine and tests Rock, Paper, and Scissors images, displaying the predicted classes and confidence scores
* P_01/model - Contains the trained gesture recognition model and class labels
* P_01/images - Contains the three gesture test images
* P_02/mnist.ipynb - Implements the Mnist class, trains and evaluates a neural network on MNIST, saves and reloads the model, and tests 50 handwritten digit images
* P_02/mnist_model - Contains the saved MNIST model
* P_02/images - Contains five handwritten images for each digit from 0 through 9


### A06 [Assignment 06]
Implements a TwoLayerNet trained with numerical gradients on the Iris and MNIST datasets. The saved notebook shows training, model loading, and test results: 96.67% accuracy on Iris and 87.86% on MNIST.

* module6.ipynb - Implements, trains, saves, reloads, and tests both networks
* lisk_iris_nn_model.pkl - Trained Iris model
* lisk_mnist_nn_model.pkl - Trained MNIST model
* data/iris/iris.data - Iris dataset
* data/mnist.npz - MNIST dataset

### A07 [Assignment 07]
Implements and tests `TwoLayerNetBackprop` and compares its accuracy with Keras on MNIST.

* module7.ipynb - Training, testing, and results for both models

### [A08 Assignment 08](A_08/README.md)
Trains and evaluates a two-layer Keras network on MNIST and a CNN on cat and dog images.

* A_08/Two_layer_net.ipynb - MNIST training, test metrics, and sample predictions
* A_08/CNN_cat_dog.ipynb - Dataset preparation, CNN training, evaluation, and sample predictions

### [A09 Assignment 09](A_09/README.md)

Compares two cat and dog classifiers on a limited dataset and tests word encoding and decoding.

* [A_09/Module_9_1.ipynb](A_09/Module_9_1.ipynb) - Displays augmented images and compares a CNN trained from scratch with pretrained MobileNetV2.
* [A_09/Module_9_2.ipynb](A_09/Module_9_2.ipynb) - Builds a vocabulary and tests how `TextProcess` converts words to IDs and back.

### [A10 Assignment 10](A_10/README.md)

Trains and tests neural networks for movie review classification and housing price regression.

* [A_10/imdb.ipynb](A_10/imdb.ipynb) - Classifies IMDB reviews as positive or negative and discusses sample predictions.
* [A_10/boston_housing.ipynb](A_10/boston_housing.ipynb) - Compares predicted and actual median home values on the Boston Housing test set.

### [Final Project - Tetris Neural Network](Final%20Project/README.md)
Implements endless single-player Marathon and a NumPy neural network trained on the falling-piece game. Includes random and heuristic baselines and the November 20 preliminary results.

* Final Project/src - Game, agents, training, evaluation, and plotting code
* Final Project/notebooks/final_project.ipynb - Earlier placement-only prototype experiment
* Final Project/docs/progress_update.md - Progress update and initial evaluation
