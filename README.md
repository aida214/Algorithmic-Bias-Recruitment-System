# Evaluating Algorithmic Bias and Fairness in AI-Based Recruitment Systems

## Project Overview

This project investigates algorithmic bias in AI-based recruitment systems using a synthetic dataset of 10,000 candidates. It examines whether machine learning models reproduce existing biases related to gender and race and evaluates different strategies to reduce unfair outcomes.

The study focuses on balancing prediction performance, fairness, transparency and ethical responsibility in automated candidate screening.

## Objectives

- Identify existing biases in candidate suitability scores.
- Compare three machine learning models.
- Evaluate four bias mitigation strategies.
- Measure the trade-off between prediction performance and fairness.
- Assess the reliability of fairness results.
- Explore the ethical implications of AI-based recruitment.

## Dataset

The project uses the **Synthetic E-Recruitment Dataset**, containing 10,000 candidate records.

The dataset includes:

- Work experience
- Skills
- Education level
- Location
- Preferred work mode
- Gender
- Race
- Candidate suitability score

**Dataset source:** [Synthetic E-Recruitment Dataset](https://github.com/luizelemesmo/erecruitment-fairness-dataset)

## Machine Learning Models

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

## Bias Mitigation Strategies

1. **Baseline:** Training models using all available features.
2. **Remove Sensitive Attributes:** Excluding gender and race from model inputs.
3. **Reweighing:** Assigning weights to training samples to reduce bias.
4. **Threshold Adjustment:** Applying group-specific selection thresholds to improve fairness.

Combining three models with four strategies resulted in **12 experimental runs**.

## Evaluation Metrics

### Prediction Performance

- R² Score
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- Accuracy
- Precision
- Recall
- F1 Score

### Fairness Metrics

- Impact Ratio
- Demographic Parity Difference
- Equal Opportunity Difference

An impact ratio of **0.8 or higher** was used as the fairness threshold.

## Key Findings

- The dataset contained significant differences in suitability scores across demographic groups.
- Baseline models reproduced existing biases.
- Removing sensitive attributes improved fairness but reduced prediction performance.
- Reweighing provided limited fairness improvement.
- Threshold adjustment improved fairness while preserving regression performance.
- Only two out of twelve experimental runs satisfied the impact ratio threshold for both gender and race.

### Best Performing Fairness Strategy

Linear Regression with Threshold Adjustment achieved the best balance among the evaluated runs.

| Metric | Result |
|---|---:|
| R² Score | 0.759 |
| F1 Score | 0.615 |
| Gender Impact Ratio | 0.92 |
| Race Impact Ratio | 0.83 |
| Worst Impact Ratio | 0.83 |

Repeated experiments showed a five-split average worst impact ratio of 0.77, indicating that fairness performance was not consistently above the required threshold.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- SciPy
- Jupyter Notebook
- Google Colab

## Repository Structure

The project is intended to be organised as follows:

```text id="p7a2a"
├── data/
│   └── biased_10k.csv
├── notebooks/
│   └── Bias_Fairness_Candidate_Screening.ipynb
├── results/
│   └── graphs/
├── report/
├── presentation/
└── README.md
```

## How to Run the Project

### 1. Clone the repository

```bash id="e4n9bq"
git clone https://github.com/aida214/Algorithmic-Bias-Recruitment-System.git
```

### 2. Install dependencies

```bash id="a6j3s8"
pip install pandas numpy scikit-learn matplotlib scipy
```

### 3. Run the notebook

Open the Jupyter Notebook in Google Colab or Jupyter Notebook and execute the cells in sequence.

### 4. Trello
https://trello.com/invite/b/6b2f99a4a552fcbdd2aeaed4/ATTI74325771765f457edcc6210a146e72e9AAC44F1E/bias-and-fairness-in-candidate-screening

### 5. Dashboard
https://aida214.github.io/Algorithmic-Bias-Recruitment-System/

## Ethical Considerations

This project examines AI fairness from the perspective of professional responsibility, including:

- Algorithmic discrimination
- Privacy and confidentiality
- Transparency and explainability
- Accountability
- Human oversight
- Responsible AI development

The developed models are intended for educational and research purposes only and should not be used for actual hiring decisions.

## Authors

**Aiyda Syed and Farwa Eeman**

BS Data Science – Semester V  
Institute of Management Sciences (IMSciences), Peshawar, Pakistan

**Course:** Professional Practices  
**Instructor:** Dr. Arbab Waseem Abbas  
**Year:** 2026
