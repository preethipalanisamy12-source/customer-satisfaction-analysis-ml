# Data dictionary

The source CSV contains 20 fields. The following summary groups the fields by their role in the analysis.

| Field | Description / use |
|---|---|
| `Unique id` | Interaction-level identifier; not used as a predictive feature |
| `channel_name` | Support channel; categorical predictor |
| `category` | Broad issue category; categorical predictor |
| `Sub-category` | More specific issue type; categorical predictor |
| `Customer Remarks` | Free-text customer comment; excluded from the intake-time model because timing may be post-intake |
| `Order_id` | Order identifier; excluded from predictive features |
| `order_date_time` | Order timestamp; used to derive order age at issue reporting when parseable |
| `Issue_reported at` | Issue-reported timestamp; used to derive intake-time calendar features and chronological validation |
| `issue_responded` | Response timestamp; excluded from primary intake-time model |
| `Survey_response_Date` | Survey date; excluded from primary intake-time model |
| `Customer_City` | Customer city; categorical predictor |
| `Product_category` | Product category; categorical predictor |
| `Item_price` | Item price; numeric predictor |
| `connected_handling_time` | Handling-time measure; excluded because it may be available only after intake |
| `Agent_name` | Agent identifier; excluded from primary model |
| `Supervisor` | Supervisor identifier; excluded from primary model |
| `Manager` | Manager identifier; excluded from primary model |
| `Tenure Bucket` | Agent tenure grouping; not used in the primary intake-time feature set |
| `Agent Shift` | Agent shift; not used in the primary intake-time feature set |
| `CSAT Score` | Satisfaction score; used only to define the target |

## Target encoding

- CSAT 1–3 → `At-Risk = 1`
- CSAT 4–5 → `Satisfied = 0`

## Data-use note

The source contains customer/order context and free-text remarks. Do not redistribute the CSV or publish customer-level records unless the original data-use permissions explicitly allow it.
