# 🚗 Tesla Autopilot Clone – Object Detection

## 📌 Project Overview

The **Tesla Autopilot Clone – Object Detection** project is a computer vision project designed to detect important traffic objects from road images.

The project uses the **YOLO11n object detection model** with Python and OpenCV. It prepares a custom YOLO-format dataset, generates object labels, trains the model, evaluates its performance, and performs object detection on uploaded road images.

The final detection stage focuses on identifying:

* 🚗 **Cars**
* 🏍️ **Bikes**
* 🚶 **Persons**

Bounding boxes and confidence scores are displayed around detected objects.

---

## 🎯 Objectives

* Detect objects present in road/traffic images.
* Prepare a YOLO-compatible dataset.
* Generate object-detection labels.
* Train a YOLO11n model using the prepared dataset.
* Evaluate the trained model.
* Detect and count cars, bikes, and persons.
* Display bounding boxes and confidence scores on the input image.

---

## 🛠️ Technologies Used

* **Python**
* **YOLO11n**
* **Ultralytics**
* **OpenCV**
* **Matplotlib**
* **PyYAML**
* **PyTorch**
* **Google Colab**

## The notebook installs and imports Ultralytics, OpenCV, Matplotlib and PyYAML for the project.

## 🧠 Model

### YOLO11n

The project uses the pretrained:

```text
yolo11n.pt
```

The model is loaded using Ultralytics:

```python
from ultralytics import YOLO

model = YOLO("yolo11n.pt")
```

The training configuration uses:

* Image size: **640 × 640**
* Batch size: **8**
* Maximum epochs: **30**
* Patience: **10**
* Pretrained weights: **Enabled**

---

## 📂 Dataset Structure

The project creates the following dataset structure:

```text
Tesla-Autopilot-Object-Detection/
│
└── dataset/
    ├── images/
    │   ├── train/
    │   └── val/
    │
    ├── labels/
    │   ├── train/
    │   └── val/
    │
    └── data.yaml
```

The notebook creates separate folders for training and validation images and labels.

---

## 🏷️ Object Classes

The final dataset configuration contains four classes:

| Class ID | Class         |
| -------: | ------------- |
|        0 | vehicle       |
|        1 | pedestrian    |
|        2 | traffic_light |
|        3 | stop_sign     |

The `data.yaml` file defines these four classes.

During label generation, vehicle-related COCO classes such as `car`, `motorcycle`, `bus`, and `truck` are mapped to the `vehicle` class. Persons, traffic lights, and stop signs are mapped to their corresponding custom classes.

---

## 🔄 Project Workflow

```text
Road Images
     │
     ▼
Dataset Preparation
     │
     ▼
Train / Validation Split
     │
     ▼
YOLO Label Generation
     │
     ▼
data.yaml Creation
     │
     ▼
YOLO11n Training
     │
     ▼
Model Validation
     │
     ▼
Upload Test Image
     │
     ▼
Object Detection
     │
     ▼
Bounding Boxes + Confidence
     │
     ▼
Car / Bike / Person Count
```

---

## 📊 Dataset Preparation

The notebook uploads road images and copies them into the training dataset. The images are then divided into training and validation sets using an **80/20 split**.

The final dataset check reported:

```text
Train images : 11
Train labels : 13

Val images   : 4
Val labels   : 4
```

The notebook then confirms that the dataset is ready for training.

---

## 🏷️ Automatic Label Generation

The project uses the pretrained YOLO11n model to generate initial labels for the uploaded road images.

The generated bounding boxes are converted from:

```text
XYXY
```

to the YOLO format:

```text
class_id x_center y_center width height
```

The notebook generated:

```text
Training label files   : 11
Training objects       : 36

Validation label files : 4
Validation objects     : 32
```

---

## 🚂 Model Training

The YOLO11n model is trained using the generated dataset.

Training configuration:

```python
results = model.train(
    data=str(yaml_path),
    epochs=30,
    imgsz=640,
    batch=8,
    project="/content/runs",
    name="tesla_autopilot",
    pretrained=True,
    patience=10,
    workers=2,
    verbose=True
)
```

## Training stopped early after **11 epochs** because no improvement was observed during the configured patience period. The best model was saved as `best.pt`.

## 📈 Model Evaluation

