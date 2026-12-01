# Object Detection and Segmentation

## Problem
Locate and label objects in images and compare bounding boxes with pixel-level masks.

## Approach
Use pretrained YOLO11 nano for detection and segmentation, compare confidence thresholds, and pass detected boxes to SAM 2 for prompt-based masks. This notebook performs pretrained inference; it does not show model fine-tuning.

## Saved results
On the bus sample the detector reports five objects: four people and a bus. At confidence thresholds 0.10, 0.25 and 0.70, the saved counts are 6, 5 and 4. The second sample reports two people and one tie; YOLO11-seg reports three masks. The saved SAM 2 output reports five masks for five YOLO boxes. These are examples, not dataset-wide accuracy metrics. [Saved visualizations](results/README.md).

## Key findings for review
Changing the confidence threshold changes the number of detections. SAM 2 supplies masks from prompts while YOLO supplies class labels. The notebook's illustrated IoU titles are approximate and two are substantially inaccurate; see the review checklist before publication.

## Images and source
The notebook uses Ultralytics sample images [bus.jpg](https://ultralytics.com/images/bus.jpg) and [zidane.jpg](https://ultralytics.com/images/zidane.jpg). The notebook downloads pretrained YOLO11 and SAM 2 weights as needed. Check image reuse terms and course starter attribution before public release.

## Tools and running
Python, Ultralytics, PyTorch and Matplotlib, in Google Colab or Jupyter. Open [the notebook](L06_Object_Detection.ipynb), run in order with internet access, and allow the first cell to install Ultralytics. Model weights download automatically, including a roughly 88 MB SAM 2 weight file; do not commit them to the repository. A GPU may improve runtime.
