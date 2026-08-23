# CIFAR-10 Image Classification using CNN

## Overview

This project implements a Convolutional Neural Network (CNN) for image classification using the CIFAR-10 dataset. The model is built using PyTorch and trained to classify images into 10 different categories.

## Dataset

The project uses the CIFAR-10 dataset, which contains 60,000 color images belonging to 10 classes.

The dataset is divided into:
- 50,000 training images
- 10,000 test images

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn

## Project Workflow

1. Load the CIFAR-10 dataset
2. Apply image transformations and preprocessing
3. Create training and testing datasets
4. Build the CNN architecture
5. Train the CNN model
6. Evaluate the model on the test dataset
7. Analyze classification performance
8. Visualize results

## Project Structure

CIFAR10_CNN_PROJECT/
- CIFAR10_CNN_PROJ.ipynb
- requirements.txt
- README.md
- .gitignore
- data/ (not included in GitHub)

## How to Run

Install the required dependencies:

pip install -r requirements.txt

Then open:

CIFAR10_CNN_PROJ.ipynb

Run the notebook cells to train and evaluate the CNN model.

## Results

The model training process, evaluation metrics, and visualizations are available in the Jupyter notebook.

## Future Improvements

- Experiment with deeper CNN architectures
- Apply data augmentation
- Tune hyperparameters
- Use transfer learning with pretrained models
- Deploy the trained model as an image classification API
