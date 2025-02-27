
```

ng_home=$(pwd -P)
ng_name=$(basename ${ng_home})
ng(){
    echo """
    ng_home : ${ng_home}
    ng_name : ${ng_name}
    """
}


ng_acd_raw='py310'
ng_acd_s="conda create --name ${ng_name} --clone ${ng_acd_raw}"
ng_acd_(){ echo ${ng_acd_s} ; }
ng_acd__(){ eval ${ng_acd_s} ; } 

# conda activate
ng_acd1_x="conda activate ${ng_name}"
ng_acd1(){ echo ${ng_acd1_x} ; }
ng_acd1_(){ echo ${ng_acd1_x} ; }
ng_acd1__(){ eval ${ng_acd1_x} ; }

# conda deactivate
ng_acd0_x="conda deactivate"
ng_acd0(){ echo ${ng_acd0_x} ; }
ng_acd0_(){ echo ${ng_acd0_x} ; }
ng_acd0__(){ eval ${ng_acd0_x} ; }

# conda install pip
ng_pip_r="pip install -r ng_requirements.txt"
ng_pip(){ 
    echo """
    which pip : $(which pip)
    """
}
ng_pip_(){ echo ${ng_pip_r} ; }
ng_pip__(){ eval ${ng_pip_r} ; } 


```