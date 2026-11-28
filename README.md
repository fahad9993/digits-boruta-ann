# Handwritten Digit Classification Using Boruta and an ANN

Machine Learning for Data Science assignment.

## Objective

Use Boruta to identify relevant pixel positions in the scikit-learn Digits
dataset, then train an artificial neural network to classify digits 0–9.

## How to run

Install the packages listed in requirements.txt and run
Digits_Boruta_ANN.ipynb from top to bottom.

## Results

On the fixed 80/20 split, Boruta retained 50 of 64 pixel positions.
The ANN correctly classified 351 of 360 test images (97.50% accuracy).
