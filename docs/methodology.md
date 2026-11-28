# Methodology

## Business framing

The project treats customer-support satisfaction as an early-warning problem. The modelling use case is ticket-intake prioritisation for human review, not automated customer treatment.

## Target construction

- **At-Risk (1):** CSAT scores 1, 2 or 3.
- **Satisfied (0):** CSAT scores 4 or 5.

At-Risk is the positive class for cross-validation, precision, recall and F1.

## Timestamp handling

Source timestamps in `Issue_reported at` and `order_date_time` use day/month/year formatting and are parsed with `dayfirst=True`. The notebook reports parse rates and raises an error if fewer than 95% of issue-report timestamps parse successfully.

## Prediction-time feature contract

The primary scenario is ticket intake. Candidate features are:

- Numeric: item price, issue report hour, issue report day of week, issue report month, and order age at issue reporting.
- Categorical: channel, issue category, issue subcategory, customer city and product category.

Post-intake or potentially post-outcome fields are excluded from the primary model, including customer remarks, response-time information, survey-response date, connected handling time, direct personnel identifiers and target-derived fields. The timing of each feature should be validated against the originating operational system before any real use.

## Preprocessing

Preprocessing is fitted inside scikit-learn pipelines to avoid fitting imputation, scaling or encoding parameters on validation/test rows:

- Numeric: median imputation with missingness indicators, followed by standardisation.
- Categorical: most-frequent imputation, followed by one-hot encoding with infrequent categories grouped using a minimum frequency threshold.

## Model development and evaluation

Logistic Regression and Random Forest are compared using stratified cross-validation on the random training partition. Model selection optimises At-Risk F1. A separate chronological holdout sorts interactions by issue-report timestamp, trains on the earlier 80%, and evaluates on the later 20%. Hyperparameter selection for this temporal experiment is restricted to the earlier segment, using stratified cross-validation within that segment.

This is not rolling-origin time-series cross-validation. The data covers a short historical window, so performance should not be assumed to generalise to current operations.

## Interpretation and responsible use

Coefficient magnitudes and group-level patterns are predictive/observational associations, not causal effects. Low precision implies false-alert workload. Threshold selection should depend on explicit review capacity and the relative cost of false positives and false negatives. Human review, longer-horizon validation, privacy review and operational feature validation are prerequisites for any real-world pilot.
