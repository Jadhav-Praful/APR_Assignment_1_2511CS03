# Heart Disease Prediction using Logistic Regression

This project implements **Logistic Regression** to predict whether a person has heart disease based on clinical features.  
The model is trained and evaluated on the **Heart Disease Dataset (UCI / Kaggle)**.  

---

## Project Overview

The notebook performs the following steps:

1. **Data Loading**  
   - Load `heart.csv` dataset using `pandas`.

2. **Exploratory Data Analysis (EDA)**  
   - Target distribution plot  
   - Correlation heatmap  
   - Histograms of feature distributions  

3. **Data Preprocessing**  
   - Check for missing values  
   - One-hot encoding for categorical variables (`cp`, `thal`, `slope`)  
   - Standardization of features  
   - Train-test split (80-20)

4. **Model Training**  
   - Logistic Regression model using **scikit-learn** (`LogisticRegression`)  
   - Trained on standardized features  

5. **Model Evaluation**  
   - Accuracy score  
   - Confusion matrix (visualized with heatmap)  
   - Classification report (precision, recall, F1-score)  
   - ROC Curve and AUC  

---

## Dataset

- Dataset: **Heart Disease Dataset**  
- Source: [Kaggle Link](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset)  
- Features include:  
  - `age`, `sex`, `cp` (chest pain type), `trestbps` (resting blood pressure), `chol` (cholesterol),  
  - `fbs` (fasting blood sugar), `restecg` (resting ECG results), `thalach` (max heart rate),  
  - `exang` (exercise-induced angina), `oldpeak`, `slope`, `ca`, `thal`, etc.  
- Target variable:  
  - `0 = No Heart Disease`  
  - `1 = Heart Disease`  

---

## Requirements

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

---

## Usage

1. Clone this repository or download the `.ipynb` notebook.  
2. Place `heart.csv` in the same directory as the notebook.  
3. Run the notebook step by step:  

```bash
jupyter notebook Heart_Disease_Prediction.ipynb
```

---

## Results

- **Accuracy:** ~83–86% (depending on train-test split)  
- **ROC AUC:** ~0.90  
- **Confusion Matrix:** Good balance between sensitivity and specificity  

Example Confusion Matrix:

```
[[20  4]
 [ 5 32]]
```

---

## Visualizations

1. Target distribution plot  
2. Feature correlation heatmap  
3. Histograms of features  
4. Confusion matrix heatmap  
5. ROC curve with AUC  

---

## Author

- Developed as part of **Advanced Pattern Recognition Assignment**  
- By JADHAV PRAFUL NAYAK  
