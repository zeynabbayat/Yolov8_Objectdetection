YOLOv8 Object Detection (Google Colab)
This repository provides a Google Colab-based implementation for training, validating, and deploying a YOLOv8 object detection model on custom datasets. The workflow automates dataset loading, training, evaluation, and inference, enabling rapid adaptation for new object detection tasks.

##Features
Custom dataset support and annotation formatting

Full training pipeline with hyperparameter flexibility

Evaluation on standard metrics (mAP@0.5, mAP@0.5:0.95, Precision, Recall)

Inference pipeline for test images, with output visualizations

Example code for exporting trained weights and results to Google Drive

##Getting Started
Prerequisites
Python 3.x

Google Colab (recommended)

GPU (Colab T4 or better)

Required libraries: Ultralytics YOLOv8, PyTorch, OpenCV
(see notebook’s install cells for details)

##Dataset Preparation
Prepare your dataset in YOLO or COCO annotation format.

Upload your dataset to Google Drive for persistent access.

Adjust dataset paths in the notebook as needed.

##Usage
Open Yolov8_objectdetection.ipynb in Google Colab.

Run cells in order to:

Mount Google Drive and set data paths

Install YOLOv8 and dependencies

Configure training and validation datasets

Train on your dataset with adjustable settings (epochs, batch size, etc.)

Evaluate and visualize model performance with built-in charts

Run object detection inference on images or folders

Save/export model weights and prediction results to Drive

##Results
Training charts (loss, mAP, etc.) are displayed and saved.

Trained model weights and prediction outputs are stored to your Google Drive.

##Notes
The notebook is optimized for Google Colab GPU resources, but can be adapted for local use.

Modify hyperparameters and paths for best results on your custom data.

For larger datasets or long training, monitor Colab runtime limitations and use Drive for storage.
