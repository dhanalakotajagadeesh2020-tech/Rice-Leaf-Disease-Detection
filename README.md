# 🌾 Rice Leaf Disease Detection Using Deep Learning

## 📌 Project Overview

Rice Leaf Disease Detection is a Deep Learning project that identifies rice leaf diseases using image classification techniques.

The project uses Convolutional Neural Networks (CNN) and MobileNetV2 Transfer Learning to classify rice leaf images into different disease categories.

The main objective is to help identify rice plant diseases through image-based prediction.

## 🎯 Project Objectives

- Identify different rice leaf diseases.
- Analyze and preprocess rice leaf images.
- Perform image augmentation.
- Build CNN-based classification models.
- Apply Transfer Learning using MobileNetV2.
- Compare model performance.
- Predict diseases from new rice leaf images.

## 📂 Dataset Information

**Dataset Name:** PRCP-1001 Rice Leaf Dataset

**Total Images:** 119

**Number of Classes:** 3

### Disease Categories

1. Brown Spot
2. Bacterial Leaf Blight
3. Leaf Smut

| Disease Class | Number of Images |
|---|---:|
| Brown Spot | 40 |
| Bacterial Leaf Blight | 40 |
| Leaf Smut | 39 |
| **Total** | **119** |

**Note:** The supplied project brief mentions Leaf Blast, but the actual dataset contains Leaf Smut. This project uses the actual dataset labels.

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- PIL (Python Imaging Library)
- Jupyter Notebook

## 🤖 Deep Learning Models

### 1. Convolutional Neural Network (CNN)
- Built a CNN model from scratch.
- Used convolution and pooling layers.
- Applied dropout and batch normalization.
- Used early stopping to reduce overfitting.

### 2. MobileNetV2
- Applied Transfer Learning.
- Used ImageNet-pretrained weights.
- Initially froze the base model layers.
- Applied fine-tuning with a low learning rate.

## ⚙️ Project Workflow

1. Import Required Libraries
2. Dataset Extraction
3. Dataset Exploration
4. Image Quality Checking
5. Data Preprocessing
6. Train, Validation and Test Split
7. Data Augmentation
8. CNN Model Development
9. MobileNetV2 Transfer Learning
10. Model Training
11. Model Evaluation
12. Confusion Matrix Analysis
13. Model Comparison
14. Disease Prediction
15. Save the Trained Model

## 📊 Data Augmentation Techniques

The following techniques were applied:

- Horizontal Flip
- Random Rotation
- Random Zoom
- Random Contrast Adjustment

These techniques help introduce image variations and reduce overfitting.

## 📈 Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

Both CNN and MobileNetV2 models are compared using their test performance.

**Note:** Actual model performance metrics are generated when the notebook is executed. No accuracy values are assumed or reported in advance.

## 💻 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Rice-Leaf-Disease-Detection.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Rice-Leaf-Disease-Detection
```

### Step 3: Install Required Libraries

```bash
pip install tensorflow numpy pandas matplotlib seaborn scikit-learn pillow
```

### Step 4: Add Dataset

Place the dataset ZIP file in the project directory.

Dataset filename:

```text
PRCP-1001-RiceLeaf.zip
```

### Step 5: Run Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook:

`Rice leaf project .ipynb`

Run all cells to train and evaluate the models.

## 📁 Project Structure

```text
Rice-Leaf-Disease-Detection/
│
├── Rice leaf project .ipynb
│
├── PRCP-1001-RiceLeaf.zip
│
├── rice_leaf_data/
│
├── rice_leaf_disease_model.keras
│
├── README.md
│
└── requirements.txt
```

## 🚀 Future Improvements

- Collect more rice leaf images.
- Improve model accuracy.
- Apply advanced Deep Learning architectures.
- Develop a web application for disease prediction.
- Deploy the trained model.
- Test the model using real-world agricultural images.

## 🔍 Challenges Faced

- Limited dataset size.
- Slight class imbalance.
- Differences in image quality and lighting.
- Risk of model overfitting.
- Dataset label mismatch between the brief and supplied archive.

## 📝 Conclusion

This project demonstrates how Deep Learning can be used to identify rice leaf diseases through image classification.

CNN and MobileNetV2 are implemented and compared to investigate their performance.

The project provides a foundation for developing AI-based agricultural disease detection systems.

