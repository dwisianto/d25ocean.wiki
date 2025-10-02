Welcome to the d25ocean wiki!

- Claude Code
  - https://www.llamaindex.ai/blog/adding-document-understanding-to-claude-code
- Bedrock Converse
  - https://aws.plainenglish.io/from-struggling-with-pdfs-to-smooth-sailing-how-claudes-converse-api-in-aws-bedrock-can-save-your-8ad4b563a299
- vec db
  - https://www.reddit.com/r/Rag/comments/1ntdgsd/youre_in_an_ai_engineering_interview_and_they_ask/
  - https://github.com/aws-samples/sample-bedrock-converse-api
- 2025-09-27
  - txtUnd
    - https://docs.aws.amazon.com/nova/latest/userguide/prompting-text-understanding.html
  - StructOut
    - https://docs.aws.amazon.com/nova/latest/userguide/prompting-structured-output.html
- Summarization
  - https://arxiv.org/abs/2310.10570
  - https://github.com/kyaiooiayk/Awesome-LLM-Large-Language-Models-Notes

- war_and_peace
  - https://www.reddit.com/r/ayearofwarandpeace/
- knowledge-graph-evaluation
https://github.com/NVIDIA/GenerativeAIExamples/tree/main/community/knowledge_graph_rag
https://developer.nvidia.com/blog/insights-techniques-and-evaluation-for-llm-driven-knowledge-graphs/
- ollama knowledge-base
https://blog.greenflux.us/building-a-knowledge-graph-locally-with-neo4j-and-ollama/

- https://neo4j.com/blog/knowledge-graph/rdf-vs-property-graphs-knowledge-graphs/?utm_source=GSearch&utm_medium=PaidSearch&utm_campaign=CTAMER_CRSearch_SRNAEast_Non-Brand_DSA&utm_content=PCCoreDB_SCCoreBrand_Misc&utm_term=&gad_source=1&gad_campaignid=20973570601&gclid=CjwKCAjwobnGBhBNEiwAu2mpFFA5TVK2iOEY9J0HnzJqbURIvEZoRzXKA3hmjvL0edAPKwBhaDpByhoC82wQAvD_BwE

- https://www.llamaindex.ai/blog/customizing-property-graph-index-in-llamaindex
- https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html
- prompt generator
- https://github.com/promptslab
- https://github.com/aws-samples/claude-prompt-generator
- https://inflection.ai/about
- https://www.youtube.com/watch?v=f84n5oFoZBc

- Grading By Judge

