# YOLOv8 Fashion Dataset

This repository contains a custom fashion dataset annotated for **YOLOv8 object detection**. It includes full-sleeve, half-sleeve, t-shirts, pants, and their combinations for training computer vision models.

---

## Folder Structure

YOLO-Roboflow-Project/
├─ train/
│ ├─ images/ # Training images
│ └─ labels/ # Corresponding YOLO format label files
├─ data.yaml # Dataset configuration for YOLOv8
├─ README.md # This file



## Dataset Description

- **Images:** High-quality images of fashion items with different poses and angles.  
- **Labels:** YOLO format `.txt` files corresponding to each image.  
- **Purpose:** Ready for YOLOv8 training in object detection tasks.


## How to Use

1. Clone this repository:

```bash
git clone https://github.com/NaziaFarzana/YOLO-Roboflow-Project.git


Open YOLOv8 training environment (Ultralytics, Roboflow, etc.)

Use data.yaml to point to images and labels:

train: train/images
val: train/images  
nc: <number_of_classes>
names: ["full-sleeve", "half-sleeve", "t-shirt", "pants"]


Start training:

yolo detect train data=data.yaml model=yolov8n.pt epochs=50 imgsz=640

