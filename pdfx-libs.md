

- https://arxiv.org/html/2408.09869v2
- docling
- [parsemypdf](https://github.com/genieincodebottle/parsemypdf)


# Routine

```
#!/bin/bash

dl_home=$(pwd -P)
dl_name=$(basename ${dl_home})
dl_time=$(date +"%y%m%d")
dl_acd_raw=ipy311
dl_pip_req=dl.txt
dl_(){
    echo """
    dl_home : ${dl_home}
    dl_name : ${dl_name}
    dl_time : ${dl_time}
    """
}

#
#
#
dl_acd_s="conda create --name ${dl_name} --clone ${dl_acd_raw}"
dl_acd(){ 
    x=dl_name && echo ${x}: ${!x}
    x=dl_acd_raw && echo ${x}: ${!x}
}
dl_acd_(){ echo ${dl_acd_s} ; }
dl_acd__(){ eval ${dl_acd_s} ; } 

# conda activate
dl_acd1_x="conda activate ${dl_name}"
dl_acd1(){ echo ${dl_acd1_x} ; }
dl_acd1_(){ echo ${dl_acd1_x} ; }
dl_acd1__(){ eval ${dl_acd1_x} ; }

# conda deactivate
dl_acd0_x="conda deactivate"
dl_acd0(){ echo ${dl_acd0_x} ; }
dl_acd0_(){ echo ${dl_acd0_x} ; }
dl_acd0__(){ eval ${dl_acd0_x} ; }

#
# conda install pip
#
dl_pip_r="pip install -r ${dl_pip_req}"
dl_pip(){ 
    echo """
    which pip : $(which pip)
    """
    x=dl_pip_req && echo ${x}: ${!x}
}
dl_pip_(){ echo ${dl_pip_r} ; }
dl_pip__(){ eval ${dl_pip_r} ; } 


```

# Docling

- https://arxiv.org/abs/2408.09869
