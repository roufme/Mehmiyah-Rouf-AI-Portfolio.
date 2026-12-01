# Chihuahua or Muffin: CNN

## Problem
Classify Chihuahua and muffin images and compare CNN training configurations.

## Approach
A three-block convolutional network uses 128 × 128 images, augmentation, dropout, cross-entropy loss and Adam. The notebook also describes experiments with more epochs, a lower learning rate and a fourth convolution block.

## Saved results
The saved baseline log reports 96.67% validation accuracy (29 of 30), with a confusion matrix of `[[16, 1], [0, 13]]`. The notebook reports 100% validation accuracy for a 30-epoch experiment and 96.67% for each of two other experiments. **These experiment results need verification:** the experiment cell's saved output omits the epoch logs that its current training function prints, and the comparison table uses hard-coded numbers. [Saved plots](results/README.md).

## Key findings for review
Validation results can guide comparison, but repeated experiments on the same 30 images make the scores less reliable as estimates of performance on unseen data. A separate test set would help.

## Data and source
The dataset and workshop come from [patitimoner/workshop-chihuahua-vs-muffin](https://github.com/patitimoner/workshop-chihuahua-vs-muffin). The saved output counts 120 training and 30 validation images. The notebook clones the repository and loads its `data/train` and `data/validation` folders using `ImageFolder`; no dataset is included here.

## Tools and running
Python, PyTorch, Torchvision, NumPy, pandas, Matplotlib, tqdm and torchsummary. Open [the notebook](L05_CNN_Chihuahua_Muffin.ipynb) in Google Colab or Jupyter and run in order in a fresh runtime with internet access. The first cell clones the dataset repository and installs torchsummary. Install other missing packages if needed. A GPU can reduce training time. Re-execute and save the experiment outputs before relying on them.

## Reflection journal

[Read the original journal](L05_Reflection_Journal.pdf).
