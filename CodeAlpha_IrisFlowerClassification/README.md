# Iris Flower Classification

A machine learning project that classifies Iris flowers into three species (setosa, versicolor and virginica) from their sepal and petal measurements. It compares three scikit-learn models: SVM, Decision Tree and Gradient Boosting.

## Dataset

The notebook reads `Iris.csv`, which has 150 rows, 50 for each species, with no missing values.

**Download:** [Iris dataset on Kaggle](https://www.kaggle.com/datasets/saurabh00007/iriscsv)

| Column | Description |
|---|---|
| `Id` | Row number (not used for training) |
| `SepalLengthCm` | Sepal length in cm |
| `SepalWidthCm` | Sepal width in cm |
| `PetalLengthCm` | Petal length in cm |
| `PetalWidthCm` | Petal width in cm |
| `Species` | Target: the flower species |

## Workflow

1. **Data checks:** data types, duplicates, null values, summary statistics and class counts.
2. **Visualization:** a Seaborn pair plot colored by species.
3. **Preparation:** drop `Id` and `Species` from the features, split the data 80/20 (`random_state=42`), and standardize with `StandardScaler` fitted on the training set only.
4. **Training and evaluation:** accuracy, classification report and confusion matrix for each model.
5. **Cross-validation:** stratified 5-fold, with scaling inside a pipeline.
6. **Prediction:** classify three new flowers with the SVM model.

## Results

| Model | Test accuracy | 5-fold average |
|---|---|---|
| SVM | 100% | 96.0% |
| Decision Tree | 100% | 95.3% |
| Gradient Boosting | 100% | 95.3% |

The test set has only 30 flowers, so the cross-validation average (about 95–96%) is the more reliable estimate.

**Final model:** SVM, which had the highest average. The difference is very small and does not show that SVM is clearly better than the other two.

`Id` is excluded because the data is sorted by species, so the row number would reveal the answer (data leakage).

## Getting Started

### Requirements

- Python 3
- pandas, scikit-learn, matplotlib, seaborn
- Jupyter Notebook

### Installation

```bash
pip install pandas scikit-learn matplotlib seaborn notebook
```

### Run

Put `Iris.csv` in the same folder as the notebook, then run:

```bash
jupyter notebook Irish_flower.ipynb
```

Run the cells from top to bottom.

## Example Predictions

| Sepal length | Sepal width | Petal length | Petal width | Predicted species |
|---|---|---|---|---|
| 5.1 | 3.5 | 1.4 | 0.2 | Iris-setosa |
| 6.0 | 2.9 | 4.5 | 1.5 | Iris-versicolor |
| 6.7 | 3.0 | 5.2 | 2.3 | Iris-virginica |
