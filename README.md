
# MediBuddy Insurance Data Analytics

## Project Overview
This project analyzes insurance data to understand how age, gender,
BMI, smoking habits, dependents, and geographic region relate to
insurance charges.

## Objectives
- Analyze insurance charges across customer groups.
- Identify important factors associated with insurance charges.
- Build and evaluate machine learning models.
- Predict insurance charges using customer information.

## Dataset
The project uses two provided Excel datasets:
1. Insurance price data
2. Personal details data

Both datasets were merged using Policy no.

## Tools and Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Google Colab

## Machine Learning Results

| Model | MAE | RMSE | R2 Score |
|---|---:|---:|---:|
| Linear Regression | 4181.19 | 5796.28 | 0.7836 |
| Random Forest | 2559.90 | 4586.94 | 0.8645 |
| Tuned Random Forest | 2554.49 | 4426.74 | 0.8738 |

## Best Model
Tuned Random Forest achieved the highest test R2 score of 0.8738.

## Key Findings
- Smoking status was the strongest model feature.
- BMI and age also contributed to predictions.
- Gender and region had relatively low feature importance.
- Dependents showed an inconsistent relationship with charges.

## Conclusion
The analysis shows that customer characteristics can help explain
variation in insurance charges. The tuned Random Forest model
performed best among the evaluated models.

Note: These findings describe associations in the provided dataset
and should not be interpreted as proof of causation or as a
production-ready insurance pricing recommendation.
