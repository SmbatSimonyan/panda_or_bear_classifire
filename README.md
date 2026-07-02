# 🐼🐻 Panda vs Bear Image Classifier

A deep learning image classification project built with **TensorFlow** and **Keras** that distinguishes between **Pandas** and **Bears** using a Convolutional Neural Network (CNN).

This project demonstrates the complete workflow of building an image classifier—from dataset preparation and preprocessing to training, evaluation, and prediction.

---

## 📌 Project Overview

The notebook includes:

- Image loading and preprocessing
- Dataset organization
- Data augmentation
- CNN model development
- Model training
- Validation and evaluation
- Prediction on unseen images
- Visualization of training results

This project serves as an excellent introduction to computer vision using TensorFlow and Keras.

---

## ✨ Features

- Binary image classification
- Convolutional Neural Network (CNN)
- TensorFlow/Keras implementation
- Image preprocessing
- Data augmentation
- Model evaluation
- Prediction on custom images
- Training history visualization

---

## 🛠 Technologies

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- OpenCV
- Pillow
- Scikit-learn
- Jupyter Notebook

---

## 📂 Project Structure

```
panda_or_bear_classifier/
│
├── panda_or_bear_classifier.ipynb
├── requirements.txt
├── README.md
├── .gitignore
├── dataset/
│   ├── train/
│   ├── validation/
│   └── test/
└── models/
```

---

## 📥 Dataset

The project requires a dataset containing images of pandas and bears.

Recommended structure:

```
dataset/
│
├── train/
│   ├── panda/
│   └── bear/
│
├── validation/
│   ├── panda/
│   └── bear/
│
└── test/
    ├── panda/
    └── bear/
```

You can build your own dataset or use publicly available wildlife image datasets.

---

## ⚙ Installation

Clone the repository:

```bash
git clone https://github.com/SmbatSimonyan/panda_or_bear_classifire.git
```

Navigate into the project:

```bash
cd panda_or_bear_classifire
```

Create a virtual environment.

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

---

## ▶ Running the Project

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
panda_or_bear_classifier.ipynb
```

Run the notebook cells sequentially to train and evaluate the model.

---

## 🧠 Model Workflow

The project follows a standard deep learning pipeline:

1. Load image dataset
2. Resize and normalize images
3. Apply data augmentation
4. Split data into training, validation, and testing sets
5. Build a CNN architecture
6. Train the model
7. Evaluate performance
8. Predict unseen images

---

## 📊 Evaluation

Model performance is assessed using:

- Training Accuracy
- Validation Accuracy
- Training Loss
- Validation Loss
- Prediction examples
- Accuracy curves

Training history is visualized with Matplotlib to monitor learning progress and detect overfitting.

---

## 🚀 Future Improvements

- Transfer Learning with EfficientNet or MobileNetV2
- Hyperparameter optimization
- Early stopping and model checkpointing
- Web deployment using Flask or FastAPI
- Real-time image classification
- Multi-class wildlife classification

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Commit your improvements.
4. Push the branch.
5. Open a Pull Request.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Smbat Simonyan**

GitHub: https://github.com/SmbatSimonyan

If you find this project useful, consider giving it a ⭐ to support the project.