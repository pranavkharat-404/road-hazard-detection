# Road Hazard Detection Using Semantic Segmentation

Pixel-wise understanding of Indian road scenes using **DeepLabV3 (ResNet-50)** trained on the **Indian Driving Dataset (IDD)**.

## Overview
Indian roads are unstructured and crowded, which makes them hard for autonomous driving and driver-assistance systems. This project segments every pixel of a road image into one of 26 classes (road, car, person, building, etc.) to help understand the scene and spot possible hazards.

## Dataset
- **Name:** Indian Driving Dataset - Segmentation Part 2
- **Size:** about 5.79 GB, split into train / val / test with segmentation masks
- **Source:** [Kaggle](https://www.kaggle.com/datasets/sovitrath/indian-driving-dataset-segmentation-part-2)

## Approach
1. Load images and masks with a custom PyTorch dataset.
2. Resize to 256x256 and normalize; masks are mapped to class labels 0-25.
3. Fine-tune a pretrained DeepLabV3 (ResNet-50 backbone, ImageNet weights) with the classifier head changed to 26 output channels.
4. Evaluate on the validation set using Pixel Accuracy and Mean IoU (at 1280x720, AutoNUE style).
5. Overlay predicted masks on the original images with OpenCV for visual checking.

## Training Setup
| Item | Value |
|---|---|
| Framework | PyTorch / torchvision |
| Loss | CrossEntropyLoss (ignore_index=255) |
| Optimizer | Adam, lr = 1e-4 |
| Batch size | 4 |
| Epochs | 2 (quick test run) |
| Platform | Google Colab GPU |

## Results
Each result shows the original image, the predicted segmentation mask, and the overlay.

![Result 1](Output/result_1.png)
![Result 2](Output/result_2.png)
![Result 3](Output/result_3.png)
![Result 4](Output/result_4.png)
![Result 5](Output/result_5.png)

## How to Run
1. Download the dataset from Kaggle and place it in Google Drive.
2. Open `road_hazard_detection.ipynb` in Google Colab with GPU enabled.
3. Update the dataset and checkpoint paths, then run all cells.

## Future Scope
- Train for more epochs and report full mIoU numbers
- Real-time inference on edge devices with lighter models
- Explicit hazard classes (potholes, debris) and sensor fusion

## Credits
Based on the original work by Atharva Ravindra Khadge (G. H. Raisoni College of Engineering, Nagpur).
