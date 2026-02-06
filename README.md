# bank_marketing_classification
Simple random forest model to predict if the product would be subscribed 

# DATA
https://archive.ics.uci.edu/dataset/222/bank+marketing

# Evaluation 
Accuracy: 0.9041
Precision: 0.6564
Recall: 0.3868
F1: 0.4868
|       | Predicted 0 | Predicted 1 |
|-------|------------|------------|
| True 0 | 11646      | 323        |
| True 1 | 978        | 617        |

# Accuracy = 90% that's a lot, Recall = 39% model poorly recognizes positive class, precision = 65% it's better but positive class accounts for 12%, hence that's strenght thesis that model poorly recognizes positive class. F1 is somewhere between precision and recall




| Var               | Importance |
|-------------------|------------|
| duration           | 0.263807   |
| balance            | 0.092664   |
| age                | 0.092436   |
| day                | 0.080685   |
| poutcome_success   | 0.050026   |
| pdays              | 0.038259   |
| campaign           | 0.038051   |
| previous           | 0.021525   |
| month_apr          | 0.012875   |
| housing_no         | 0.012637   |
#duration is the most important var, but it shouldn't be included in realistic model (Data leakage - if duration is 0 it's obviously 0 on predicted class)
# balance, age and day are the most important variables

#ROC curve and AUC could be helpful here, if AUC is higher than 0.7 model is better than random classification 
