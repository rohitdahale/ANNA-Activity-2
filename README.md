# 🩺 Kidney Disorder Detection using CT Scan Images

This project implements **CNN and Transfer Learning models** to classify kidney CT scan images into four categories: **Normal, Cyst, Tumor, and Stone**.  

The project uses **Simple CNN** as a baseline and pretrained models such as **MobileNetV2, VGG16, and ResNet50** to improve accuracy through **Transfer Learning**.  

---

## 📌 Features

- Classifies kidney CT scans into four classes:
  - Normal
  - Cyst
  - Tumor
  - Stone
- Implements **Simple CNN** from scratch.  
- Implements **Transfer Learning** using:
  - MobileNetV2 ✅ (best performance)
  - VGG16
  - ResNet50
- Hyperparameter tuning for learning rate, batch size, and epochs.  
- Visualizes training/validation accuracy and loss.  
- Predicts on random validation images with True vs Predicted labels.  

---

## 🛠️ Technologies Used

- Python 3  
- TensorFlow / Keras  
- Matplotlib & Numpy  
- Google Colab  

---

## 🗂️ Dataset

- Dataset: **CT Kidney Dataset** (Normal, Cyst, Tumor, Stone)  
- Source: [Kaggle Dataset](https://www.kaggle.com/datasets/nazmul0087/ct-kidney-dataset-normal-cyst-tumor-and-stone)  
- Total classes: **4**  
- Preprocessing:
  - Resize images to 224×224  
  - Normalize pixels to [0,1] or [-1,1] depending on model  
  - Split 80% training, 20% validation  
  - Data augmentation (optional: rotation, flip, zoom)  

---

## 🧠 Models

| Model          | Optimizer | Learning Rate | Train Accuracy | Val Accuracy |
|----------------|-----------|---------------|----------------|--------------|
| Simple CNN     | Adam      | 0.001         | 67.1%          | 67.8%        |
| VGG16          | Adam      | 0.001         | 48.9%          | 51.2%        |
| ResNet50       | Adam      | 0.0001        | 51.7%          | 53.5%        |
| MobileNetV2    | Adam      | 0.0001        | 92.4%          | 96.1%        |

- **Observation:** MobileNetV2 achieved the best performance due to its lightweight architecture and proper preprocessing.  

---

## ⚙️ How to Run the Project

1. **Clone the repository**  
```bash
git clone https://github.com/yourusername/Kidney-CT-Detection.git
