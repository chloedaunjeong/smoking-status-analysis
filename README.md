# Smoking Status and Health Indicators

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/chloedaunjeong/smoking-status-analysis/blob/main/smoking_status_analysis.ipynb)

A statistical analysis of health check-up data that asks one question: **do smokers and non-smokers differ in measurable health indicators, and which differences actually matter?** This was the first mini project in a healthcare AI developer program.

## Why it matters

Asking people directly whether they smoke is unreliable, because many under-report. If routine check-up indicators differ in a consistent way, they can help flag likely smokers for prevention-focused health programs.

## Data

- 7,000 health check-up records with a smoking label (6,794 after cleaning)
- 16 indicators, including age, height, weight, BMI, fasting blood glucose, blood pressure, triglycerides, total, HDL and LDL cholesterol, hemoglobin, serum creatinine and liver enzymes

## Approach

1. **Cleaning.** Checked types and summary statistics, handled missing values by meaning (median, mode or group mean depending on the variable), and removed outliers with the IQR rule (206 rows, 2.9%).
2. **Feature engineering.** Added BMI category (underweight to class 3 obesity) and age band columns.
3. **Exploration.** Univariate and bivariate analysis with box plots, histograms and a correlation heatmap.
4. **Hypothesis testing.** Wrote H₀ and H₁ for each indicator, then chose the test to fit the data:
   - t-test for BMI, fasting glucose and LDL
   - Mann-Whitney U test for triglycerides, which are not normally distributed
   - Chi-square test for BMI category against smoking status
5. **Application.** Turned the findings into a simple rule-based score that estimates smoking likelihood from a person's indicators and prints matching health recommendations.

## Key findings

| Indicator | Result | Practical meaning |
|---|---|---|
| Triglycerides | Largest difference, p ≈ 3.8e-98 | Strong link with smoking |
| Fasting glucose | About 4.9 higher in smokers, p < 0.05 | Meaningful metabolic difference |
| BMI | Significant, but only about 0.93 apart | Limited practical effect |
| LDL cholesterol | Significant, but only about 2.95 apart | Statistically real, clinically small |
| BMI category | Significant association (chi-square) | Smoking share rises with obesity class |

**Takeaway:** smoking was linked more to metabolic markers (glucose and triglycerides) than to body weight. A small p-value does not mean a large effect, so I report the size of each difference alongside its significance.

## Limitations

- This is an observational analysis. It shows association, not causation.
- The rule-based score is an interpretable demonstration, not a validated screening tool.

## Tools

Python, Pandas, NumPy, SciPy (t-test, Mann-Whitney U, chi-square), Matplotlib, Seaborn, Google Colab
