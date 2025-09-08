# Diabetes-Prediction-ML

This is one of the projects I completed in my GTC Machine Learning course. The task was to build a model that can predict if a person has diabetes or not based on certain medical tests.

File: diabetes.csv

Target column: Outcome (1 = Diabetic, 0 = Non-Diabetic)

What I Did;

Phase 1: Data Exploration

Reviewed the dataset shape and basic statistics.

Verified how many people are diabetic and how many are not.

Made notes on how factors like glucose and BMI are related to diabetes.

Phase 2: Preprocessing

Split data into training set and test set.

Normalized the features to make them in the same range.

Phase 3: Modeling

Applied Logistic Regression → Accuracy ~71%

Applied Random Forest → Accuracy ~76%

Random Forest was better, so I utilized it as the final model.

Phase 4: Prediction Function

Wrote a function that takes new patient information and will make predictions on whether they are diabetic or not.

Added interactive input so you can put in your own values in Colab and see the result.
