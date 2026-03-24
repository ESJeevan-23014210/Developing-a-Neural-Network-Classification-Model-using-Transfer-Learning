# Developing-a-Neural-Network-Classification-Model-using-Transfer-Learning

## AIM
To develop an image classification model using transfer learning with VGG19 architecture for the given dataset.

## Problem Statement
To classify images into two classes (Binary Classification) using a pre-trained deep learning model and evaluate its performance using metrics like accuracy, confusion matrix, and classification report.

## Neural Network Model
The model used is VGG19 (Pretrained on ImageNet)
Architecture:
- Convolution layers (feature extraction)
- Fully connected layers (classification)
- Final layer modified for binary classification

## DESIGN STEPS
### STEP 1: 
- Data Preprocessing
- Resize images to 224×224
- Convert images to tensor
### STEP 2: 
- Load Dataset
- Load dataset using ImageFolder
- Create training and testing loaders
### STEP 3: 
- Load Pretrained Model
- Load VGG19 model with pretrained weights
- Move model to GPU if available
### STEP 4: 
- Modify Model
- Replace final layer with: nn.Linear(in_features, 1)
### STEP 5: 
- Define Loss and Optimizer
- Loss function: BCEWithLogitsLoss()
- Optimizer: Adam
### STEP 6: 
- Train and Evaluate Model
- Train model for multiple epochs
- Compute validation loss
- Evaluate using: Accuracy, Confusion Matrix and Classification Report

## RESULT
The image classification model using VGG19 and transfer learning was successfully implemented.
The model was able to classify images correctly with good accuracy and performance on the test dataset.
