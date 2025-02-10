
- https://github.com/DataOmbudsman/incdbscan
- 

```
from sklearn.feature_extraction.text import TfidfVectorizer

corpus = [
    "This is the first document.",
    "This document is the second document.",
    "And this is the third one.",
    "Is this the first document?",
]

vectorizer = TfidfVectorizer()
tfidf_matrix = vectorizer.fit_transform(corpus)
print(tfidf_matrix.toarray()
```

```
from sklearn.cluster import DBSCAN

dbscan = DBSCAN(eps=0.5, min_samples=2)
clusters = dbscan.fit_predict(tfidf_matrix)
print(clusters)
```

```
import numpy as np
unique_clusters = np.unique(clusters)
for cluster_id in unique_clusters:
    if cluster_id == -1:
        print("Outliers:")
    else:
        print(f"Cluster {cluster_id}:")
    for i, label in enumerate(clusters):
        if label == cluster_id:
            print(f"- {corpus[i]}")
```

