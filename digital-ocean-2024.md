## Digital Ocean

1. Droplet Creation : num of cpus, memory, and storage
1. MacOs SSH Config
1. Networking & Firewall : inbound and outbound
1. SSH Key Generation
1. SSH Copy ID
1. API Keygen
1. doctl 
1. Git 




#### SSH

- Digital Ocean 
  - ~/.ssh/authorized_keys
  - chmod 600 ~/.ssh/authorized_keys
- Macos Client Machine
  - $HOME/.ssh/config
  - ssh ~/.ssh/config/id_rsa_do2024 user@ip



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



