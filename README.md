# Ordinal & Label Encoding in Scikit-Learn

A beginner-friendly Jupyter notebook showing how to convert **categorical data into numbers** so machine learning models can use it, using scikit-learn's `OrdinalEncoder` and `LabelEncoder`.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626)

---

## Overview

Machine learning models work with numbers, but real-world data is full of text categories such as `Poor / Average / Good` or `School / UG / PG`. This notebook shows how to encode such columns correctly, while respecting the natural order of the categories and avoiding data leakage.

## What the Notebook Covers

1. **Loading the data:** reading `customer.csv` with Pandas and dropping the unneeded leading columns.
2. **Train/test split:** 80/20 split of features and target.
3. **Ordinal Encoding (input features):** using `OrdinalEncoder` with an explicit category order:
   - Feature 1: `Poor` → `Average` → `Good`
   - Feature 2: `School` → `UG` → `PG`
4. **Label Encoding (target column):** using `LabelEncoder` to convert the output labels into numeric classes.
5. **Inspecting the learned mappings** with `categories_` and `classes_`.

## Key Takeaways

- Use **`OrdinalEncoder`** for **input features** that have a meaningful order, and define that order explicitly through the `categories` parameter so the numbers reflect it (e.g. Poor = 0, Average = 1, Good = 2).
- Use **`LabelEncoder`** only for the **target column**, not for input features.
- **Fit encoders on the training set only**, then transform both train and test sets, so no information leaks from the test data.

## Tech Stack

- Python
- NumPy
- Pandas
- scikit-learn

## Project Structure

```
.
├── day26_.ipynb      # Main notebook
├── customer.csv      # Dataset
└── README.md
```

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/RahulBhavsar7982/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Install the dependencies**
   ```bash
   pip install numpy pandas scikit-learn jupyter
   ```

3. **Launch the notebook**
   ```bash
   jupyter notebook day26_.ipynb
   ```

> **Note:** Make sure `customer.csv` is in the same folder as the notebook, and change the read path to `pd.read_csv('customer.csv')`.

## Author

**Rahul Bhavsar**
B.Sc. Computer Science student | Aspiring Data Scientist
GitHub: [@RahulBhavsar7982](https://github.com/RahulBhavsar7982)

## Next Steps

- Add One-Hot Encoding for nominal (unordered) categories
- Combine everything in a `ColumnTransformer` and `Pipeline`
- Train a model on the encoded data and evaluate it

---

If you found this useful, consider giving the repo a star.
