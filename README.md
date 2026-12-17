# Tabular ML: Feature Engineering

Predicting Dota 2 match outcomes from player and hero data. The notebook covers data cleaning, joins, exploratory analysis and feature engineering across 7.65 million player records.

**[Open the notebook](dota2_feature_engineering.ipynb)**

The notebook includes:

- Checks for missing values, duplicates and unusual records across the source tables.
- Team-level aggregations, date features and hero composition encoding.
- Trends and weighted integrals of gold and experience advantage series.
- Linear models, feature selection and hyperparameter tuning with Optuna.

Uses pandas, NumPy, scikit-learn, Optuna, Matplotlib and Seaborn.

Based on [Homework 3: Feature Engineering](https://github.com/esokolov/ml-course-hse/blob/master/2025-fall/homework-practice/homework-practice-03-features.ipynb) from [Evgeny Sokolov's Machine Learning course at HSE](https://github.com/esokolov/ml-course-hse), completed in 2025. This is a loose English translation of the original Russian assignment and solution, with the saved outputs kept as they were.
