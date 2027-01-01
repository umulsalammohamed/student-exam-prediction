# Student Exam Score Prediction

## Aim
To predict a student's exam score using factors such as hours studied, attendance, parental involvement, and access to resources, so teachers can give extra support early. This links to SDG 4: Quality Education.

## Dataset
6,607 student records with 20 columns, including Hours_Studied, Attendance, Sleep_Hours, Previous_Scores, Motivation_Level, and Exam_Score.
Source: Kaggle - Student Performance Factors dataset.

## Process
- C1: Problem and Setup
- C2: Load and Inspect
- C3: Exploratory Data Analysis (EDA)
- C4: Data Cleaning
- C5: Feature Preparation
- C6: Model Training
- C7: Model Evaluation and Interpretation
- C8: Test the Model on One Student
- C9 and C10: Evaluation and Baseline Comparison
- Stretch Tasks S1-S5
- Recommendations and Limitation

## Results
| Model | MAE | RMSE | R2 |
|---|---|---|---|
| Linear Regression | 0.45 | 1.8 | 0.77 |
| Random Forest | 1.18 | 2.23 | 0.647 |

Linear Regression was selected as the final model. A simple guess using the average score gave MAE 2.82, so my model is better by 2.37 marks.

## Key Findings
- Attendance (0.58) and Hours_Studied (0.45) are the strongest numeric predictors.
- Attendance and hours studied increase exam scores.
- Low access to resources and low parental involvement reduce scores by about 2 marks.
- Positive peer influence, internet access, and living near school also help.
- Sleep_Hours has almost no correlation with Exam_Score.

## C8: Test on One Student
Actual score was 65 and the model predicted 64.53, an error of less than 0.5 marks.

## Stretch Tasks
- S1 The other kind of model: Grouped students into "needs support" (below 65) or not. Decision Tree accuracy was 0.84.
- S2 Two models: Random Forest MAE 1.18, worse than Linear Regression MAE 0.45 on the same split, so I kept Linear Regression.
- S3 Learning or memorising: Training MAE 0.5 and test MAE 0.45 are very close, so the model is not overfitting.
- S4 Which mistakes matter: Precision 0.66, recall 0.48. It missed 142 students who needed support, which is worse because those students may not get help.
- S5 Is it fair: Average error 0.49 for Female students and 0.42 for Male students. The difference is small.

## Recommendations
1. Support attendance and study time.
2. Provide learning resources and internet access to students who lack them.
3. Encourage parental involvement and positive peer study groups.
4. Identify students predicted to score low early and give them extra support.

## Limitation
A few very high-scoring students were under-predicted. Do not trust the model for very high-scoring students, because it under-predicts scores of 80-98.
