# Business findings

## Model selection and evaluation

The corrected notebook uses day-first parsing for the source timestamps and evaluates the complete 85,907-row dataset. The target is At-Risk = 1 for CSAT scores 1–3 and Satisfied = 0 for scores 4–5.

Logistic Regression was selected using training-only cross-validation At-Risk F1 (0.3423), narrowly ahead of Random Forest (0.3359). This selection criterion focuses on the At-Risk class rather than overall accuracy.

### Random holdout

| Model | CV At-Risk F1 | Accuracy | At-Risk precision | At-Risk recall | At-Risk F1 | Macro F1 | ROC-AUC | Average precision |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Logistic Regression (selected) | 0.3423 | 0.6169 | 0.2459 | 0.5730 | 0.3442 | 0.5368 | 0.6432 | 0.2720 |
| Random Forest | 0.3359 | 0.6624 | 0.2591 | 0.4970 | 0.3406 | 0.5569 | 0.6443 | 0.2818 |

The selected Logistic Regression model's rounded class report:

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Satisfied | 0.87 | 0.63 | 0.73 | 14,168 |
| At-Risk | 0.25 | 0.57 | 0.34 | 3,014 |
| Accuracy | — | — | 0.62 | 17,182 |

### Chronological holdout

The model family was tuned on the earlier chronological training segment only. Training-segment cross-validation At-Risk F1 was 0.3652. The untouched later-period test results were:

| Metric | Result |
|---|---:|
| Accuracy | 0.6191 |
| At-Risk precision | 0.1944 |
| At-Risk recall | 0.5140 |
| At-Risk F1 | 0.2821 |
| Macro F1 | 0.5114 |
| ROC-AUC | 0.6218 |
| Average precision | 0.2144 |

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Satisfied | 0.88 | 0.64 | 0.74 | 14,680 |
| At-Risk | 0.19 | 0.51 | 0.28 | 2,502 |
| Accuracy | — | — | 0.62 | 17,182 |

## What the results mean

- **Limited precision for the At-Risk class.** Random-holdout precision is 0.2459: roughly one in four flagged interactions is actually At-Risk at the default threshold. The remainder would create false alerts.
- **Moderate recall.** Random-holdout recall is 0.5730, meaning the model identifies about 57% of actual At-Risk cases.
- **Weaker later-period performance.** Chronological At-Risk F1 falls from 0.3442 to 0.2821; precision falls to 0.1944 and recall to 0.5140. This is a warning about temporal generalisation.
- **Accuracy alone is misleading.** Satisfied interactions are the majority class, so accuracy does not adequately describe performance on the operationally important At-Risk class.

A human-review workflow would need to account for the volume of false alerts. The threshold should be selected only after specifying review capacity and the relative cost of missed At-Risk interactions versus unnecessary reviews.

## Feature interpretation

The top absolute Logistic Regression coefficient magnitudes include issue-subcategory indicators (including Technician Visit, Seller Cancelled Order and Return request), customer-city indicators and issue-category indicators. Absolute coefficient magnitude does not provide direction: inspect the signed coefficient before saying whether a category is associated with higher or lower predicted At-Risk probability. Coefficients are not causal effects, and rare or correlated categories may have unstable estimates.

## Limitations and next steps

- The data is a short historical snapshot from 2023 and may not represent current operations.
- The chronological holdout is a useful stress test, but the earlier training segment uses stratified cross-validation rather than rolling-origin time-series cross-validation.
- Feature availability and event-time semantics require confirmation with the source system.
- Low At-Risk precision implies a potentially high false-alert workload.
- Coefficients and observational associations do not establish causality.
- This is an offline portfolio prototype, not a deployed customer decision system.

Recommended next steps are to validate on longer and more recent data, inspect signed coefficients and category sample sizes, assess calibration and threshold trade-offs, and evaluate any proposed operational intervention through controlled experiments.
