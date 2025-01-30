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

```
<key>EnvironmentVariables</key>
<dict>
    <key>OLLAMA_HOST</key>
    <string>0.0.0.0</string>
</dict>
```
1. Restart ollama via brew services ```brew services restart ollama```

On checking the open ports again it's now listed as desired TCP *:11434 (LISTEN)
Checking Tailscale admin page > machines (mac mini) > 'services' and port 11434 is now listed.


1. stop the ollama application;
1. run launchctl setenv OLLAMA_HOST "0.0.0.0"
1. restart ollama
1. check in ~/.ollama/logs to see if "Listening on [::]:11434" is in one of the log files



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