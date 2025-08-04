# Skin Disease Prediction

This project is a deep learning–based web application designed to classify various skin diseases from user-uploaded images. It leverages Convolutional Neural Network (CNN) architectures to support early screening and assist in dermatological diagnostics.

---

## Features

- Upload images of skin lesions or conditions
- Automated classification using trained CNN models
- Model comparison with benchmark metrics
- Responsive web interface for user interaction
- Secure local processing (no image data stored or transmitted)

---

## Live Demo

Coming soon. You can run the application locally by following the setup instructions below.

---

## Model Performance

Multiple CNN architectures were trained and evaluated. Results are summarized below:

| Model           | Accuracy  |
|----------------|-----------|
| EfficientNetB0 | 68.08%    |
| ResNet50       | 70.32%    |
| MobileNetV2    | 76.93%    |
| InceptionV3    | 73.06%    |

MobileNetV2 demonstrated the highest accuracy and was selected for deployment.

---

## Tech Stack

- **Backend**: Python
- **Framework**: Flask or Streamlit
- **Deep Learning**: TensorFlow / Keras
- **Models**: MobileNetV2, ResNet50, InceptionV3, EfficientNetB0
- **Dataset**: Public dermatological image datasets (e.g., ISIC Archive)

---
