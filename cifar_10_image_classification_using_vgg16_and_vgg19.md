# Task: CIFAR-10 Image Classification Using VGG16 and VGG19

## Objective

Build and compare **VGG16** and **VGG19** on the **CIFAR-10** dataset. Analyze whether increasing the depth of a neural network leads to better performance and how it affects the number of parameters.

## Requirements

1. Load the CIFAR-10 dataset.
2. Preprocess the images:
   - Normalize pixel values.
   - Convert labels to categorical format.
3. Build and train a **VGG16** model.
4. Evaluate the model:
   - Training Accuracy
   - Validation Accuracy
   - Test Accuracy
   - Number of Parameters (Weights)
5. Build and train a **VGG19** model.
6. Evaluate the model:
   - Training Accuracy
   - Validation Accuracy
   - Test Accuracy
   - Number of Parameters (Weights)
7. Compare the results and answer the analysis questions.

## Expected Deliverables

### Data Preparation

- Load CIFAR-10
- Normalize images
- Encode labels

### Model Training

- VGG16
- VGG19

### Results Comparison

| Model | Number of Parameters | Training Accuracy | Validation Accuracy | Test Accuracy |
| --- | --- | --- | --- | --- |
| VGG16 | ? | ? | ? | ? |
| VGG19 | ? | ? | ? | ? |

### Visualizations

- Training vs Validation Accuracy
- Training vs Validation Loss

## Analysis Questions

1. Which model achieved the highest test accuracy?
2. How many additional parameters does VGG19 have compared to VGG16?
3. Did the deeper architecture improve performance significantly?
4. Which model showed more signs of overfitting?
5. Is the increase in computational cost justified by the performance gain?

## Goal

Determine whether the deeper **VGG19** architecture provides a meaningful improvement over **VGG16** on the CIFAR-10 dataset, while considering both **accuracy** and **model complexity (number of weights)**.
