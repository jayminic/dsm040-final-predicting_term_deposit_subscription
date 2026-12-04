# Predicting Term Deposit Subscription: Bank Marketing

Which customers are most likely to say yes to a bank's term deposit offer, and how can a bank find more of them without wasting calls?

## The business question
A Portuguese bank recorded 41,188 telemarketing contacts. Only about 11% ended in a subscription, so a model that always predicts "no" is already 89% accurate. Accuracy alone is therefore a poor measure of success, and this project asks what actually helps a bank find the customers who say yes.

## Approach
- Compared five models: K-Nearest Neighbours, Decision Tree, Random Forest, AdaBoost and a Multilayer Perceptron
- Excluded call duration, because it is only known after the call ends and would make results unrealistically optimistic (data leakage)
- Validated with stratified cross-validation, then tuned the strongest models
- Tested class weighting and decision-threshold adjustment to improve detection of subscribers
- Evaluated final configurations once on an untouched held-out test set

## Key findings
| Configuration | ROC-AUC | Recall | Precision |
|---|---|---|---|
| Baseline Random Forest | 0.780 | 0.298 | 0.583 |
| Tuned Random Forest (default threshold) | 0.810 | 0.219 | 0.715 |
| Class-weighted Random Forest | 0.812 | 0.594 | 0.475 |
| Threshold-adjusted Random Forest | 0.810 | 0.598 | 0.468 |

## So what
Tuning improved how well the model ranks customers, but it did not find more subscribers at the default threshold. The biggest practical gain came from changing how the model treats the minority class: class weighting or a lower decision threshold lifted the share of real subscribers found from 22% to about 59%. The cost is lower precision, meaning more wasted calls. Which setting is best depends on the bank's cost of a missed customer against the cost of an extra call.

## Limitations
- Historical data from one bank, so results show associations, not causes, and may not transfer to other banks or periods
- The choice between the weighted and threshold-adjusted models was informed by the test set, so it would need confirming on new data before any real use

## Tools
Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Jupyter Notebook

## Data
UCI Bank Marketing dataset (Moro, Cortez and Rita, 2014), `bank-additional-full.csv`. The notebook downloads it automatically.
