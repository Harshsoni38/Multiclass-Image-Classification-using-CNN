# 📌 Multiclass Image Classification using CNN

This project implements a Convolutional Neural Network (CNN) to perform **multiclass image classification** on the [Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist) dataset.  
The model classifies grayscale clothing images into **10 distinct categories**.

---

## 📂 Dataset
- **Fashion-MNIST**: 70,000 images (28×28 grayscale)
- **Training set**: 60,000 images
- **Test set**: 10,000 images
- **Classes**:  
  `T-shirt/top`, `Trouser`, `Pullover`, `Dress`, `Coat`,  
  `Sandal`, `Shirt`, `Sneaker`, `Bag`, `Ankle boot`

---

## ⚙️ Approach
- **Preprocessing**:
  - Normalized pixel values to range [0, 1]
  - Reshaped to `(28, 28, 1)` for CNN input
  - Data augmentation: Random Flip, Rotation, Zoom
- **Model Architecture**:
  - Multiple `Conv2D` layers with Batch Normalization & Dropout
  - MaxPooling layers for downsampling
  - Dense layer with ReLU activation
  - Softmax output layer for 10-class prediction
- **Training**:
  - Optimizer: Adam
  - Loss: Sparse Categorical Crossentropy
  - Callbacks: EarlyStopping, ReduceLROnPlateau

---

## 📊 Evaluation
- Accuracy & loss curves
- Confusion matrix
- Classification report (Precision, Recall, F1-score)
- Prediction visualization with probability bars (blue = correct, red = incorrect)

---

## 🛠 Tech Stack
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib / Seaborn
- scikit-learn

---

## 📌 How to Run
```bash
# Clone the repository
git clone https://github.com/your-username/multiclass-image-classification-cnn.git
cd multiclass-image-classification-cnn

# Install dependencies
pip install -r requirements.txt

# Run the script
python fashion_mnist_cnn.py
