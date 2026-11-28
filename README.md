# Customer Satisfaction Analytics & At-Risk Prediction

A customer-support analytics and machine-learning project examining patterns associated with customer satisfaction and evaluating whether information available at ticket intake can help identify interactions at risk of receiving a low CSAT score.

> **Project status:** Retrospective analysis · Offline ML prototype  
> **Data period:** 28 July 2023 – 31 August 2023  
> **Dataset:** 85,907 support interactions · 20 columns

## Business problem

Customer-support organisations need to understand where poor customer experiences occur and whether interactions that may lead to low satisfaction can be identified early enough for a team to review them.

**Business question:** Can information available when a customer-support issue is reported help identify interactions that may eventually receive a low CSAT score?

The intended use is a human-reviewed prioritisation queue. The model is not intended to automate customer treatment or replace support-team judgement.

## Dataset and target

The dataset contains 85,907 rows and 20 columns, covering 28 July 2023 to 31 August 2023. It includes support channel, issue taxonomy, customer and product context, timestamps, support personnel attributes and CSAT scores.

The source CSV is **not included in the current repository tree**. See [data/README.md](data/README.md) for instructions. Do not redistribute the source data unless its licence and permissions explicitly allow it.

The CSAT score is grouped into a binary target:

| Class | CSAT scores | Target |
|---|---:|---:|
| Satisfied | 4–5 | 0 |
| At-Risk | 1–3 | 1 |

At-Risk is the positive class throughout tuning and evaluation.

## Analytical workflow

1. Business understanding and target definition.
2. Dataset inspection, timestamp validation and data-quality audit.
3. Exploratory analysis across business dimensions and ticket timing.
4. Statistical tests for selected group differences and categorical associations.
5. Intake-time feature engineering.
6. Leakage-aware preprocessing using scikit-learn pipelines.
7. Model development with Logistic Regression and Random Forest; optional XGBoost experiment.
8. Training-only cross-validation for model selection.
9. Random and chronological holdout evaluation.
10. Model interpretation, business considerations and limitations.

## Prediction-time design and leakage controls

The primary modelling scenario is **ticket intake**. The model is designed to use information plausibly available when an issue is reported.

The following fields are excluded because they may only become available after intake or after the interaction:

- `issue_responded` and response-time measures
- `Survey_response_Date`
- `Customer Remarks`
- `connected_handling_time`
- CSAT score and target-derived fields
- Direct personnel identifiers

This is a conservative modelling choice. Exact event-time semantics and feature availability must be confirmed with the source system before operational use.

Imputation, scaling and categorical encoding are implemented inside scikit-learn `Pipeline` and `ColumnTransformer` objects. Model selection uses cross-validation within the training partition; the random holdout is reserved for final evaluation.

## Models and validation

The notebook evaluates Logistic Regression and Random Forest, with XGBoost as an optional experiment when installed. Hyperparameter selection uses F1 for the At-Risk class (class 1).

- **Stratified random holdout:** estimates performance when training and test records are sampled from the same historical period.
- **Chronological holdout:** trains on earlier interactions and evaluates on a later period. The selected model family is tuned using only the earlier chronological training segment.

The source data covers only a little over one month, so chronological validation is a limited stress test rather than proof of long-term stability.

## Results

The following results are from the corrected full-data notebook run. Both test holdouts contain 17,182 records. The chronological split sorts timestamped interactions and uses the earlier 80% for training and the later 20% for testing.

### Training-only cross-validation and random holdout

Model selection was based on mean cross-validation F1 for the At-Risk class within the random training partition. Logistic Regression was selected (0.3423), narrowly ahead of Random Forest (0.3359).

| Model | Best CV At-Risk F1 | Random-holdout accuracy | At-Risk precision | At-Risk recall | At-Risk F1 | Macro F1 | ROC-AUC | Average precision |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Logistic Regression | **0.3423** | 0.6169 | 0.2459 | 0.5730 | **0.3442** | 0.5368 | 0.6432 | 0.2720 |
| Random Forest | 0.3359 | 0.6624 | 0.2591 | 0.4970 | 0.3406 | 0.5569 | 0.6443 | 0.2818 |

The selected Logistic Regression classification report on the untouched random holdout:

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Satisfied | 0.87 | 0.63 | 0.73 | 14,168 |
| At-Risk | 0.25 | 0.57 | 0.34 | 3,014 |
| **Accuracy** | — | — | **0.62** | **17,182** |
| Macro average | 0.56 | 0.60 | 0.54 | 17,182 |
| Weighted average | 0.76 | 0.62 | 0.66 | 17,182 |

Random Forest has higher accuracy and slightly higher At-Risk precision on this holdout, but Logistic Regression was selected because its training-only cross-validation At-Risk F1 was higher. The difference is small; this is not evidence that Logistic Regression is universally superior.

### Chronological holdout

