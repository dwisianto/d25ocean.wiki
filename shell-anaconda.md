
## Anaconda and Poetry

- [2023-07-poetry-with-conda](https://michhar.github.io/2023-07-poetry-with-conda/)
- https://github.com/python-poetry/poetry/issues/105#issuecomment-470829436

```
poetry config virtualenvs.path $CONDA_ENV_PATH
poetry config virtualenvs.create false
```
Where $CONDA_ENV_PATH is the path to the base envs folder (e.g., /Users/myuser/anaconda3/envs).

###

```
alias pwdp='cd $(PWD -P)'

acd_list='conda env list'
acd(){ echo ${acd_list} ; }

acd0_cmd="conda deactivate"
acd0(){ x=acd0_cmd && echo ${x}:${!x} ; }
acd0_(){ echo ${acd0_cmd} ; }
acd0__(){ eval ${acd0_cmd} ; }

acd1_cmd="conda activate $(basename $(pwd))"
acd1(){ x=acd1_cmd && echo ${x}:${!x} ; }
acd1_(){ echo "conda activate $(basename $(pwd))" ; }
acd1__(){ eval "conda activate $(basename $(pwd))" ; }

acd2_cmd="conda create --yes --name $(basename $(pwd)) python=3.11"
acd2(){ x=acd2_cmd && echo ${x}:${!x} ; }
acd2_(){ echo "conda create --yes --name $(basename $(pwd)) python=3.11" ; }
acd2__(){ conda "create --yes --name $(basename $(pwd)) python=3.11" ; }


acd3_(){ echo "$(which pip) install -r $(pwd)/req.txt" ; }
acd3__(){ eval "$(which pip) install -r $(pwd)/req.txt" ; }
```

### Two

```
lg8VWzaXmgw2yIs6IWbtzdkxZ-nxtznrBYjaTlB3xUkbT9Fd8ROeTsH1HycwrYkWv-tCEnUlDT3BlbkFJGg5A1LZGOd_8kZYVP_mb6VPoSNOjcgE9oqLLlhwW-kw6XfKLkdqnF8v6r8P_H-j9Xipeg
```