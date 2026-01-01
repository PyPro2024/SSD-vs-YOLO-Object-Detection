# Object Detection: SSD vs. YOLO

![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?style=flat&logo=tensorflow)
![PyTorch](https://img.shields.io/badge/PyTorch-v1.x-red?style=flat&logo=pytorch)
![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python)

##  Project Overview
This project explores two of the most popular single-stage object detection architectures: **SSD (Single Shot MultiBox Detector)** and **YOLO (You Only Look Once)**.

The goal is to understand the trade-offs between these architectures by:
1.  **Building Custom Backbones:** Constructing the feature extraction layers from scratch to understand model complexity.
2.  **Architecture Experimentation:** Modifying layer depths (adding/removing Conv layers) to observe the impact on total parameters.
3.  **Transfer Learning:** Deploying SOTA pre-trained models (SSD-MobileNetV2 and YOLOv5) for real-world inference.

##  Architectures Implemented

### 1. Single Shot MultiBox Detector (SSD)
* **Framework:** TensorFlow / Keras
* **Custom Backbone:** Implemented a VGG-style CNN to extract features at multiple scales.
* **Pre-trained Model:** Leveraged `SSD MobileNet V2` from TensorFlow Hub for efficient, mobile-ready inference.
* **Observation:** SSD excels at detecting objects at varied scales due to its multi-scale feature maps.



### 2. YOLO (You Only Look Once)
* **Framework:** PyTorch (via Ultralytics)
* **Custom Backbone:** Designed a streamlined CNN to process the entire image in a single pass.
* **Pre-trained Model:** Utilized `YOLOv5` for high-speed, real-time detection.
* **Observation:** YOLO offers superior inference speed, making it ideal for real-time video applications.



## Tech Stack
* **Deep Learning:** TensorFlow, PyTorch
* **Computer Vision:** OpenCV, PIL
* **Visualization:** Matplotlib
* **Models:** TensorFlow Hub, Ultralytics YOLOv5

##  Key Experiments
* **Parameter Efficiency:** Analyzed how adding convolutional layers to the SSD backbone vs. removing layers from YOLO affected the model size (parameter count).
* **Inference Comparison:** Ran both models on the same sample images to qualitatively compare detection confidence and bounding box accuracy.

##  How to Run
1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/PyPro2024/SSD-vs-YOLO-Object-Detection.git]
    ```
2.  **Install dependencies:**
    ```bash
    pip install tensorflow torch torchvision opencv-python matplotlib tensorflow-hub
    ```
3.  **Run the Notebook:**
    Open `Object_Det_SSD_YOLO.ipynb` in Jupyter Notebook or Google Colab.

---
*If you found this comparison helpful, feel free to ⭐ the repo!*
