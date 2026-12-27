# Online Shoppers Purchasing Intention Prediction

Predicts whether a shopping website visit will end in a purchase.

## Dataset
UCI Online Shoppers Purchasing Intention: 12,330 sessions (12,205 after removing duplicates).
https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset

File used: online_shoppers_intention.csv (from the UCI zip)

## Steps
Cleaning, exploratory analysis, feature engineering, class imbalance handling
(class weights for Logistic Regression and Random Forest, PR-AUC for selection),
tuning, evaluation and model saving.

## Results
| Model | Cross-validation PR-AUC |
|---|---|
| Logistic Regression | 0.648 |
| Random Forest | 0.722 |
| Gradient Boosting (best) | 0.742 |

Test set: Precision 0.71, Recall 0.64, F1 0.67, ROC-AUC 0.937, PR-AUC 0.745

## Key factors
PageValues is by far the strongest, followed by Month, total time on site,
exit rates and bounce rates.

## Suggestions to improve conversions
- Guide visitors towards high-value pages, such as popular products and offers.
- Improve pages where many visitors leave.
- Plan campaigns around months with higher purchase rates.
- Give returning visitors reminders or offers, and test whether they help.

## Limitation
PageValues is closely linked to completed purchases and may not be known early in a visit.

## Run
Open shoppers.ipynb and run all cells.