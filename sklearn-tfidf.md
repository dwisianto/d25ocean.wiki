

- https://www.edwinwenink.xyz/posts/65-stemming_and_lemmatizing_with_sklearn_vectorizers/

### Precision Recall Curve

- https://stackoverflow.com/questions/70948850/how-to-get-the-threshold-from-a-specific-precision-and-recall
- https://www.kaggle.com/code/nicholasgah/optimal-probability-thresholds-using-pr-curve
- ad
```
import numpy as np
from sklearn.metrics import precision_recall_curve, f1_score

y_true = ...  # True labels
y_prob = ...  # Predicted probabilities

precision, recall, thresholds = precision_recall_curve(y_true, y_prob)
f1_scores = 2 * (precision * recall) / (precision + recall)
best_threshold = thresholds[np.argmax(f1_scores)]
```