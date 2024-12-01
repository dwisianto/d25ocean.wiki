## Digital Ocean

1. Droplet Creation : num of cpus, memory, and storage
1. MacOs SSH Config
1. Networking & Firewall : inbound and outbound
1. SSH Key Generation
1. SSH Copy ID
1. API Keygen
1. doctl 
1. Git 


## MacOs SSH Config

- cd $HOME/

```
Host uuu.xxx.yyy.zz
  HostName uuu.xxx.yyy.zz
  User root
  IdentityFile ~/.ssh/id_rsa_digital_ocean2024
```

#### Networking & Firewall


#### Inbound
      
Type | Protocol | Port Range | Sources |  
-- | -- | -- | -- | --
SSH | TCP | 22 | All IPv4       All IPv6 |  
Custom | TCP | 8050 | All IPv4       All IPv6 |  

#### Outbound
      
Type | Protocol | Port Range | Destinations |  
-- | -- | -- | -- | --
ICMP | ICMP |   | All IPv4       All IPv6 |  
All TCP | TCP | All ports | All IPv4       All IPv6 |  
All UDP | UDP | All ports | All IPv4       All IPv6 |  




#### Git

- checkout a single branch
git clone git@xxx.yyy.zzz --branch current_banch_name --single-branch
- switch to another single branch
```
git fetch origin a_new_branch_name
git checkout -b a_new_branch_name
```

####
1. code >>>> Remote Explorer >>>> missing connection button
1. ls ~/.root/vscode-serer
1. su user_name   # change user
 

#### Create a regular user


- /home/dsm


#### Make a user

- login as root
- su user_name


#### Anaconda

1. anaconda arhieve - https://repo.anaconda.com/archive/
1. wget https://repo.anaconda.com/archive/Anaconda3-2024.10-1-Linux-x86_64.sh

#### Flask


1. https://www.digitalocean.com/community/tutorials/opening-a-port-on-linux


### Plotly Dash

- https://pypi.org/project/dash-oop-components/
- https://www.dash-mantine-components.com/
- https://github.com/Spyhuntr/dmc-dbc-building-blocks
- https://github.com/RenaudLN/dash-pydantic-form?tab=readme-ov-file


#### Pydantics

 
- https://medium.easyread.co/load-unload-data-pydantic-0e5a4f3c0aa6

#### Econmics

- https://github.com/sekhansen/text_algorithms_econ
- 

#### Others

1. https://github.com/eliasdabbas/dash-file-browser
1. https://github.com/eliasdabbas/advertools
1. https://github.com/PacktPublishing/Interactive-Dashboards-and-Data-Apps-with-Plotly-and-Dash
1. https://community.plotly.com/t/best-way-to-handle-user-upload-pdf-files/39373/2
1. https://dash.plotly.com/dash-core-components/upload
