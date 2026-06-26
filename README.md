# 🎥 Video Action Recognition using CNN, MLP & RBF SVM

This project focuses on **video-based action recognition** using machine learning and deep learning models. It processes video data, extracts frames, and compares multiple models (CNN, MLP, and RBF SVM) to classify human actions.

---

## 📌 Project Overview

The goal of this project is to classify human actions from videos using the **UCF101 dataset**. Three different models are implemented and compared:

- Convolutional Neural Network (CNN)
- Multi-Layer Perceptron (MLP)
- RBF Kernel Support Vector Machine (SVM)

The dataset is processed by extracting frames from videos and resizing them for model training.

---

## 🎯 Classes Used

- Biking
- HorseRiding
- Punch

---

## ⚙️ Workflow

1. Load dataset from Kaggle input
2. Extract frames from videos using OpenCV
3. Resize frames to 64×64
4. Normalize pixel values
5. Assign labels to each frame
6. Split dataset into train and test sets
7. Train multiple models:
   - CNN (Deep Learning)
   - MLP (Neural Network)
   - RBF SVM (Machine Learning)
8. Evaluate models using accuracy, precision, recall, F1-score
9. Compare all models visually

---

## 🧠 Models Used

### 🔹 CNN
- 2 Convolution layers
- MaxPooling layers
- Dense layers
- Softmax classifier

### 🔹 MLP
- Fully connected neural network
- Flattened image input

### 🔹 RBF SVM
- Kernel-based classification
- High-performance traditional ML model

---

## 📊 Results Comparison

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score

📌 Final comparison shows:

| Model | Accuracy | F1-Score |
|------|----------|----------|
| CNN  | ~0.97 | ~0.97 |
| MLP  | ~0.94 | ~0.93 |
| RBF SVM | ~0.98 | ~0.98 |

---

## 📂 Output Files Generated

- Confusion Matrix plots
- Classification reports (CSV)
- Model comparison table
- Accuracy/Precision/Recall/F1 graphs

Stored in:
```
outputs/
 ├── CNN/
 ├── MLP/
 ├── RBF/
 └── Comparison/
```

---

## 🛠️ Technologies Used

- Python
- OpenCV
- NumPy
- Pandas
- Scikit-learn
- TensorFlow / Keras
- Matplotlib
- Seaborn

---

## 🚀 How to Run

### On Kaggle:
1. Open notebook
2. Attach dataset (`UCF101`)
3. Click **Run All**
4. View outputs in `/outputs`

---

### On Local System (VS Code):

```bash
pip install numpy pandas opencv-python scikit-learn tensorflow matplotlib seaborn
```

Run:
```bash
python main.py
```

---

## 📌 Key Features

- Frame extraction from videos
- Multi-model comparison (CNN vs ML vs SVM)
- Performance evaluation metrics
- Confusion matrix visualization
- Real-world dataset (UCF101 subset)

---

## 📈 Key Insight

Among all models:
- **RBF SVM performed best in accuracy**
- CNN performed strongly with deep learning approach
- MLP gave moderate performance

---

## 📚 Dataset

- UCF101 (subset used)
- Classes: Biking, HorseRiding, Punch

---

## 👨‍💻 Author

**Meghav**

GitHub: https://github.com/meghav2005

---

## ⭐ Future Improvements

- Add more action classes
- Use LSTM / CNN-LSTM for temporal features
- Real-time video prediction
- Deploy as Streamlit web app
