
- https://github.com/DataOmbudsman/incdbscan
- https://stackoverflow.com/questions/58602494/how-does-cosine-metric-works-in-sklearns-clustering-algorithoms


TF-IDF Vectorization: The text documents are first processed using TF-IDF to convert them into numerical vectors. TF-IDF measures the importance of words in a document relative to a collection of documents (corpus). It assigns higher weights to words that are frequent in a document but rare in the corpus, and lower weights to common words. Scikit-learn's TfidfVectorizer can be used for this purpose.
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

    DBSCAN Clustering: DBSCAN (Density-Based Spatial Clustering of Applications with Noise) is a clustering algorithm that groups together data points that are closely packed together, marking as outliers points that lie alone in low-density regions. It requires two parameters: eps (the maximum distance between two samples for them to be considered as in the same neighborhood) and min_samples (the minimum number of samples in a neighborhood for a point to be considered as a core point). 

```
from sklearn.cluster import DBSCAN

dbscan = DBSCAN(eps=0.5, min_samples=2)
clusters = dbscan.fit_predict(tfidf_matrix)
print(clusters)
```

Interpretation: The fit_predict method returns an array of cluster labels, where -1 indicates noise or outliers. Documents with the same cluster label are considered to be semantically similar based on their TF-IDF representations. 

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

