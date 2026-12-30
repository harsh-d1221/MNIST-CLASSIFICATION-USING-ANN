# MNIST-CLASSIFICATION-USING-ANN

A simple neural network that recognises handwritten digits (0–9). Built for practice.

Dataset

MNIST, loaded through Keras: 60,000 training and 10,000 test images, each 28×28 grayscale. Pixel values are scaled to 0–1.

Model
Layer	Details
Input	28×28
Flatten	784 values
Dense	128 units, ReLU
Dense	10 units, softmax

Optimizer: Adam. Loss: sparse categorical cross-entropy.

Result

Validation accuracy: 97.78% (20% of the training data held out).

How to run
bash
pip install tensorflow matplotlib notebook
jupyter notebook

Open the notebook and run all cells.

Tested with Python 3.12, TensorFlow 2.16.2 and Keras 3.15.1.