The notebook evaluates the trained model using:

* Precision
* Recall
* mAP@50
* mAP@50-95

The recorded validation output was:

```text
Precision  : 0.0196
Recall     : 0.0312
mAP@50     : 0.0039
mAP@50-95  : 0.0004
```

> **Note:** These evaluation scores are low because the project uses a very small custom dataset. More correctly labelled training images and validation images would be needed for a reliable real-world object detector.

---

## 🔍 Object Detection

For the final detection stage, the notebook accepts an uploaded image and runs YOLO object detection.

The detection code specifically checks for:

```text
car
motorcycle
bicycle
person
```

Motorcycles and bicycles are displayed under the combined **BIKE** label.

The output contains:

* Bounding boxes
* Object labels
* Confidence scores
* Total number of cars
* Total number of bikes
* Total number of persons

---

## 🖼️ Detection Output

Example output format:

```text
====================================
     TRAFFIC OBJECT DETECTION
====================================
🚗 Cars detected     : 20
🏍️ Bikes detected    : 0
🚶 Persons detected  : 0
====================================
```

The detected image is saved as:

```text
traffic_detected.jpg
```

---

## 🚀 How to Run

### 1. Open Google Colab

Upload/open the project notebook in Google Colab.

### 2. Install Dependencies

```bash
pip install ultralytics opencv-python matplotlib pyyaml
```

### 3. Prepare the Dataset

Upload the road/traffic images and place them into the dataset structure:

```text
dataset/
├── images/
│   ├── train/
│   └── val/
└── labels/
    ├── train/
    └── val/
```

### 4. Generate Labels

Run the label-generation cells in the notebook.

### 5. Create `data.yaml`

The project uses:

```yaml
path: /content/Tesla-Autopilot-Object-Detection/dataset
train: images/train
val: images/val

names:
  0: vehicle
  1: pedestrian
  2: traffic_light
  3: stop_sign
```

### 6. Train the Model

Run the YOLO training cell.

The trained weights are generated under the project `runs` directory, with the best weights saved as `best.pt`.

### 7. Upload a Test Image

Upload a road image through the Google Colab upload interface.

### 8. Run Detection

The final detection code will display the detected objects with bounding boxes and confidence values.

---

## 📁 Important Files

```text
Tesla-Autopilot-Object-Detection/
│
├── dataset/
│   ├── images/
│   │   ├── train/
│   │   └── val/
│   │
│   ├── labels/
│   │   ├── train/
│   │   └── val/
│   │
│   └── data.yaml
│
├── runs/
│   └── tesla_autopilot/
│       └── weights/
│           └── best.pt
│
├── yolo11n.pt
├── traffic_detected.jpg
└── tesla_autopilot_clone_object_detection.ipynb
```

---

## ✨ Key Features

* ✅ YOLO11n-based object detection
* ✅ Custom YOLO dataset preparation
* ✅ Automatic label generation
* ✅ Training and validation pipeline
* ✅ Traffic-object detection
* ✅ Bounding-box visualization
* ✅ Confidence score display
* ✅ Car detection and counting
* ✅ Bike detection and counting
* ✅ Person detection and counting
* ✅ Detection result image saving
* ✅ Google Colab compatible

---

## 🔮 Future Improvements

* Increase the number of training images.
* Add more accurately labelled traffic images.
* Improve validation dataset size.
* Train for more epochs after improving the dataset.
* Improve detection accuracy for bikes and pedestrians.
* Add real-time webcam/video detection.
* Add object tracking.
* Add lane detection.
* Add traffic-light state detection.
* Add distance estimation.
* Integrate additional autonomous-driving features.

---

## ⚠️ Disclaimer

This project is an **educational object-detection prototype** inspired by autonomous-driving systems. It is not an actual Tesla Autopilot system and should not be used for controlling a real vehicle or making real-world driving decisions.

---

## 👨‍💻 Author

**Kashif Usain**

BSc Computer Science
Aspiring AI Engineer

---

## ⭐ Project Summary

**Tesla Autopilot Clone – Object Detection** demonstrates how computer vision and YOLO-based deep learning can be used to identify traffic objects from road images. The project covers dataset preparation, automatic annotation, model training, validation, and final object detection with bounding boxes and object counts.
