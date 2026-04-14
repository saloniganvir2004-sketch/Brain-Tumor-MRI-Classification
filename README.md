# Brain Tumor MRI Classification using Deep Learning

## Project Overview

This project focuses on detecting brain tumors from MRI images using **Convolutional Neural Networks (CNNs)** and **Transfer Learning techniques**.
The model classifies MRI scans into two categories:

* **Tumor (Yes)**
* **No Tumor (No)**

---

## Objectives

* Classify brain MRI images into tumor and non-tumor categories
* Improve model performance using **transfer learning (EfficientNet / MobileNetV2)**
* Reduce overfitting using **data augmentation techniques**
* Evaluate model performance using accuracy and loss metrics

---

## Models Used

* EfficientNetB0 (Transfer Learning)
* MobileNetV2 (Experimental)
* Custom CNN (Initial attempt)

---

## Technologies Used

* Python
* TensorFlow / Keras
* Google Colab
* NumPy
* Matplotlib

---

## Dataset

* Brain MRI dataset (Kaggle)
* Contains labeled MRI images:

  * Tumor (Yes)
  * No Tumor (No)

---

## Workflow

1. Data Loading & Preprocessing
2. Data Augmentation
3. Model Building using EfficientNetB0
4. Model Training
5. Fine-Tuning
6. Evaluation (Accuracy & Loss)
7. Prediction on new MRI images

---

## Results

* Training Accuracy: ~92%
* Validation Accuracy: ~84%
* Model shows good performance on unseen MRI images

---

## Sample Predictions

(Add your output images here after uploading)

---

## Future Improvements

* Multi-class tumor classification
* Deployment using Flask / Streamlit
* Improve dataset size for better accuracy

---

## Author

* Saloni Ganvir

---

## Conclusion

This project demonstrates how deep learning and transfer learning can be effectively used for medical image classification, specifically for detecting brain tumors from MRI scans.
