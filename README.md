# Task 1: Iris Flower Classification

This project trains and evaluates a machine-learning model that predicts an Iris flower species from its sepal and petal measurements.

## Dataset

Source: [Iris.csv on Kaggle](https://www.kaggle.com/datasets/saurabh00007/iriscsv)

The notebook first looks for `Iris.csv` next to itself. If it is not there, it downloads the public dataset with `kagglehub`. You can also download the CSV from Kaggle and place it beside the notebook. The `Id` column is discarded because it is only a row identifier.

## Run it

```bash
python -m pip install -r requirements.txt
jupyter notebook Task1_Iris_Classification.ipynb
```

Run all notebook cells from top to bottom. The notebook displays the test accuracy, a classification report, a confusion matrix, and an example prediction.

## Methods

- Stratified 80/20 train/test split, with a fixed random seed
- Random Forest classifier from scikit-learn
- Accuracy, precision, recall, F1-score, and confusion matrix for evaluation

The test set is held out from model training and is used only for evaluation.
