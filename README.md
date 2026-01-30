# 🛣️ Pavement Damage Detection System

**An automated road surface inspection system using Deep Learning and Computer Vision.**

<img width="233" height="328" alt="image" src="https://github.com/user-attachments/assets/37448b1a-c4ae-494d-a4ed-73b3fd706088" />


## 📌 Project Overview
Traditional pavement inspection methods are often labor-intensive, time-consuming, and prone to human error. This project aims to automate the detection of road surface anomalies using **Computer Vision** technology. By utilizing a **Deep Learning** model, the system can identify and classify pavement damages from dashboard camera footage in real-time.

**Key Objectives:**
* To detect and classify primary pavement damages: **Cracks**, **Potholes**, and **Patches**.
* To enhance the efficiency and accuracy of road maintenance surveys.
* To provide a cost-effective solution for road monitoring.

## 🛠️ Tech Stack & Tools

### **Core Technology**
* **Programming Language:** Python 3.x
* **Deep Learning Framework:** PyTorch (Ultralytics YOLOv8)
* **Computer Vision Library:** OpenCV

### **Tools & Libraries**
* **Data Annotation:** LabelImg 
* **IDE / Environment:**  Google Colab
* **Data Analysis & Processing:** Pandas, NumPy, Matplotlib

## ⚙️ Work Process

1.  **Data Collection:**
    * Acquired road surface images from dashboard cameras and public datasets (e.g., RDD2022).
2.  **Data Preprocessing & Augmentation:**
    * **Resizing:** Images are resized to 640x640 pixels for model input.
    * **Augmentation:** Applied techniques such as brightness adjustment and rotation to improve model robustness against varying environmental conditions.
3.  **Model Training:**
    * Trained the YOLOv8 model using a split dataset (Training, Validation, and Test sets).
    * Optimized hyperparameters for better convergence.
4.  **Inference & Detection:**
    * Deployed the trained model to process video inputs and generate bounding boxes around detected damages.

## 🧠 Model Architecture: YOLOv8

This project utilizes **YOLOv8 (You Only Look Once Version 8)**, a state-of-the-art object detection model known for its speed and accuracy.

**Why YOLOv8?**
* **Anchor-Free Detection:** Eliminates the need for predefined anchor boxes, reducing computational complexity and improving generalization.
* **Architecture Highlights:**
    * **Backbone (CSPDarknet53 with C2f Module):** Efficiently extracts rich features from input images while maintaining a lightweight structure.
    * **Neck (PANet):** Aggregates features from different scales, ensuring the model can detect both small cracks and large potholes effectively.
    * **Decoupled Head:** Separates the classification and regression tasks, leading to higher precision in bounding box localization.

