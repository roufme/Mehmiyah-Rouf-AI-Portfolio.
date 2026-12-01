# Image Processing Fundamentals

## Problem
Explore how image pixels can be manipulated to enhance images, detect edges, and isolate a color.

## Approach
The notebook creates a 200 × 200 geometric test image and applies grayscale conversion, brightness and contrast changes, convolution, histogram equalization, CLAHE, geometric transformations, and combined effects. Three experiments examine clipping, blur and edge detail, and HSV color segmentation.

## Saved results
The saved HSV mask selected 18.27% of pixels. The saved Laplacian variance decreased from 403.89 without blur to 2.08 with a 15 × 15 kernel. These figures describe this particular generated image. [Saved visualizations](results/README.md).

## Key findings for review
Clipping can remove intensity detail, blur reduces measured edge detail, and fixed HSV thresholds can be sensitive to image conditions. The notebook's claims about the internal design of Nano Banana should be checked; its demonstration is a conceptual simulation, not an implementation of that product.

## Data and source
The notebook generates its own geometric image and saves it as `test_image.jpg`. Although URLs are defined in the setup, the code does not call the download helper. Course-provided material should be attributed as appropriate; the original starter source is not identified in the supplied file.

## Tools and running
Python, NumPy, OpenCV, Pillow, Matplotlib and requests; use Jupyter or Google Colab. Open [the notebook](L02_Image_Processing.ipynb) and run cells in order. Colab normally includes the libraries; the setup cell lists a pip command for missing packages. No external dataset is required.


## Reflection journal

[Read the original journal](L02_Reflection_Journal.pdf).
