# Encoding-Through-Machine-learning
# Data Encoding Techniques

This notebook demonstrates various data encoding techniques commonly used in machine learning preprocessing, along with examples using `scikit-learn` and `category_encoders` libraries.

## Table of Contents
1.  [Introduction to Encoding](#introduction-to-encoding)
2.  [Label Encoding](#label-encoding)
3.  [One-Hot Encoding](#one-hot-encoding)
4.  [Ordinal Encoding](#ordinal-encoding)
5.  [Binary Encoding](#binary-encoding)
6.  [Target Encoding (Mention)](#target-encoding)

## 1. Introduction to Encoding
Data encoding is the process of converting categorical data into a numerical format that can be understood and processed by machine learning algorithms. This notebook covers several popular encoding methods.

## 2. Label Encoding
*   **Concept**: Assigns a unique integer to each category based on alphabetical order. Suitable for ordinal data but can introduce artificial ordering for nominal data.
*   **Library**: `sklearn.preprocessing.LabelEncoder`
*   **Example Cells**: `RJkXjlsuVakT`, `WrplbKshXpP0`, `tFFFQLmDbRdJ`
*   **Demonstrates**: Encoding a list of colors and the 'loan_intent' column from the `loan_data.csv` dataset.

## 3. One-Hot Encoding
*   **Concept**: Converts categorical variables into a binary vector representation. Each category becomes a new column, and a '1' indicates the presence of that category, while '0' indicates absence. Suitable for nominal data to avoid artificial ordering.
*   **Library**: `sklearn.preprocessing.OneHotEncoder`
*   **Example Cells**: `Eo35OmN9YmJX`, `7gAlDmDzZrXO`
*   **Demonstrates**: Encoding a list of colors into binary vectors.

## 4. Ordinal Encoding
*   **Concept**: Assigns integer values to categories based on their inherent order or rank. Requires predefined order of categories.
*   **Library**: `sklearn.preprocessing.OrdinalEncoder`
*   **Example Cells**: `U-bFDNU4bs0-`
*   **Demonstrates**: Encoding 'small', 'medium', 'large' based on their order.

## 5. Binary Encoding
*   **Concept**: A hybrid approach that combines aspects of one-hot encoding and ordinal encoding. Categories are first converted to integers, then those integers are converted into binary code, and each bit of the binary code creates a new column.
*   **Library**: `category_encoders.BinaryEncoder`
*   **Example Cells**: `ciDXWaM-Tor5`, `okud6yYaQLA3`, `vJ3tOz5vSaJS`, `clTKvxQgXKjr`
*   **Demonstrates**: Encoding city names and the 'id' column from `Encoding Data.csv`.

## 6. Target Encoding (Mention)
*   **Concept**: Replaces a categorical feature with the mean of the target variable for that category. Can be powerful but prone to overfitting without proper regularization.
*   **Example Cell**: `eVQ-Rk14XYey` (Conceptual mention).

## Datasets Used:
*   `loan_data.csv`: Used to demonstrate Label Encoding on the 'loan_intent' column.
*   `Encoding Data.csv`: Used to demonstrate Binary Encoding on the 'id' column.
*   `titanic` dataset (from seaborn): Loaded but not explicitly used for encoding demonstrations in the provided cells.

---
