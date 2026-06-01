# Iris Flower Classification 🌸

> Classifies iris flowers into 3 species (Setosa, Versicolor, Virginica) 
> based on sepal and petal measurements using supervised ML.

## Problem
Given 4 measurements of an iris flower, predict which of the 3 species it belongs to.
A classic multi-class classification problem — great for learning how different 
ML algorithms compare on the same dataset.

## Dataset
- Source: [Kaggle — saurabh00007/iriscsv](https://www.kaggle.com/datasets/saurabh00007/iriscsv)
- 150 samples | 4 features | 3 balanced classes (50 each)
- No missing values

## What I Did
- Performed EDA with pairplots and correlation heatmap
- Preprocessed: dropped Id column, label-encoded target, applied StandardScaler
- Trained and compared 3 models: Logistic Regression, Decision Tree, Random Forest
- Evaluated using accuracy, classification report, and confusion matrix
- Saved best model using joblib

## Results
| Model               | Test Accuracy |
|---------------------|---------------|
| Logistic Regression | ~93%          |
| Decision Tree       | ~90%          |
| Naive bayes         | ~96%          |

## How to Run
pip install -r requirements.txt
# Then open the notebook in Jupyter

## What I Learned
- How data leakage happens and why you must fit the scaler only on training data
- Why classification_report gives more insight than accuracy alone
- How pairplots can reveal class separability before building any model