The Logistic Regression model family was tuned using only the earlier chronological training segment. Its training-segment cross-validation At-Risk F1 was **0.3652**. Evaluation on the untouched later-period holdout produced:

| Metric | Result |
|---|---:|
| Accuracy | 0.6191 |
| At-Risk precision | 0.1944 |
| At-Risk recall | 0.5140 |
| At-Risk F1 | 0.2821 |
| Macro F1 | 0.5114 |
| ROC-AUC | 0.6218 |
| Average precision | 0.2144 |

Class-level chronological results:

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Satisfied | 0.88 | 0.64 | 0.74 | 14,680 |
| At-Risk | 0.19 | 0.51 | 0.28 | 2,502 |
| **Accuracy** | — | — | **0.62** | **17,182** |
| Macro average | 0.54 | 0.58 | 0.51 | 17,182 |
| Weighted average | 0.78 | 0.62 | 0.67 | 17,182 |

### Interpretation

The selected model reaches an At-Risk F1 of 0.3442 on the random holdout, but its precision is only 0.2459. This means that most interactions flagged as At-Risk are false alerts. Recall is 0.5730, so the model identifies a little over half of the actual At-Risk interactions at the default classification threshold.

On the later chronological holdout, At-Risk precision falls to 0.1944 and recall to 0.5140, with F1 declining to 0.2821. This weaker later-period result warns that patterns learned from earlier records may not generalise consistently even across this short historical window.

For a human-review workflow, the low precision could create a substantial false-alert workload. Whether the trade-off is acceptable depends on review-team capacity and the relative cost of missed At-Risk cases versus unnecessary alerts. Threshold selection should be evaluated separately against explicit operational assumptions.

**These metrics are exploratory portfolio results, not evidence of production readiness.**

## Feature interpretation

The selected Logistic Regression model's top absolute coefficient magnitudes include issue-subcategory indicators (such as Technician Visit, Seller Cancelled Order and Return request), along with customer-city and issue-category indicators. These are model coefficients after preprocessing, not normalized importance percentages. Coefficient magnitude alone does not show whether a feature increases or decreases At-Risk probability; the signed coefficient must also be inspected.

These coefficients describe predictive associations, not causal drivers. Rare categories and correlated predictors can also produce unstable estimates, so category-level interpretation should be checked against sample counts and coefficient direction before operational conclusions are drawn.

## Business considerations

- Assess whether support teams could review the volume of false alerts.
- Choose a decision threshold based on review capacity and the cost of missed At-Risk cases.
- Investigate channel and issue-category patterns using group sizes and rates together.
- Validate time-based patterns on longer and more recent data.
- Confirm that every model feature is available at the intended prediction moment.
- Evaluate operational interventions through controlled experiments rather than inferring causality from observational patterns.

## Limitations

- The dataset is a short historical snapshot from 2023 and may not represent current operations.
- Event-time semantics and production feature availability require confirmation.
- At-Risk precision is low, indicating a substantial false-positive burden.
- Chronological performance is weaker than desirable for a dependable operational alerting system.
- Feature importance and statistical associations do not establish causality.
- This is an offline prototype; it does not include a deployed prediction API, live data integration, monitoring, access controls or production governance.

## Repository structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
├── notebooks/
│   └── customer_satisfaction_analysis.ipynb
├── docs/
│   ├── data_dictionary.md
│   └── methodology.md
└── reports/
    └── business_findings.md
```

## Setup and reproducibility

**Requirements:** Python 3.10 or later, Jupyter support, and the source CSV.

Clone the repository:

```bash
git clone https://github.com/preethipalanisamy12-source/customer-satisfaction-analysis-ml.git
cd customer-satisfaction-analysis-ml
```

Create and activate a virtual environment:

```bash
python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# Windows Command Prompt
.venv\Scripts\activate.bat

# macOS / Linux
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Place the dataset at:

```text
data/Customer_support_data.csv
```

Open `notebooks/customer_satisfaction_analysis.ipynb`, select the project virtual environment as the notebook kernel, and run the notebook from top to bottom.

The notebook saves a fitted pipeline locally under `models/` when the final export cell is executed. Generated model artifacts and source data are excluded from Git by `.gitignore`.

## Future work

- Obtain a longer, more recent observation window and repeat chronological validation.
- Confirm feature availability and event-time definitions with the data owner.
- Investigate probability calibration and decision-threshold selection using review-capacity assumptions.
- Analyse error patterns by channel and issue category with adequate sample sizes.
- Evaluate model stability and subgroup disparities before any operational use.
- Test process interventions through controlled experiments.
- Consider a monitored human-review workflow only after further validation.

---

## Responsible use

This project is for educational and portfolio demonstration. Predictions should not be used to deny, delay or restrict customer support. Any real-world use would require stronger validation, documented feature availability, privacy and fairness review, human oversight and ongoing performance monitoring.
