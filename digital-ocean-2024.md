## Digital Ocean

1. Droplet Creation
1. SSH Config
1. Networking & Firewall : inbound and outbound
1. SSH Key Generation
1. SSH Copy ID
1. Create User
  1. API Keygen
1. doctl 
1. Git 

| | | | | 
|-|-|-|-|
| | | | | 
| | | |  [how-to-add-and-delete-users](https://www.digitalocean.com/community/tutorial-collections/how-to-add-and-delete-users)
 |

#### Droplet Creation

- user: root
- password is using either SSH-config or conventional username and password
 : num of cpus, memory, and storage

- The ssh-key needs to be copied to the droplet if the typical username-and-password is selected.

```
cd ~/.ssh/
keygen
ssh-copy-key
```

#### SSH Config

- Digital Ocean 
  - ~/.ssh/authorized_keys
  - chmod 600 ~/.ssh/authorized_keys

```
Host uuu.xxx.yyy.zz
  HostName uuu.xxx.yyy.zz
  User root
  IdentityFile ~/.ssh/id_rsa_digital_ocean2024
```

- Macos Client Machine
  - $HOME/.ssh/config
  - ssh ~/.ssh/config/id_rsa_do2024 user@ip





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



