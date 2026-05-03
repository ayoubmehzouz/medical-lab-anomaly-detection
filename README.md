# Medical Laboratory Anomaly Detection using Machine Learning

## Overview

This project focuses on the automatic detection of abnormal medical laboratory panels using Machine Learning.

The objective is to predict whether a biological laboratory panel is **normal** or **abnormal** based on numerical lab test results.

The project includes:

- Exploratory Data Analysis (EDA)
- Class imbalance analysis
- Model comparison
- Class imbalance handling
- Stratified cross-validation
- Final model selection
- Feature importance analysis
- Prediction on new biological panels

---

## Dataset Description

The dataset contains three medical laboratory panels:

### 1. Renal Panel

This panel evaluates kidney function and electrolyte balance.

Main variables:

- Anion Gap
- Bicarbonate
- Chloride
- Creatinine
- Potassium
- Sodium
- Urea Nitrogen

### 2. Hepatic Panel

This panel evaluates liver function.

Main variables:

- Alanine Aminotransferase (ALT)
- Albumin
- Alkaline Phosphatase
- Asparate Aminotransferase (AST)
- Bilirubin, Total

### 3. CBC Panel

This panel corresponds to a complete blood count.

Main variables:

- Hematocrit
- Hemoglobin
- MCH
- MCHC
- MCV
- Platelet Count
- RDW
- Red Blood Cells
- White Blood Cells

---

## Target Variable

The target variable is:

```text
is_outlier
```

It indicates whether a biological panel is considered abnormal.

```text
0 = Normal
1 = Abnormal
```

---

## Project Workflow

1. Introduction
2. Dataset description
3. Exploratory Data Analysis
4. Class imbalance analysis
5. Model comparison
6. Stratified cross-validation
7. Final model selection
8. Feature importance analysis
9. Prediction on new biological panels
10. Limitations and future work
11. Conclusion

---

## Exploratory Data Analysis

The EDA includes:

- Distribution of observations by panel
- Distribution of the target variable
- Percentage of anomalies per panel
- Missing values analysis
- Boxplots comparing normal and abnormal cases
- Correlation matrices
- Feature-level analysis for each biological panel

The EDA showed that the dataset is highly imbalanced, with abnormal cases representing only a small percentage of the observations.

---

## Class Imbalance Handling

Several techniques were tested:

- `class_weight`
- `class_weight + SMOTE`
- `SMOTE + Undersampling`

The best global strategy was `class_weight`, because it provided strong performance while preserving the original medical data without generating synthetic patient records.

---

## Models Tested

The following models were evaluated:

- XGBoost
- LightGBM
- Random Forest
- Gradient Boosting
- AdaBoost

---

## Evaluation Metrics

Because the dataset is highly imbalanced, accuracy alone is not sufficient.

The following metrics were used:

- Accuracy
- Precision for the abnormal class
- Recall for the abnormal class
- F1-score for the abnormal class
- ROC-AUC
- PR-AUC

The main focus was on F1-score, recall, and PR-AUC.

---

## Stratified Cross-Validation

A stratified cross-validation was performed to confirm the stability of the best models.

The selected models for final validation were:

- XGBoost + class_weight
- LightGBM + class_weight
- Random Forest + class_weight

---

## Final Models

| Panel | Final Model | Imbalance Method |
|---|---|---|
| Renal Panel | XGBoost | class_weight |
| Hepatic Panel | XGBoost | class_weight |
| CBC Panel | Random Forest | class_weight |

---

## Feature Importance

Important variables identified during the project include:

### Renal Panel

- Creatinine
- Urea Nitrogen
- Potassium
- Anion Gap

### Hepatic Panel

- AST
- ALT
- Bilirubin, Total

### CBC Panel

- RDW
- White Blood Cells
- Hemoglobin
- Hematocrit

---

## Prediction on New Biological Panels

The final models can predict whether a new biological panel is normal or abnormal.

The prediction function returns:

- Predicted class
- Probability of anomaly
- Decision threshold used

Example output:

```python
{
    "prediction": "Anormal",
    "probability_anomaly": 0.87,
    "threshold_used": 0.62
}
```

---

## Recommended Repository Structure

```text
medical-lab-anomaly-detection/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── projet_bilans.ipynb
│
├── reports/
│   ├── rapport_bilans_avec_figures.pdf
│   └── rapport_bilans_avec_figures.docx
│
├── models/
│   ├── renal_final_model.pkl
│   ├── hepatic_final_model.pkl
│   └── cbc_final_model.pkl
│
├── data/
│   └── README.md
│
└── images/
    └── figures/
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/medical-lab-anomaly-detection.git
cd medical-lab-anomaly-detection
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Activate it on Linux/macOS:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## How to Run

Open the notebook:

```bash
jupyter notebook notebooks/projet_bilans.ipynb
```

Or with JupyterLab:

```bash
jupyter lab
```

---

## Data Privacy Notice

The original medical dataset is not included in this repository for privacy and confidentiality reasons.

The expected file is:

```text
bilans_complets.xlsx
```

It should contain three Excel sheets:

- `renal_panel`
- `hepatic_panel`
- `cbc_panel`

---

## Limitations

- The number of abnormal cases is small.
- Some panels show instability because of the low number of anomalies.
- The models are trained separately for each biological panel.
- The results should not be interpreted as a medical diagnosis.
- Clinical validation is required before real-world use.

---

## Future Work

- Hyperparameter tuning with GridSearchCV or Optuna
- SHAP-based interpretability
- Patient-level train/test split using `subject_id`
- Integration of temporal information
- Deployment with Streamlit or Flask
- External validation on another dataset

---

## Conclusion

This project demonstrates that Machine Learning models can assist in detecting abnormal biological laboratory panels.

The best results were obtained using:

- XGBoost with class_weight for Renal and Hepatic panels
- Random Forest with class_weight for the CBC panel

The project provides a complete pipeline from EDA to final prediction, with careful handling of class imbalance and model validation.
