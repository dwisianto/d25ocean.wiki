

- https://radimrehurek.com/gensim/similarities/docsim.html
- 
- [SparseMatrixSim](https://radimrehurek.com/gensim/similarities/docsim.html#gensim.similarities.docsim.SparseMatrixSimilarity)
- [Cosine Similarity](#cosine-similarity)

#### Dictionary

- Dictionary Update
- https://github.com/piskvorky/gensim/issues/1178

#### Okapi

```
from gensim.corpora import Dictionary
from gensim.models import TfidfModel, OkapiBM25Model
from gensim.similarities import SparseMatrixSimilarity
from gensim.test.utils import common_texts as corpus

dictionary = Dictionary(corpus)  # fit dictionary
query_model = TfidfModel(dictionary=dictionary, smartirs='bnn')  # enforce binary weights
document_model = OkapiBM25Model(dictionary=dictionary)  # fit bm25 model

bow_corpus = [dictionary.doc2bow(line) for line in corpus]  # convert corpus to BoW format
bm25_corpus = document_model[bow_corpus]
index = SparseMatrixSimilarity(bm25_corpus, num_docs=len(corpus), num_terms=len(dictionary),normalize_queries=False, normalize_documents=False)

query = 'graph trees computer'.split()  # make a query
bow_query = dictionary.doc2bow(query)
bm25_query = query_model[bow_query]
similarities = index[bm25_query]  # calculate similarity of query to each doc from bow_corpus
```

# Cosine Similarity

- https://github.com/beekbin/bert-cosine-sim
- https://stackoverflow.com/questions/41105806/is-it-possible-to-use-kdtree-with-cosine-similarity
- https://github.com/yueyu1030/COSINE
- https://github.com/nwojke/cosine_metric_learning
- https://github.com/brohrer/sharpened-cosine-similarity
- https://github.com/sergeio/text_clustering
- https://github.com/sergeio/text_clustering
- https://github.com/swapnilg915/cosine_similarity_using_embeddings
- https://github.com/wrathematics/coop
- https://github.com/katsura-jp/pytorch-cosine-annealing-with-warmup
- 

## Triangle Inequality

$d(x,y) < d(x,z) + d(y,z)$

A dissimilarity measure $d(x,y)$ that satisfies the triangle inequality 
$d(x,y) ≤d(x,z) + d(z,y)$ for any z.
Intuitively, this is the requirement that the direct path from x to y is the shortest, and any detour over another point z is at least as long. 

