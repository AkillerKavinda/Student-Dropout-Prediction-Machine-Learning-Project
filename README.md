# Student Dropout Prediction - Machine Learning Project

This project uses machine learning to predict student academic outcomes. The model predicts whether a student is likely to pass or fail based on academic activity, engagement, and performance-related data.

Key steps include data loading, data inspection, exploratory data analysis, feature engineering, model training, model comparison, hyperparameter tuning, model evaluation, and final model saving.

Multiple classification models were trained and compared to find the best-performing model for student outcome prediction.

## Project Structure

```text
Student-Dropout-Prediction-Machine-Learning-Project/
│
├── Data/
│   └── student_dataset.xlsx
│
├── Models/
│   ├── feature_columns.pkl
│   ├── final_gradient_boosting_model.pkl
│   └── scaler.pkl
│
└── Notebooks/
    └── analysis.ipynb
```

## What I Did

- Loaded the student dataset from an Excel file.
- Checked the dataset shape, columns, data types, missing values, and duplicates.
- Performed exploratory data analysis using charts.
- Checked the target variable distribution.
- Analyzed numerical features using histograms, boxplots, and a correlation heatmap.
- Created new date-based features from the enrollment date.
- Prepared the data for machine learning.
- Split the data into training and testing sets.
- Scaled the features using `StandardScaler`.
- Trained multiple classification models.
- Compared the models using accuracy, precision, recall, and F1 score.
- Selected Gradient Boosting as the best model.
- Tuned the Gradient Boosting model using GridSearchCV.
- Created model comparison charts.
- Created a confusion matrix for the final model.
- Created ROC curves for the models.
- Checked feature importance for the final Gradient Boosting model.
- Saved the final model, scaler, and feature columns using Joblib.

## Models Trained

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- K-Nearest Neighbors
- Support Vector Machine
- Naive Bayes

## Model Performance

Gradient Boosting gave the best performance before tuning.

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Gradient Boosting | 0.931 | 0.943 | 0.953 | 0.948 |
| Random Forest | 0.923 | 0.934 | 0.950 | 0.942 |
| Logistic Regression | 0.917 | 0.920 | 0.958 | 0.938 |
| Naive Bayes | 0.905 | 0.904 | 0.958 | 0.930 |
| Decision Tree | 0.906 | 0.930 | 0.927 | 0.929 |
| KNN | 0.873 | 0.862 | 0.961 | 0.909 |
| SVM | 0.659 | 0.659 | 1.000 | 0.794 |

## Final Model Outcome

After hyperparameter tuning, the final Gradient Boosting model achieved:

- Test Accuracy: `0.931`
- Best Cross-Validation F1 Score: `0.9468`

### Classification Report

| Class | Precision | Recall | F1 Score | Support |
|---|---:|---:|---:|---:|
| Pass | 0.91 | 0.88 | 0.90 | 341 |
| Fail | 0.94 | 0.96 | 0.95 | 659 |

### Confusion Matrix

| Actual / Predicted | Pass | Fail |
|---|---:|---:|
| Pass | 301 | 40 |
| Fail | 29 | 630 |

## Best Parameters

The best Gradient Boosting parameters were:

```text
learning_rate: 0.05
max_depth: 3
min_samples_leaf: 4
min_samples_split: 10
n_estimators: 150
```

## Feature Importance

The most important features in the final model were:

1. `completion_rate`
2. `login_frequency`
3. `last_activity_days_ago`
4. `exam_season`
5. `forum_posts_count`

## Final Saved Files

The final saved files are stored in the `Models` folder:

- `final_gradient_boosting_model.pkl`
- `scaler.pkl`
- `feature_columns.pkl`

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook
