# ♻️ Waste Classification with YOLOv8

A real-time waste detection and classification system built with **YOLOv8**, trained on a custom-labelled dataset via **Roboflow**, and fine-tuned on **Google Colab**. This project aims to support automated waste sorting as part of a broader sustainability initiative.

---

## 📌 Project Overview

Manual waste sorting is inefficient and error-prone. This project leverages computer vision to automatically detect and classify waste objects in images or video streams, enabling smarter and faster sorting at the point of disposal.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| [YOLOv8 (Ultralytics)](https://github.com/ultralytics/ultralytics) | Object detection model |
| [Roboflow](https://roboflow.com/) | Dataset labelling & augmentation |
| [Google Colab](https://colab.research.google.com/) | Model training (GPU) |
| Python | Core language |

---

## 📦 Dataset

- **Labelling tool:** Roboflow
- **Format:** YOLOv8 (bounding box annotations)
- **Split:** Train / Validation / Test
- **Version:** v5i

> Dataset classes are defined in `data.yaml`.

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/waste-classification.git
cd waste-classification
```

### 2. Install dependencies

```bash
pip install ultralytics
```

### 3. Run inference with the trained model

```bash
yolo detect predict model=best1.pt source=your_image.jpg
```

Or in Python:

```python
from ultralytics import YOLO

model = YOLO("best1.pt")
results = model.predict(source="your_image.jpg", show=True)
```

---

## 🏋️ Training

Training was conducted on **Google Colab** using a free GPU runtime.

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")  # base model
model.train(
    data="yolo_waste_management/Yolo_waste_training.v5i.yolov8/data.yaml",
    epochs=50, 
    imgsz=640
)
```

📓 Full training notebook: [Google Colab](https://colab.research.google.com/drive/1BHvEug4MZZy5BuOy7GUOxIh7ZQ7SYqtZ)

---

## 📊 Results

> *(Update this section after evaluating your model)*

| Metric | Value |
|---|---|
| mAP@50 | — |
| Precision | — |
| Recall | — |
| Epochs | — |

