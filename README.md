# EMNIST Letters Classification Using HOG and SVM

## Overview

This project implements a handwritten letter classification system using the EMNIST Letters dataset. Feature extraction is performed using Histogram of Oriented Gradients (HOG), while classification is carried out using Support Vector Machine (SVM). Hyperparameter tuning is performed using Grid Search with Stratified K-Fold Cross Validation.

The objective of this project is to classify handwritten alphabet characters (A-Z) and evaluate the effectiveness of HOG features combined with SVM for character recognition.

---

## Dataset

Dataset: EMNIST Letters

Characteristics:

* 26 classes (A-Z)
* Grayscale images
* Image size: 28 × 28 pixels
* 784 pixel values per image

To create a balanced dataset, 100 samples were selected from each class.

Total samples used:

* 26 classes × 100 samples
* Total: 2600 images

Dataset split:

* Training Data: 2080 samples (80%)
* Testing Data: 520 samples (20%)

---

## Project Workflow

### 1. Import Libraries

Required libraries:

* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-Image
* Scikit-Learn

---

### 2. Dataset Preparation

The EMNIST Letters dataset is loaded from a CSV file.

The first column contains class labels, while the remaining 784 columns represent pixel intensities of 28×28 grayscale images.

---

### 3. Data Balancing

To prevent class imbalance issues, 100 samples are selected from each alphabet class.

---

### 4. Data Shuffling and Splitting

The dataset is randomly shuffled and divided into:

* 80% Training Set
* 20% Testing Set

Stratified sampling is used to maintain class distribution.

---

### 5. Character Visualization

One sample image from each class is displayed to verify dataset integrity and label correctness.

---

### 6. Feature Extraction Using HOG

Histogram of Oriented Gradients (HOG) is used to extract shape-based features from handwritten characters.

Parameters:

* Orientations = 9
* Pixels Per Cell = (4,4)
* Cells Per Block = (2,2)

Feature vector size:

* 1296 features per image

---

### 7. HOG Visualization

A comparison between the original image and the HOG representation is displayed to illustrate how gradient information is captured.

---

### 8. Feature Distribution Analysis

A histogram is generated to visualize the distribution of HOG feature values.

Statistical information:

* Minimum Value
* Maximum Value
* Mean
* Standard Deviation

---

### 9. SVM Classification

Support Vector Machine (SVM) is used as the classifier.

Reasons for choosing SVM:

* Effective for high-dimensional feature spaces
* Good performance for image classification tasks
* Works well with HOG descriptors

---

### 10. Hyperparameter Tuning

Grid Search is used to find the optimal SVM parameters.

Parameter search space:

```python
C = [0.1, 1, 10]
gamma = ['scale', 'auto']
kernel = ['linear', 'rbf']
```

Cross Validation:

```python
StratifiedKFold(n_splits=5)
```

Best Parameters:

```python
{
    'C': 10,
    'gamma': 'scale',
    'kernel': 'rbf'
}
```

---

### 11. Model Evaluation

Evaluation metrics:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

Results:

* Training Accuracy: 100.00%
* Testing Accuracy: 79.42%

The difference between training and testing accuracy indicates that the model shows signs of overfitting and may require further optimization.

---

## Results

The combination of HOG feature extraction and SVM classification successfully recognizes handwritten alphabet characters from the EMNIST dataset.

Key findings:

* HOG effectively captures character shape information.
* SVM performs well on high-dimensional HOG features.
* Grid Search improves model performance through hyperparameter optimization.
* Testing accuracy reached approximately 79.42%.

---

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-Image
* Scikit-Learn
* Jupyter Notebook

---

## Future Improvements

Possible enhancements:

* Increase dataset size
* Apply image preprocessing techniques
* Perform data augmentation
* Explore alternative classifiers such as Random Forest, XGBoost, or Deep Learning models
* Reduce overfitting through parameter optimization and feature engineering

---

## Author

Computer Vision Midterm Project

EMNIST Handwritten Letter Classification using HOG and SVM
