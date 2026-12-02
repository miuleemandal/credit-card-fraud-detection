# Credit Card Fraud Detection

A machine learning project for detecting fraudulent credit card transactions using **Logistic Regression** and **under-sampling** to address severe class imbalance.

## Project Overview

Credit card fraud detection is a binary classification problem where fraudulent transactions are rare compared with normal transactions. This notebook explores the dataset, examines the class imbalance, creates a balanced sample using under-sampling, and trains a Logistic Regression classifier.

## Workflow

1. Load the credit card transaction dataset into a Pandas DataFrame.
2. Inspect the dataset and check for missing values.
3. Examine the distribution of normal and fraudulent transactions.
4. Separate normal (`Class = 0`) and fraudulent (`Class = 1`) transactions.
5. Apply under-sampling to create a balanced dataset.
6. Split the balanced dataset into training and testing data.
7. Train a Logistic Regression model.
8. Evaluate the model using training and test accuracy.

## Model

- **Algorithm:** Logistic Regression
- **Task:** Binary classification
- **Class 0:** Normal transaction
- **Class 1:** Fraudulent transaction
- **Imbalance handling:** Under-sampling of the majority class

## Dataset

The dataset is **not included in this repository**.

The original notebook expects the dataset at:

`/content/creditcard.csv`

This path is suitable for Google Colab after uploading the dataset to the Colab runtime.

Do not commit the dataset to GitHub unless you have confirmed that you are allowed to redistribute it.

## Requirements

Install the required Python packages with:

```bash
pip install -r requirements.txt
```

The notebook can be opened with Jupyter Notebook/JupyterLab or imported into Google Colab.

## Running in Google Colab

1. Open `Credit_Card_Fraud_Detection.ipynb` in Google Colab.
2. Upload the required `creditcard.csv` dataset to the Colab runtime.
3. Run the notebook cells from top to bottom.

## Important Limitations

This repository reflects the original notebook approach. In particular:

- Under-sampling is performed before the train/test split.
- The notebook primarily evaluates the classifier using accuracy.
- Under-sampling discards many normal transactions.
- Fraud detection is a highly imbalanced problem, so accuracy alone is not sufficient for production evaluation.
- This project is a learning/portfolio project and is not a production fraud-detection system.

## Possible Improvements

Future versions could include:

- Precision, recall, and F1-score
- Confusion matrix
- ROC-AUC / PR-AUC
- Cross-validation
- Class-weighted models
- SMOTE or other imbalance-handling techniques
- Threshold tuning
- Comparison with tree-based models
- A reproducible training pipeline
- Deployment as an API

## Author

**Miulee Mandal**

B.Tech in Computer Science & Engineering
