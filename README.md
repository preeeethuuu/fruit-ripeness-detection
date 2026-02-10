# Fruit Ripeness Detection and Quality Grading System

## 📌 Project Overview
Manual fruit ripeness checking is time-consuming and prone to human error.  
This project provides an automated solution by combining **YOLOv8** for fruit detection and **MobileNetV2** for ripeness classification to deliver fast and accurate predictions.

The system detects fruits from images, classifies ripeness stages, and assigns quality grades automatically.

---

## 🔍 Features
- Detects fruits in images using YOLOv8
- Classifies ripeness into:
  - Unripe
  - Ripe
  - Overripe
- Assigns quality grades:
  - High Quality → Ripe
  - Medium Quality → Unripe
  - Low Quality → Overripe

---

## 🧠 Models Used

### 1. YOLOv8 – Object Detection
- Detects and localizes fruits in an image
- Focuses on fruit regions by ignoring background noise
- Fast and accurate for real-time detection tasks

### 2. MobileNetV2 – Ripeness Classification
- Classifies fruits into ripeness stages
- Lightweight and efficient model suitable for deployment
- Uses depthwise separable convolutions for performance optimization

---

## 📂 Dataset Structure

dataset/
├── train/
│ ├── unripe/
│ ├── ripe/
│ └── overripe/
├── val/
│ ├── unripe/
│ ├── ripe/
│ └── overripe/
└── test/
├── unripe/
├── ripe/
└── overripe/

Fruits used in the dataset:
- Apple  
- Banana  
- Mango  
- Orange  

*Note: Dataset is not uploaded due to size limitations but can be provided on request.*

---

## ⚙️ System Workflow

1. Input image is provided to YOLOv8  
2. YOLOv8 detects and crops fruit regions  
3. Cropped fruit images are passed to MobileNetV2  
4. MobileNetV2 predicts the ripeness stage  
5. System assigns a quality grade based on prediction  

---

## 📊 Experimental Results
- Training Accuracy: ~94%
- Validation Accuracy: ~82%

Performance evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## 🛠 Technologies Used
- Python
- Google Colab
- YOLOv8
- MobileNetV2
- OpenCV
- TensorFlow / PyTorch (depending on implementation)
- NumPy, Matplotlib

---

## ▶️ How to Run the Project
1. Open the notebook in **Google Colab**
2. Upload or connect the dataset from Google Drive
3. Run the cells step by step to:
   - Train the model
   - Evaluate performance
   - Test predictions

---

## 📌 Future Improvements
- Deploy as a web application
- Improve accuracy with larger datasets
- Real-time detection using webcam or mobile camera

---

## 👤 Author
Preetham G S  
GitHub: https://github.com/preeeethuuu  
LinkedIn: https://linkedin.com/in/preethu0706
