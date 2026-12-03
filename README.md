# KITTI Object Detection Using YOLOv8n

## Project Overview

This project implements an object detection system using **YOLOv8n (You Only Look Once Version 8 Nano)** on the KITTI dataset.

The model detects and classifies different road objects from images using bounding boxes. It is designed for autonomous driving applications, where accurate identification of vehicles, pedestrians and other road users is important.

The project uses a pretrained YOLOv8n model and fine-tunes it on the KITTI dataset.

## Objectives

- Implement object detection using YOLOv8n.
- Train the model using the KITTI dataset.
- Detect multiple road objects in images.
- Evaluate model performance using Precision, Recall and Mean Average Precision (mAP).
- Visualize detection results using bounding boxes and class labels.

## Technologies Used

- Python
- YOLOv8n
- Ultralytics
- PyTorch
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- PIL
- Kaggle Notebook
- NVIDIA Tesla T4 GPU

## Dataset

The project uses the KITTI object detection dataset.

The dataset contains road-scene images captured for autonomous driving research.

### Classes Detected

The model identifies 8 object classes:

1. Car
2. Pedestrian
3. Cyclist
4. Van
5. Truck
6. Misc
7. Tram
8. Person_sitting

### Dataset Split

| Dataset | Number of Images |
|---|---:|
| Training | 5,984 |
| Validation | 1,497 |

The KITTI labels were converted into YOLO format before model training.

## Model Architecture

**YOLOv8n (Nano)** is used as the object detection model.

The pretrained weights are loaded using:

```python
from ultralytics import YOLO

model = YOLO('yolov8n.pt')
```

YOLOv8n is a lightweight, one-stage object detection model that predicts object locations and class probabilities in a single forward pass.

## Training Configuration

| Parameter | Value |
|---|---|
| Model | YOLOv8n |
| Pretrained Weights | yolov8n.pt |
| Dataset | KITTI |
| Number of Classes | 8 |
| Epochs | 10 |
| Patience | 3 |
| Mixup | 0.1 |
| Device | NVIDIA Tesla T4 GPU |
| Framework | Ultralytics YOLO |
| Image Format | YOLO format |

## Model Evaluation

The trained model was evaluated using the validation dataset.

### Performance Results

| Evaluation Metric | Result |
|---|---:|
| Precision | 74.10% |
| Recall | 61.76% |
| mAP@50 | 71.45% |
| mAP@50-95 | 46.32% |

### Evaluation Metrics

**1. Precision**

Measures the proportion of predicted objects that are correctly detected.

**2. Recall**

Measures the proportion of actual objects that are successfully detected.

**3. Intersection over Union (IoU)**

Measures the overlap between predicted bounding boxes and ground-truth bounding boxes.

**4. Mean Average Precision (mAP)**

Evaluates object detection performance across different classes.

- mAP@50: Evaluates detection at an IoU threshold of 0.50.
- mAP@50-95: Evaluates detection across IoU thresholds from 0.50 to 0.95.

Note: Ordinary classification accuracy was not separately calculated in this project.

## Project Workflow

1. Install the required Python libraries.
2. Load the KITTI dataset.
3. Prepare and convert annotations into YOLO format.
4. Split the dataset into training and validation sets.
5. Load pretrained YOLOv8n weights.
6. Train the model using the KITTI dataset.
7. Validate the trained model.
8. Generate the confusion matrix and training results.
9. Perform object detection on validation images.
10. Visualize the prediction results.

## Results and Visualization

The project generates:

- Training results graph.
- Confusion matrix.
- Object detection predictions.
- Bounding boxes around detected objects.
- Predicted class labels and confidence scores.

## Applications

- Autonomous driving systems.
- Road object detection.
- Traffic monitoring.
- Pedestrian detection.
- Intelligent transportation systems.
- Driver assistance systems.

## Future Enhancements

- Increase the number of training epochs.
- Improve detection performance for less frequent classes.
- Experiment with other YOLO model sizes.
- Test the model on real-time video streams.
- Explore deployment in autonomous driving applications.

## Conclusion

This project demonstrates the implementation of YOLOv8n for road object detection using the KITTI dataset. The model successfully detects eight categories of road objects and achieves a validation mAP@50 of **71.45%**.

The results demonstrate the potential of lightweight deep learning models for object detection in autonomous driving applications.

---

**Project:** KITTI Object Detection Using YOLOv8n  
**Model:** YOLOv8 Nano  
**Dataset:** KITTI  
**Framework:** Ultralytics  
