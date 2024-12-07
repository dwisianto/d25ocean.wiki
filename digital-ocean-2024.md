## Digital Ocean

1. [Droplet Creation](#droplet-creation)
1. [SSH Config](#ssh-config)
1. SSH Key Generation
1. SSH Copy ID
1. [Create User](#create-user)
1. Networking & Firewall
1. API Keygen
1. doctl 
1. Git 

| | | | | 
|-|-|-|-|
| | | | | 
| | | |  [how-to-add-and-delete-users](https://www.digitalocean.com/community/tutorial-collections/how-to-add-and-delete-users) |

#### Droplet Creation

- unique identifier, num of cpus, memory, and storage
- user: default user name
- Use the conventional username-and-password access. The ssh-key needs to be copied to the droplet if the conventional username-and-password is selected. After that, the instance can be accessed using the SSH-config 

```
cd ~/.ssh/
ssh-keygen -t ed25519 -C xxx@yyy.com -f id_rsa_digital_ocean
```

#### SSH Config

- Digital Ocean 
  - ~/.ssh/authorized_keys
  - chmod 600 ~/.ssh/authorized_keys

```
Host uuu.xxx.yyy.zz
  HostName uuu.xxx.yyy.zz
  User user_name
  IdentityFile ~/.ssh/id_rsa_digital_ocean
```

- Terminal in the Client Machine
  - $HOME/.ssh/config
  - ssh-copy-id usr@uu.xx.yy.zzz
  - ssh -i ~/.ssh/config/id_rsa_do2024 user@ip


#### Create Another User

- [how-to-add-and-delete-users](https://www.digitalocean.com/community/tutorial-collections/how-to-add-and-delete-users)
- [how-to-add-and-delete-users-on-ubuntu-20-04](https://www.digitalocean.com/community/tutorials/how-to-add-and-delete-users-on-ubuntu-20-04)
- [setting-up-a-new-user-using-ssh](https://www.digitalocean.com/community/questions/setting-up-a-new-user-using-ssh)
- useradd wxyz
- visudo

Alternatively one can modify the sudoers file using the following command
- sudo vi /etc/sudoers
- apt install pkexec
- pkexec chmod 0440 /etc/sudoers

```
# User privilege specification
root    ALL=(ALL:ALL) ALL
wxyz   ALL=(ALL:ALL) ALL
```


| | | | | 
|-|-|-|-|
| | | | | 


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



