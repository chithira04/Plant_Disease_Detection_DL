# Plant Disease Detection using MobileNetV2

## Project Overview

This project is a Deep Learning-based Plant Disease Detection System developed using TensorFlow, Keras, MobileNetV2, and Flask. The model identifies diseases in plant leaf images and predicts the corresponding disease class with confidence scores.

The application provides a simple web interface where users can upload a plant leaf image and receive an instant disease prediction.

---

## Features

* Plant leaf disease classification using MobileNetV2
* Image upload through Flask web application
* Disease prediction with confidence score
* Supports multiple plant disease categories
* Responsive and easy-to-use interface
* Deep learning model trained using TensorFlow/Keras

---

## Dataset

The model was trained using the PlantVillage dataset containing healthy and diseased plant leaf images.Colored imges.

### Supported Categories

* Apple
* Blueberry
* Cherry
* Corn (Maize)
* Grape
* Orange
* Peach
* Pepper
* Potato
* Raspberry
* Soybean
* Squash
* Strawberry
* Tomato

Total Classes: 38

---

## Technologies Used

* Python
* TensorFlow
* Keras
* MobileNetV2
* NumPy
* Flask
* HTML
* CSS

---

## Project Structure

```text
Plant_Disease_Detection_DL/
│
├── app.py
├── best_model.keras
├── requirements.txt
├── README.md
│
├── static/
│   ├── uploads/
│  
│
├── templates/
│   ├── index.html
│   └── result.html
│
└── dataset/
```

---

## 📸 Screenshots

screenshot for both pages are in screenshot directory

---

## Installation

### Clone Repository

```bash
git clone <repository-url>
cd Plant_Disease_Detection_DL
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

Windows:

```bash
venv\Scripts\activate
```

Linux/Mac:

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run the Application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

---

## Model Training

The model uses MobileNetV2 as the base network with custom classification layers.

### Training Configuration

* Image Size: 224 × 224
* Optimizer: Adam
* Loss Function: sparse_categorical_crossentropy
* Epochs: 5+
* Transfer Learning: MobileNetV2
* Validation Accuracy: ~83%

---

## Prediction Workflow

1. Upload plant leaf image.
2. Image is resized to 224 × 224.
3. MobileNetV2 preprocessing is applied.
4. Model predicts disease class.
5. Disease name and confidence score are displayed.

---

## Future Improvements

* Deploy on cloud platforms
* Mobile application integration
* Real-time camera detection
* Disease treatment recommendations
* Multi-language support

---

## Author

Developed by Chithira CV

---

## License

This project is intended for educational and research purposes.
