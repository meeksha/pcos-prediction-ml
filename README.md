# PCOS Prediction using Machine Learning

## Overview

Polycystic Ovary Syndrome (PCOS) is a common hormonal disorder affecting women of reproductive age. Early detection is important because PCOS can lead to complications such as infertility, metabolic disorders, and hormonal imbalance.

This project develops a machine learning model that predicts the likelihood of PCOS using clinical and physiological features from patient data. The system processes medical attributes, selects relevant features, applies data normalization, and predicts the presence of PCOS using a trained classification model.

---

## Dataset

The model is built using a **PCOS dataset obtained from Kaggle**, which contains medical records and clinical measurements related to reproductive and metabolic health.

Dataset files used in this project:

* PCOS_data_without_infertility.xlsx
* PCOS_infertility.xlsx

The dataset contains attributes such as:

* Age
* Body Mass Index (BMI)
* Menstrual cycle characteristics
* Hormonal indicators
* Metabolic parameters
* Reproductive health indicators

These features are used to train a machine learning model to predict the likelihood of PCOS.

---

## Methodology

The machine learning pipeline includes several stages.

### Data Preprocessing

The dataset is cleaned and merged from multiple sources. Missing values are handled and relevant features are extracted.

### Feature Selection

Important predictive features are selected and stored in:

pcos_selected_features.pkl

### Feature Scaling

Input features are normalized using a scaler to improve model performance.

Saved scaler file:

pcos_scaler.pkl

### Model Training

A machine learning classifier is trained using the processed dataset.

The trained model is saved as:

pcos_model.pkl

---

## Project Structure

one.ipynb
Jupyter notebook containing the complete workflow for data preprocessing, feature selection, model training, and evaluation.

PCOS_data_without_infertility.xlsx
Dataset containing medical features for PCOS prediction.

PCOS_infertility.xlsx
Dataset containing infertility-related attributes.

pcos_model.pkl
Saved trained machine learning model.

pcos_scaler.pkl
Scaler used for feature normalization.

pcos_selected_features.pkl
Selected features used for training and prediction.

PCOS_Prediction_Presentation.pptx
Presentation explaining the project and results.

---

## Installation

Clone the repository:

git clone https://github.com/meeksha/pcos-prediction-ml.git

Navigate to the project folder:

cd pcos-prediction-ml

Install required Python libraries:

pip install pandas numpy scikit-learn matplotlib seaborn jupyter

---

## Running the Project

Open the Jupyter notebook:

jupyter notebook

Run the notebook:

one.ipynb

The notebook performs the following steps:

1. Load and preprocess the dataset
2. Select important predictive features
3. Train the machine learning model
4. Evaluate model performance
5. Save the trained model and preprocessing components

---

## Applications

This project demonstrates how machine learning can support healthcare systems by assisting in:

* Early detection of PCOS
* Clinical decision support
* Predictive health analytics
* Medical data analysis

---

## Author

A S Sameeksha
B.E Artificial Intelligence and Data Science
Siddaganga Institute of Technology
