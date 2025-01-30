## OLLAMA

- https://github.com/ollama/ollama/issues/3581
- ls ~/.ollama
- update environment variable in:
```
/opt/homebrew/opt/ollama/homebrew.mxcl.ollama.plist
```
1. Check open ports with lsof -i -P | grep LISTEN
In my case ollama was listed as TCP localhost:11434 (LISTEN)
instead of the desired TCP *:11434 (LISTEN)
1. update the homebrew.mxcl.ollama.plist:
```
    nano /opt/homebrew/opt/ollama/homebrew.mxcl.ollama.plist
```

## LightRAG

- https://www.youtube.com/watch?v=5EmRZcJIfnw
- https://github.com/HKUDS/LightRAG
- https://github.com/HKUDS/minirag
- https://github.com/gusye1234/nano-graphrag


## vision language model

- https://wenhuchen.github.io/index.html
- longrag

- https://github.com/trustgraph-ai/trustgraph
- https://github.com/FutureClubNL/RAGMeUp
- https://baseai.dev/learn/configure-pipe

- https://github.com/vectara/hallucination-leaderboard