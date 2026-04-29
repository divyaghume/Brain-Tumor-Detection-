 🧠 Brain Tumor Detection using Deep Learning

 📌 Project Overview

This project presents an automated system for detecting and classifying brain tumors from MRI images using deep learning techniques. The model uses transfer learning with a pre-trained VGG16 architecture to achieve high accuracy in tumor classification.


 🎯 Objective

The main objective of this project is to develop a system that can:

* Detect the presence of brain tumors from MRI images
* Classify tumors into different categories
* Assist medical professionals in faster and more accurate diagnosis


 🧠 Model Used

* Transfer Learning with VGG16 (Convolutional Neural Network)


 📂 Dataset

* Brain MRI Images Dataset
* Classes:

  * Glioma
  * Meningioma
  * Pituitary
  * No Tumor


 ⚙️ Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* OpenCV
* Matplotlib


 🔄 Project Workflow

1. Data Collection
2. Data Preprocessing

   * Image resizing (224x224)
   * Normalization
   * Data augmentation
3. Model Building using VGG16
4. Model Training
5. Model Evaluation
6. Prediction


 📊 Model Training Details

* Loss Function: Categorical Crossentropy
* Optimizer: Adam
* Batch Size: 32
* Epochs: 10–20


 📈 Results

* Achieved high accuracy in classifying MRI images
* Reliable performance across all four tumor categories
* Reduced overfitting using dropout and augmentation


 ⚠️ Limitations

* Depends on dataset quality
* Not a replacement for medical professionals
* Needs more data for better generalization



 🚀 Future Scope

* Use larger and multi-source datasets
* Deploy as web or mobile application
* Apply advanced models like ResNet or EfficientNet
* Integrate Explainable AI

