# ML Lab Notebooks

Jupyter notebooks for all ML lab programs. Each notebook is self-contained and ready to run.

## How to use

> **Only edit the `# ── DATASET CONFIGURATION ──` cell** in each notebook. Everything else runs automatically.

## Notebooks

| File | Lab | Algorithm | Default Dataset |
|------|-----|-----------|----------------|
| `Lab03_Linear_Regression.ipynb` | Lab 3/4 | Simple LR + Multi-Linear Regression | Diabetes (sklearn) |
| `Lab04_Logistic_Regression.ipynb` | Lab 5 | Logistic Regression + ROC Curve | Breast Cancer (sklearn) |
| `Lab05_Decision_Tree.ipynb` | Lab 3 | ID3 (Classification) + CART (Regression) | Iris, Breast Cancer, California Housing, Diabetes |
| `Lab06_KNN.ipynb` | Lab 6 | KNN Classification + KNN Regression | Sugar DB + Metal Rod (inline) |
| `Lab07_SVM.ipynb` | Lab 7 | SVM + Hyperplane Visualization | Breast Cancer (sklearn) |
| `Lab08_Random_Forest.ipynb` | Lab 8 | Random Forest Ensemble | California Housing (sklearn) |
| `Lab09_Boosting.ipynb` | Lab 9 | AdaBoost (Boosting Ensemble) | California Housing → binary |
| `Lab10_KMeans.ipynb` | Lab 10 | K-Means Clustering + Elbow Method | Iris (sklearn) |
| `Lab11_PCA.ipynb` | Lab 11 | PCA Dimensionality Reduction | Breast Cancer (sklearn) |

## Swapping the dataset

Each notebook has two options in the config cell:

```python
# OPTION A: sklearn built-in dataset (default — works out of the box)
from sklearn.datasets import load_iris
dataset = load_iris()
X = dataset.data
y = dataset.target

# OPTION B: your own CSV file (uncomment and fill in)
# import pandas as pd
# df = pd.read_csv('your_file.csv')
# X  = df[['col1','col2',...]].values
# y  = df['target'].values
```

## Requirements

```
numpy
pandas
matplotlib
scikit-learn
jupyter
```

Install with:
```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```
