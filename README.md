# 👕 Fashion-MNIST Clothing Classification

A Deep Learning project for classifying clothing images from the Fashion-MNIST dataset using TensorFlow and Keras.

## 📌 Project Overview

The objective of this project is to build, train, and evaluate a fully connected neural network capable of classifying grayscale clothing images into 10 different categories.

This project extends the concepts learned from MNIST digit classification to a more challenging image classification problem.

## 📊 Dataset

Fashion-MNIST contains 70,000 grayscale images of clothing items.

- 60,000 training images
- 10,000 test images
- Image size: 28 × 28 pixels
- 10 classes

### Classes

| Label | Class |
|------:|-------|
| 0 | T-shirt/top |
| 1 | Trouser |
| 2 | Pullover |
| 3 | Dress |
| 4 | Coat |
| 5 | Sandal |
| 6 | Shirt |
| 7 | Sneaker |
| 8 | Bag |
| 9 | Ankle boot |

## 🧠 Project Workflow

The project follows a complete Deep Learning classification pipeline:

1. Loading the Fashion-MNIST dataset
2. Exploring and visualizing the data
3. Preprocessing and normalizing the images
4. Building a fully connected neural network
5. Compiling and training the model
6. Evaluating performance
7. Making predictions
8. Visualizing predictions
9. Analyzing incorrect predictions
10. Building and analyzing a confusion matrix
11. Saving and loading the trained model

## 🛠️ Technologies

- Python 3.12
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## 📈 Results

The trained model achieved:

- **Test Accuracy: 87.84%**
- **Test Loss: 0.3420**
- **Wrong Predictions: 1,216 / 10,000**

The confusion matrix shows that visually similar clothing categories are more difficult to distinguish.

In particular, the model frequently confuses:

- Shirt with T-shirt/top
- Shirt with Pullover
- Shirt with Coat
- Pullover with Coat

## 🔍 Key Observation

The model performs very well on visually distinctive categories such as trousers, bags, sandals, sneakers, and ankle boots.

However, the fully connected architecture has more difficulty distinguishing clothing categories with similar visual structures.

This model therefore provides a useful baseline for comparison with more advanced image-classification architectures such as Convolutional Neural Networks (CNNs).

## 💾 Saving the Model

```python
model.save("fashion_mnist_model.keras")
```

## 📂 Loading the Model

```python
from tensorflow.keras.models import load_model

loaded_model = load_model("fashion_mnist_model.keras")
```

## 🚀 Future Improvements

Possible improvements include:

- Building a Convolutional Neural Network (CNN)
- Adding Dropout for regularization
- Using Early Stopping
- Hyperparameter tuning
- Comparing Dense and CNN architectures

## 👨‍💻 Author

Taha Lazar