<p align="center">
  <img src="images/banner.svg" alt="MLP Classifier: breast cancer diagnosis with scikit-learn. Shooting stars land on five tumour measurements, and the signal runs through a small neural network to a benign or a malignant star." width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&amp;logo=python&amp;logoColor=9fd8ff" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-000000?style=for-the-badge&amp;logo=scikitlearn&amp;logoColor=9fd8ff" alt="scikit-learn">
  <img src="https://img.shields.io/badge/pandas-000000?style=for-the-badge&amp;logo=pandas&amp;logoColor=9fd8ff" alt="pandas">
  <img src="https://img.shields.io/badge/NumPy-000000?style=for-the-badge&amp;logo=numpy&amp;logoColor=9fd8ff" alt="NumPy">
  <img src="https://img.shields.io/badge/Matplotlib-000000?style=for-the-badge" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Google%20Colab-000000?style=for-the-badge&amp;logo=googlecolab&amp;logoColor=9fd8ff" alt="Google Colab">
</p>

This project trains four machine learning models to predict whether a breast tumour is benign or malignant. It was written in Python on Google Colab, and the data comes from an Excel file.

<p align="center">
  <img src="images/streak.svg" alt="" width="100%">
</p>

## Outline

- [Code.py](Code.py): loads the data, trains the models and plots the results
- [Breast_Cancer_Wisconsin_Dataset.xlsx](Breast_Cancer_Wisconsin_Dataset.xlsx): the dataset

## The dataset

The Breast Cancer Wisconsin dataset was created by Dr. William H. Wolberg to help researchers classify tumours as malignant (M) or benign (B). It has 569 samples: 357 benign and 212 malignant.

There is 1 target feature, the diagnosis, and 30 predictor features. These are the mean, the standard error and the worst value of 10 measurements:

- **Radius:** mean of the distances from the centre to points on the perimeter
- **Texture:** standard deviation of the gray-scale values
- **Perimeter**
- **Area**
- **Smoothness:** local variation in radius lengths
- **Compactness:** perimeter² / area − 1.0
- **Concavity:** severity of the concave portions of the contour
- **Concave points:** number of concave portions of the contour
- **Symmetry**
- **Fractal dimension:** "coastline approximation" − 1

The ID number is removed. Every ID is unique, so there cannot be a pattern between it and the diagnosis. The data is then normalized with a Z-score scaler.

## The classifiers

- **SVM (RBF):** a Support Vector Machine with a Radial Basis Function kernel
- **SVM (polynomial):** a Support Vector Machine with a polynomial kernel
- **MLP:** a Multi-Layer Perceptron neural network with one hidden layer of 50 units
- **Naive Bayes:** Gaussian Naive Bayes

Each classifier runs 3 times, each time on a different split of the data (`random_state` 40, 20 and 1). 30% of the samples are kept for testing, and the 3 accuracies are averaged.

The banner above shows a small version of the MLP.

## Results

The SVM with the RBF kernel is the most accurate, with an average accuracy of 0.98. The MLP comes second, then the polynomial SVM, then Naive Bayes.

Histograms compare the test values with the predicted values. Here is a sample:

<p align="center">
  <img src="https://github.com/chibbk/Machine-learning-Python/assets/158145884/5275651f-633a-4797-87e4-682220f27d2b" alt="Histogram of the test values: about 115 benign and 56 malignant" width="49%">
  <img src="https://github.com/chibbk/Machine-learning-Python/assets/158145884/edf32eac-91a1-4453-9bff-97108dddab27" alt="Histogram of the predicted values: about 115 benign and 56 malignant" width="49%">
</p>

## Running the code

```bash
pip install pandas numpy matplotlib scikit-learn openpyxl
python Code.py
```

Run it from the main folder so that it finds the dataset. The histograms open one at a time, so close each one to continue.

<p align="center">
  <img src="images/meteor-shower.svg" alt="Shooting stars fall towards the horizon and burn up in a thin blue atmosphere" width="100%">
</p>