- [llms_grading_other_llms](https://www.reddit.com/r/LocalLLaMA/comments/1j1npv1/llms_grading_other_llms/)
![llm_grading_llm](https://github.com/user-attachments/assets/35eadc45-a71f-449a-a360-36f7ecfb7606)


- https://opensemanticsearch.org/
- agentic 
  - bedrock https://www.anthropic.com/engineering/building-effective-agents
  
- question-answering
  - https://arxiv.org/html/2503.19213v1
- compression
  - https://github.com/Huzaifa785/context-compressor
- Reasoning
  - https://www.youtube.com/watch?v=ebnX5Ur1hBk&t=3376s
- NPM certificates
- https://github.com/npm/npm/issues/5789
- Cypher
  - https://github.com/aplbrain/grand-cypher

- Chain of Agents
  - https://huggingface.co/blog/Kseniase/coa-and-co-rag
  - https://github.com/rudrankriyam/Chain-of-Agents
- docling-embedding-search-chat
  - https://github.com/daveebbelaar/ai-cookbook
  - https://lancedb.github.io/lancedb/embeddings/
  - https://github.com/lancedb/vectordb-recipes/tree/main
  - https://huggingface.co/sentence-transformers
  - https://arxiv.org/pdf/2002.05202
  - https://github.com/OSU-NLP-Group/HippoRAG
- docling - [markitdown](https://github.com/microsoft/markitdown) - textract - 
    - https://github.com/pymupdf/RAG/blob/main/pymupdf4llm/pymupdf4llm/helpers/pymupdf_rag.py
  - https://www.arxiv.org/abs/2504.02304
  - https://www.timescale.com/blog/document-loading-parsing-and-cleaning-in-ai-applications#extracting-text-from-the-web
  - Deduction-Projection Estimators.
  - https://github.com/PolBaladas/torsimany?tab=readme-ov-file
- https://castle.princeton.edu/the-7-levels-of-ai/
  - https://ankitmaloo.com/bitter-lesson/
  - https://dl.acm.org/doi/pdf/10.1145/3637528.3671542
- dash
  - https://stackoverflow.com/questions/73505769/is-it-possible-to-register-dash-pages-from-an-external-module
- dash-chat
  - https://pypi.org/project/dash-chat/
- Complete minimal example
  - Minimum Valuable Protoype
  - https://brainly.com/question/23563336
  - https://www.algebra.com/algebra/homework/Polynomials-and-rational-expressions/Polynomials-and-rational-expressions.faq.question.280398.html
- https://en.wikipedia.org/wiki/Overlapping_markup
  - https://pittsburgh-neh-institute.github.io/Institute-Materials-2017/schedule/week_2/lmnl_syntax.html
- Awesome Github Page
  - https://www.levels.fyi/heatmap/
- Python Package
  - https://github.com/MichaelKim0407/tutorial-pip-package
- [digital_ocean](https://www.digitalocean.com/)
  - [login](https://cloud.digitalocean.com/login)
- Startup
  - [samaya-ai](https://samaya.ai/about/)
- logging
```
import os
import logging
import datetime

log_dir_clean = True
log_file_dir = __file__ +"_log"
log_dir_clean_lst = [os.remove(os.path.join(log_file_dir,f)) for f in os.listdir(log_file_dir) if log_dir_clean]
os.makedirs(log_file_dir, exist_ok=True)
log_file = f"{log_file_dir}/log_{datetime.datetime.now().strftime('%Y%m%d_%H%M%S')}.log.txt"
logging.basicConfig(
    filename=log_file,
    level=logging.DEBUG,  # Set the minimum logging level
    filemode='w',        # 'w' to overwrite, 'a' to append
    format='%(asctime)s - %(levelname)s - %(message)s'
)
```
- misc
  - [mac-benchmarks](https://browser.geekbench.com/mac-benchmarks)

### Inspiration

- Text Splitting
```
paragraphs = text.splitlines()
for paragraph in paragraphs:
    if paragraph:  # Skip empty lines
        print(paragraph)
```

- Matching
  - https://en.wikipedia.org/wiki/Approximate_string_matching
  - https://chenli.ics.uci.edu/research/
  - https://flamingo.ics.uci.edu/releases/4.0/
  - https://stackoverflow.com/questions/17740833/checking-fuzzy-approximate-substring-existing-in-a-longer-string-in-python
  - https://stackoverflow.com/questions/72017146/how-to-get-all-fuzzy-matching-substrings-between-two-strings-in-python
- Sentiment Analysis
  - https://github.com/yangheng95/OmniGenBench/tree/master/omnigenome
  - https://github.com/yangheng95/PyABSA
- https://github.com/AndrewNgo-ini/agentic_rag
  - A fully custom chatbot built with Agentic RAG (Retrieval-Augmented Generation), combining OpenAI models with a local knowledge base for accurate, context-aware, and explainable responses. Features a lightweight, dependency-free frontend and a streamlined FastAPI backend for complete control and simplicity. 


### March

- [dspy.ai](https://dspy.ai/) - [dspy](https://github.com/stanfordnlp/dspy)
  - litellm: [7907](https://github.com/stanfordnlp/dspy/issues/7907)
  - [273](https://github.com/stanfordnlp/dspy/issues/273)
  - sqlite-error:[7825](https://github.com/stanfordnlp/dspy/issues/7825)
```
mixtral = dspy.OpenAI(
    model="mistralai/Mixtral-8x7B-Instruct-v0.1",
    max_tokens=250,
    model_type="chat",
    api_key=os.environ["TOGETHER_API_KEY"],
    api_base="https://api.together.xyz/v1",
)

dspy.settings.configure(lm=mixtral)
```

# 2025-03-16

- https://leanaileaderboard.com/
- dspy
  - [AdalFlow](https://github.com/SylphAI-Inc/AdalFlow)
- flow
  - https://www.sylph.ai/
  - https://github.com/zou-group/textgrad
  - [issues91](https://github.com/zou-group/textgrad/issues/91)
- text-grad
  - https://python-chess.readthedocs.io/en/latest/index.html#
  - https://github.com/microsoft/LMOps/blob/main/prompt_optimization/README.md
  - https://github.com/microsoft/LMOps/blob/main/prompt_optimization/README.md
  - https://github.com/UCSB-NLP-Chang/TextGrad
  - https://github.com/hishamalyahya/semantic_backprop
  - https://www.reddit.com/r/ArtificialInteligence/comments/1dosxxo/textgrad_controlling_llm_behavior_via_text/


### 2025-03-22


- Promp
  - https://github.com/microsoft/PromptWizard/
- Grad
  - https://github.com/breandan/picograd
  - https://github.com/karpathy/micrograd
  - https://github.com/tinygrad/tinygrad
  - https://github.com/tinygrad/teenygrad
- Wikipedia
  - https://github.com/wikipedia2vec/wikipedia2vec
  - https://arxiv.org/abs/1812.06280
  - https://cookbook.openai.com/examples/embedding_wikipedia_articles_for_search
  - https://www.kaggle.com/code/pritishmishra/gpt-training-on-wikipedia-dataset-from-scratch
  - https://github.com/MauroAndretta/WikiRag
  - https://github.com/DOsinga/wiki_import
- fine-tuning LLMs
  - I've watched many videos on fine-tuning LLMs this week, but these three stood out the most. If you have time for just one, watch the first one—it covers everything you need to know about fine-tuning and merging models.
  - Video 1: Everything You Need to Know About Fine-tuning and Merging LLMs – A deep dive into fine-tuning techniques like LoRA, QLoRA, PPO, and DPO, presented by Maxime Labonne. Link: https://lnkd.in/gWgebS8Y
  - Video 2: LoRA & QLoRA Fine-tuning Explained In-Depth – A detailed breakdown of LoRA vs. full-parameter fine-tuning and key hyperparameters.
Link: https://lnkd.in/g3zAuuJB
  - Video 3: Fine-tuning Large Language Models (LLMs) | w/ Example Code – A hands-on walkthrough with Python code examples.
Link: https://lnkd.in/gH35hX2q

### 2025-03-27

- rag
  - https://github.com/lehoanglong95/rag-all-in-one
- WordNet
  - https://github.com/VityaVitalich/TaxoLLaMA
  - https://community.openai.com/t/openai-sentiment-analysis/599661/10
  - https://github.com/kennethleungty/Keyword-Analysis-with-KeyBERT-and-Taipy


## 2025-04

- https://github.com/SylphAI-Inc/AdalFlow
  - https://github.com/suzgunmirac/BIG-Bench-Hard/tree/main/bbh
- dataset
  - https://simple-bench.com/
  - [software-eng-bench](https://www.swebench.com/)
- survey
  - https://github.com/AmberLJC/LLMSys-PaperList/
  - https://github.com/lehoanglong95/rag-all-in-one
- anaconda poetry
[conda_poetry.pdf](https://github.com/user-attachments/files/19525035/conda_poetry.pdf)
  - new_conda
  - conda_install_poetry
  - poetry routine to generate pyproject.toml
    - poetry init
    - poetry add ipykernel
    - poetry lock
  - conda_env_export
    - conda env export | grep -v "^prefix: " > environment.yml
  - recreate_env
    - conda env create -f environment.yml
    - poetry install

- textgrad
  - [functools-wraps](https://www.geeksforgeeks.org/python-functools-wraps-function/)
  - [qa-pairing](https://github.com/Pavansomisetty21/Question-Answer-pair-Generation-using-GEMINI-LLM)


- airflow_etl
  - [af-edu](https://github.com/renatootescu/ETL-pipeline)
  - [af-etl](https://github.com/gtoonstra/etl-with-airflow)
  - [reference_etl](https://github.com/egehanyorulmaz/reference_etl) - [af_etl_b.pdf](https://github.com/user-attachments/files/19720761/af_etl_b.pdf)
  - https://github.com/egehanyorulmaz/reference_etl
  - https://github.com/patricklowe/RyanAir_ETL
    - [af_etl.pdf](https://github.com/user-attachments/files/19720709/af_etl.pdf)


- Reinforcement Learning
  - https://lucasjanson.fas.harvard.edu/courses/CS_Stat_184_0.html
- python jupyter asyncio
  - https://stackoverflow.com/questions/47518874/how-do-i-run-python-asyncio-code-in-a-jupyter-notebook
  - https://stackoverflow.com/questions/60266843/how-to-run-async-function-in-airflow

## 25-05

#### 25-05-10

- https://docs.lancedb.com/core/app-gallery/wiki


s0
```
lancedb
datasets 
sentence-transformers
```

s1
```
from datasets import load_dataset
wiki_ds = load_dataset("wikimedia/wikipedia", "20231101.en")
```

s3
```
# Example using Sentence Transformers
from sentence_transformers import SentenceTransformer
# Ensure MODEL_NAME is defined (e.g., 'all-MiniLM-L6-v2')
MODEL_NAME='all-MiniLM-L6-v2'
model = SentenceTransformer(MODEL_NAME)
VECTOR_DIM = model.get_sentence_embedding_dimension()
```

s4
```

```

#### 20250-05-10-tuple


- https://stackoverflow.com/questions/8369606/how-to-sort-tuple-in-python
- group-by
- dictionary <-> tuple

```

d11={'f':'f','q':'q','a':'a'}
d12={'q':'q','a':'a'}
d13={'q':'a','q2':'a2'}
t1=( d11, d12, d13 )

d21={'q':'q','a':'a'}
d22={'q':'q','b':'b'}


d31={'q':'q','a':'a'}
d32={'q':'q','b':'b'}

t2=( d21, d22, d12, d11)
t3=( d31, d32 )
print(t1)
print(t2)
print(t3)

l1 = [ t1, t2, t3 ]
print(l1)

#
for i0, t0 in enumerate(t1, start=1):
    print(f"{i0} - {t0}")

#
t8=tuple()
for i0, l0 in enumerate(l1):
    print(f"{i0} - {l0}")
    t8 += t0

print(f"xxx - {t8}")
```

#### SSL-Error

```
Possible solutions were

    Update to the latest version of [certifi](https://pypi.org/project/certifi/), i.e. pip install --upgrade certifi
    Use [pip-system-certs](https://pypi.org/project/pip-system-certs/) to use the latest trusted certificates on your system.
    Set environment variables SSL_CERT_FILE and REQUESTS_CA_BUNDLE to the value of python -m certifi:

CERT_PATH=$(python -m certifi)
export SSL_CERT_FILE=${CERT_PATH}
export REQUESTS_CA_BUNDLE=${CERT_PATH}
```

#### Docling CPU

```
$ pip3 install --pre torch torchvision --index-url https://download.pytorch.org/whl/nightly/cpu
# Create a python 3.13 virtualenv
python3.13 -m venv venv
source ./venv/bin/activate

# Install torch nightly builds, see https://pytorch.org/
pip3 install --pre torch torchvision --index-url https://download.pytorch.org/whl/nightly/cpu

# Install docling
pip3 install docling

# Run docling
docling --no-ocr https://arxiv.org/pdf/2408.09869
```


# 2025-07-04 Crontab

### Backup 
crontab -l > my_crontab.backup

### SSH

- ssh passwordless
  - ssh-copy-id username@ip_address
  - ~/.ssh/config
```
Host ip.address
  User username
  HostName ip.address
  IdentityFile /home/user_name/.ssh/id_rsa
```

### emacs editor

- ~/.bash_profile
if [[ "$(pgrep emacs)" -lt 0 ]]; then emacsclient -c -a "" ;fi 
export EDITOR='emacs'
export VISUAL='emacs'

### anaconda

- https://github.com/mmaz/systemd-conda 
- https://github.com/torfsen/python-systemd-tutorial
