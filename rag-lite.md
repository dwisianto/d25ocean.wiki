# RAG

- 10_rag_papers_you_should_read_from_february_2025
  - https://www.reddit.com/r/Rag/comments/1j4r4wj/10_rag_papers_you_should_read_from_february_2025/
- https://github.com/Emissary-Tech/legit-rag
- https://www.reddit.com/r/Rag/
- https://www.reddit.com/r/DSPy/
- https://github.com/NirDiamant/RAG_Techniques
- https://github.com/FutureClubNL/RAGMeUp
- https://github.com/ZhengRui/minRAG
- GraphRAG
  - https://github.com/gusye1234/nano-graphrag
  - https://github.com/circlemind-ai/fast-graphrag
  - https://github.com/neo4j/neo4j-graphrag-python
  - https://github.com/karthik-codex/Autogen_GraphRAG_Ollama?tab=readme-ov-file
- DiffBot
  - https://github.com/neo4j-labs/llm-graph-builder
  - https://neo4j.com/labs/genai-ecosystem/llm-graph-builder/

## LLamaIndex

- https://docs.llamaindex.ai/en/stable/
- https://pypi.org/project/llama-index/
- https://docs.llamaindex.ai/en/stable/understanding/putting_it_all_together/q_and_a/#semantic-search

```
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader

documents = SimpleDirectoryReader("data").load_data()
index = VectorStoreIndex.from_documents(documents)
query_engine = index.as_query_engine()
response = query_engine.query("What did the author do growing up?")
print(response)
```