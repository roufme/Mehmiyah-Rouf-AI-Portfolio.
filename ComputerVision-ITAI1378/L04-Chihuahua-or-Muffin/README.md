# Chihuahua or Muffin: Fully Connected Network

## Problem
Classify a small image as a Chihuahua or a muffin.

## Approach
Resize images to 224 × 224, normalize them, flatten the pixels, and train a fully connected PyTorch network for three epochs with SGD. This notebook does not implement a CNN or transfer learning.

## Saved results
The saved training log reports validation accuracy of 80.00%, 86.67%, and 90.00% over three epochs on 30 validation images. The notebook reports 120 training images. These saved values require verification because some outputs do not match the current code. The sample and prediction plots have no embedded images. See [results](results/README.md).

## Key findings for review
The saved validation score rises across the three epochs, but a small validation set does not establish performance on new data. The model applies softmax before `CrossEntropyLoss`, which expects logits; review before retraining.

## Data and source
The images and original workshop are from [patitimoner/workshop-chihuahua-vs-muffin](https://github.com/patitimoner/workshop-chihuahua-vs-muffin). The notebook clones this repository and reads `data/train` and `data/validation` using Torchvision `ImageFolder`. No dataset is included here.

## Tools and running
Python, PyTorch, Torchvision, Matplotlib, Pillow and tqdm. Open [the notebook](L04_Workshop_1.ipynb) in Google Colab or Jupyter, install missing libraries, and run from the top in a fresh runtime with internet access. The first cell uses Colab/Jupyter shell and directory commands; if the clone folder already exists, start in a fresh directory or adapt that cell. Rerun and save all outputs after reviewing the issues.

## Reflection journal

[Read the original journal](L04_Reflection_Journal.pdf).
