# Study Time and Academic Performance

## Research Question

Do students who spend more time studying each week
achieve higher final mathematics grades?

## Data Source

- Source: UCI Machine Learning Repository
- Dataset: Student Performance
- Author: Paulo Cortez (2008)
- URL: https://doi.org/10.24432/C5TG7T
- License: CC BY 4.0
- Dataset size: 395 students and 33 columns

## Cleaning Log

- Checked for missing values and duplicate records.
- No missing values or duplicates were found.
- Selected study time and final mathematics grades.
- Verified valid study-time categories and grade ranges.
- Converted study-time codes into readable labels.
- Retained all 395 records.

## Findings

| Weekly Study Time | Students | Average Grade |
|---|---:|---:|
| Less than 2 hours | 105 | 10.05 |
| 2–5 hours | 198 | 10.17 |
| 5–10 hours | 65 | 11.40 |
| More than 10 hours | 27 | 11.26 |

The Spearman correlation was approximately 0.105,
indicating a weak positive relationship.

### Average Grade by Study Time

![Average Grades](average_grades%20%281%29.png)

Students studying 5–10 hours achieved the highest
average final grade.

### Distribution of Final Grades

![Grade Distribution](grade_distribution%20%281%29.png)

Grades varied considerably across the dataset.

### Grade Distribution by Study Time

![Study Time Boxplot](study_time_boxplot%20%281%29.png)

The distributions overlap considerably, suggesting
that study time alone does not explain academic performance.

## Limitations

The dataset represents students from two Portuguese
schools. Other factors, such as attendance, motivation,
and prior knowledge, may influence academic performance.
Correlation does not prove causation.

## Conclusion

Students who studied more generally achieved slightly
higher grades. However, study time alone was not a
strong predictor of academic performance.

## How to Run

1. Open final_project.ipynb in Google Colab.
2. Download the dataset from the UCI source above.
3. Upload student+performance.zip to Colab.
4. Select Runtime > Run all.

## Ethics and AI Disclosure

The dataset is publicly available under CC BY 4.0.
No directly identifying student information was used.
ChatGPT assisted with code, cleaning, visualization,
report structure, and interpretation.
See the AI prompt log for details.
