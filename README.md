# Placement Predictor

Predicts whether a student will get placed based on academic and personal profile using Random Forest classification.

## Dataset

- **Source:** [Factors Affecting Campus Placement – Kaggle](https://www.kaggle.com/datasets/benroshan/factors-affecting-campus-placement)
- **Rows:** 215
- **Features used:** CGPA, degree percentage, work experience, specialization, and more

## What I did

- Loaded and explored the dataset
- Dropped irrelevant columns (salary, serial number)
- Encoded categorical columns using LabelEncoder
- Trained a Random Forest classifier
- Evaluated using Accuracy and Classification Report
- Plotted feature importance to show which factors matter most

## Results

| Metric            | Score |
| ----------------- | ----- |
| Accuracy          | 86.05 |
| F1 Score (Placed) | 0.90  |

## Feature Importance

Top factors affecting placement (from the model):

- CGPA
- Degree percentage
- Work experience

## How to run

```
pip install -r requirements.txt
```

Then open `placement_predictor.ipynb` and run all cells.

## Libraries used

- pandas
- scikit-learn
- matplotlib
- seaborn
