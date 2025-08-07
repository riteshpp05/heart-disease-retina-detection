# ❤️ Heart Disease Prediction from Retina Image

## Project Intention

Heart disease remains one of the leading causes of death globally. Recent medical studies suggest a strong correlation between diabetic retinopathy (DR) and cardiovascular complications. Fundus (retina) images provide a non-invasive method to detect signs of diabetic retinopathy, which can be leveraged as a predictive indicator for heart disease.

This project focuses on building deep learning models capable of detecting and classifying the severity of diabetic retinopathy from retina images using **YOLOv5** and **YOLOv8**. These detections are then used to infer the risk levels for potential heart disease. Our ultimate goal is to enable early, accessible, and non-invasive screening for heart-related complications.

---

## Objectives

- Detect stages of diabetic retinopathy using fundus images.
- Compare YOLOv5 and YOLOv8 object detection models for accuracy and speed.
- Use severity classification as an indicator for heart disease risk.
- Deploy a web interface for real-time DR/heart disease risk prediction.

---
## Project Workflow

The following diagram shows the complete flow of the project from data acquisition to prediction output:
<img width="572" height="696" alt="image" src="https://github.com/user-attachments/assets/22206a3e-c1db-4586-955d-f9f67efe1bbf" />


## Dataset Description

- **Source**: Roboflow Universe – Fundus eye images annotated with DR severity.
- **Classes**:
  1. No DR
  2. Mild DR
  3. Moderate DR
  4. Severe DR
  5. Proliferative DR

- **Format**: YOLO object detection format (`.txt` annotations).
- **Image Count for Validation**: 823

### Directory Structure

yolov8/
├── train/
│ ├── images/
│ └── labels/
├── valid/
│ ├── images/
│ └── labels/
└── data.yaml

## Technologies Used

- Python  
- PyTorch  
- YOLOv5 & YOLOv8 (Ultralytics)  
- Roboflow  
- Flask  
- OpenCV  
- Pandas, NumPy, Matplotlib  

---

## Author

> GitHub: [https://github.com/riteshpp05/heart-disease-retina-detection](https://github.com/riteshpp05/heart-disease-retina-detection)

## Model Training

Both YOLOv5 and YOLOv8 pretrained models were fine-tuned on the dataset using the following techniques:

-  Data Augmentation (flip, rotation, contrast)
-  Auto Learning Rate Finder
-  AMP (Automatic Mixed Precision) for faster training
-  Validation on 823 images

## Author

> GitHub: [https://github.com/riteshpp05/heart-disease-retina-detection](https://github.com/riteshpp05/heart-disease-retina-detection)
