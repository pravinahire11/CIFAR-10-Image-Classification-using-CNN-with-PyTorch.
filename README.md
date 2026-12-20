# CIFAR-10 Image Classification using CNN (PyTorch)

## Project Overview

This project implements a Convolutional Neural Network (CNN) using **PyTorch** to classify images from the **CIFAR-10 dataset** into 10 object categories.

The model learns visual features through convolutional and max-pooling layers and uses fully connected layers to predict the image class.

## Dataset

The CIFAR-10 dataset contains 60,000 colour images of size 32 × 32 pixels, divided into 10 classes:

- Airplane
- Automobile
- Bird
- Cat
- Deer
- Dog
- Frog
- Horse
- Ship
- Truck

The dataset is loaded using `torchvision.datasets.CIFAR10`. It is downloaded automatically when the notebook is run for the first time.

- Training images: 50,000
- Test images: 10,000
- Number of classes: 10

## Model Architecture

The CNN consists of:

1. Three convolutional blocks:
   - Convolution layer
   - ReLU activation
   - Max pooling
2. Fully connected layers:
   - Hidden layer with 256 neurons and ReLU activation
   - Output layer with 10 neurons (one for each class)

## Tools and Technologies

- Python
- PyTorch
- Torchvision
- NumPy (PyTorch dependency / commonly used for data work)
- Jupyter Notebook

## Training Configuration

| Parameter | Setting |
|---|---|
| Optimizer | Adam |
| Loss function | Cross-Entropy Loss |
| Batch size | 64 |
| Epochs | 10 |
| Image normalization | Mean 0.5, standard deviation 0.5 per channel |

## Results

The model achieved **74.71% test accuracy** after 10 training epochs in the recorded notebook run.

Training loss decreased from approximately **0.756** in the first epoch to **0.113** in the tenth epoch.

> Results may vary slightly across runs depending on random initialization, data shuffling, and the computing environment.

## Project Structure

```text
CIFAR10_CNN_Image_Classification/
├── CNN_for_CIFAR10.ipynb   # Data loading, model building, training and evaluation
├── README.md               # Project documentation
├── requirements.txt        # Python dependencies
             
```


## Author

**Pravin Ahire**

- [LinkedIn](https://www.linkedin.com/in/pravin-ahire-50a87127a)
- [GitHub](https://github.com/pravinahire11)
