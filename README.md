**Zomato Restaurant Review Analysis**

This project performs sentiment analysis on Zomato restaurant reviews to classify them as positive (1.0) or negative (0.0). By leveraging Natural Language Processing (NLP) techniques, the goal is to build a model that can accurately understand and categorize customer feedback.

**Model Performance**

The machine learning model was trained and evaluated on a dataset of Zomato reviews. The final performance metrics provide a clear picture of its effectiveness in classifying sentiment.

**Confusion Matrix**

The confusion matrix shows a detailed breakdown of correct and incorrect predictions.

**Predicted Negative (0)	Predicted Positive (1)**

Actual Negative (0)	56 (TN)	46 (FP)

Actual Positive (1)	12 (FN)	86 (TP)

**Export to Sheets**

True Positives (TP): 86 - Correctly identified positive reviews.

True Negatives (TN): 56 - Correctly identified negative reviews.

False Positives (FP): 46 - Incorrectly identified negative reviews as positive.

False Negatives (FN): 12 - Incorrectly identified positive reviews as negative.

**Key Metrics**

The overall performance is summarized by the following metrics:

**Accuracy:** 71%

The model correctly classifies the sentiment of a review 71% of the time.

**Classification Report**

This report gives a granular view of the model's performance for each class.

**Class	Precision	Recall	F1-Score	Support**

Negative (0.0)	0.82	0.55	0.66	102

Positive (1.0)	0.65	0.88	0.75	98

**Export to Sheets**

Analysis of Results 

Negative Reviews (Class 0.0): The model has high precision (0.82), meaning when it predicts a review is negative, it is very likely to be correct. However, its recall is lower (0.55), indicating it misses identifying almost half of the actual negative reviews.

Positive Reviews (Class 1.0): The model excels at finding positive reviews, with a high recall of 0.88. This means it successfully identifies 88% of all genuinely positive reviews. Its precision is moderate (0.65), suggesting that it sometimes misclassifies negative reviews as positive.

**Technologies Used**

Python

Pandas for data manipulation

NLTK for natural language processing tasks

Scikit-learn for model building and evaluation



