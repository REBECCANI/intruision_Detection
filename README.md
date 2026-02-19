# Intrusion Detection Classification using Machine Learning

## Overview
This project builds and evaluates machine learning models to classify network traffic as benign or malicious using the CICIDS2017 intrusion detection dataset. The goal is to improve cybersecurity detection by identifying attack patterns from network traffic data.

The project demonstrates an end-to-end machine learning workflow including data preprocessing, feature engineering, model training, evaluation, and performance comparison.

---

## Problem Statement
Cybersecurity systems must detect malicious network activity accurately and efficiently. This project explores supervised machine learning models to classify network traffic and evaluate their predictive performance using statistical metrics.

---

## Dataset
- Source: CICIDS2017 Dataset (Canadian Institute for Cybersecurity)
- Records Used: 45,000+ network traffic samples
- Classes: Benign vs DDoS attack traffic
- Features: Network flow characteristics such as packet size, duration, and protocol information
- Due to file size limitations, the dataset is not included.

Download here:
https://www.kaggle.com/datasets/bertvankeulen/cicids-2017

## Methodology

### Data Preparation
- Data cleaning and preprocessing
- Label encoding
- Feature scaling
- Train-test split

### Models Implemented
- Random Forest Classifier
- Logistic Regression
- Support Vector Machine (SVM)

### Model Evaluation
- 10-fold cross-validation
- Precision
- Recall
- F1-score
- Accuracy comparison

### Feature Selection
- Applied feature selection techniques
- Compared performance before and after dimensionality reduction

---

## Results
- Random Forest achieved **99–100% classification accuracy**
- Logistic Regression and SVM showed lower predictive performance
- Feature selection reduced dimensionality while maintaining model performance
- Identified class imbalance effects on precision–recall tradeoff

Random Forest was selected as the optimal model based on predictive performance.

---

## Technologies Used
- Python
- scikit-learn
- pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## How to Run

1. Clone repository
git clone https://github.com/REBECCANI/intruision_Detection.git


2. Install dependencies
pip install -r requirements.txt


3. Open notebook
jupyter notebook intrusion_detection.ipynb


---

## Key Insights
- Ensemble methods significantly outperform linear models for network intrusion detection.
- Feature engineering and preprocessing improve model performance.
- Proper evaluation metrics are critical when handling imbalanced datasets.

---

## Future Improvements
- Hyperparameter optimization
- Handling class imbalance with SMOTE
- Testing deep learning models
- Real-time intrusion detection pipeline

---

## Author
Rebecca Nishimwe  
MS Electrical and Computer Engineering (Data Science), Carnegie Mellon University