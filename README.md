# Student Exam Score Prediction

## Aim
To predict a student's exam score using factors such as hours studied, attendance, parental involvement, and access to resources.

## Dataset
6,607 student records with 20 columns, including Hours_Studied, Attendance, Sleep_Hours, Previous_Scores, Motivation_Level, and Exam_Score.

## Process
- C1: Problem definition
- C2: Data loading and understanding
- C3: Exploratory Data Analysis
- C4: Data Cleaning
- C5: Feature Preparation
- C6: Model Training
- C7: Model Evaluation and Interpretation
- C8: Conclusion and Recommendations

## Results
| Model | MAE | RMSE | R2 |
|---|---|---|---|
| Linear Regression | 0.45 | 1.8 | 0.77 |
| Random Forest | 1.18 | 2.23 | 0.647 |

Linear Regression was selected as the final model.

## Key Findings
- Attendance and hours studied increase exam scores.
- Low access to resources and low parental involvement reduce scores by about 2 marks.
- Internet access and positive peer influence help students perform better.

## Tools Used
Python, Pandas, Matplotlib, Seaborn, Scikit-learn, Google Colab
