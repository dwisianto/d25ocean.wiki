

- classic-debug [yt](https://www.youtube.com/watch?v=qCCj7qy72Bg&t=279s)
- dev-container [dev-container](https://www.youtube.com/watch?v=KWPNK6015Vo)

## Dockerfile

- docker ps
- docker build .
```

```
- docker run -it
- docker cp

## Debugger

- docker build 


### Example

```
# https://www.youtube.com/watch?v=qCCj7qy72Bg&t=279s
dk_ps_x='docker ps'
dk_ps_(){ echo ${dk_ps_x} ; }
dk_ps__(){ eval ${dk_ps_x} ; }

dk_im_x='docker images'
dk_im_(){ echo ${dk_im_x} ; }
dk_im__(){ eval ${dk_im_x} ; }

# 
#    NR == 2: Selects 2nd row
#    {print $3}: Prints 3rd field i.e. Image Id
dk_im2_x="docker images | awk 'NR == 2 {print \$3}'"
dk_im2_(){ echo ${dk_im2_x} ; }
dk_im2__(){ eval ${dk_im2_x} ; }

dk_rn_i=$(docker images | awk 'NR == 2 {print $3}')
dk_rn_x="docker run ${dk_rn_i}"
dk_rn_(){ echo ${dk_rn_x} ; }
dk_rn__(){ eval ${dk_rn_x} ; }



dk_bld_a='docker build .'
dk_bld_(){ echo ${dk_bld_a} ; }
dk_bld__(){ eval ${dk_bld_a} ; }
```

## Example250222

```
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "my_app.py"]
```

```
# docker debug: https://www.youtube.com/watch?v=qCCj7qy72Bg&t=279s

dk_tag='md25/flask0222'

dk_bld_a='docker build --tag ${dk_tag} .'
dk_bld_(){ echo ${dk_bld_a} ; }
dk_bld__(){ eval ${dk_bld_a} ; }

dk_ps_x='docker ps'
dk_ps_(){ echo ${dk_ps_x} ; }
dk_ps__(){ eval ${dk_ps_x} ; }

dk_ps_a='docker ps -a'
dk_ps_a_(){ echo ${dk_ps_a} ; }
dk_ps_a__(){ eval ${dk_ps_a} ; }



dk_im_x='docker images'
dk_im_(){ echo ${dk_im_x} ; }
dk_im__(){ eval ${dk_im_x} ; }

dk_im_ls='docker images ls' 
dk_im_ls_(){ echo ${dk_im_ls} ; }
dk_im_ls__(){ eval ${dk_im_ls} ; }


# 
#    NR == 2: Selects 2nd row
#    {print $3}: Prints 3rd field i.e. Image Id
dk_im2_x="docker images | awk 'NR == 2 {print \$3}'"
dk_im2_(){ echo ${dk_im2_x} ; }
dk_im2__(){ eval ${dk_im2_x} ; }

dk_rn_i=$(docker images | awk 'NR == 2 {print $3}')
dk_rn_x="docker run ${dk_rn_i}"
dk_rn_(){ echo ${dk_rn_x} ; }
dk_rn__(){ eval ${dk_rn_x} ; }

#
# https://stackoverflow.com/questions/65895928/how-to-delete-a-docker-image
# docker ps -a: To see all the running containers in your machine.
# docker stop <container_id>: To stop a running container.
# docker rm <container_id>: To remove/delete a docker container(only if it stopped).
#
dk_stp_id=$(docker ps -a | awk 'NR == 2 {print $1}')
dk_stp_x="docker stop ${dk_stp_id}"
dk_stp(){ echo ${dk_stp_ids} ; }
dk_stp_(){ echo ${dk_stp_x} ; }
dk_stp__(){ eval ${dk_stp_x} ; }



# To delete all the docker container available in your machine
dk_rm_a="docker rm -f (docker ps -a | awk '{print$1}')"
dk_rm(){ echo ${dk_rm_a} ; }
dk_rm_(){ echo ${dk_rm_a} ; }
dk_rm__(){ eval ${dk_rm_a} ; }

#
dk_rmi_id=$(docker ps -a | awk '{print$1}')
dk_rmi_f="docker rmi -f ${dk_rmi_id}"
dk_rmi(){ echo ${dk_rmi_id} ; }
dk_rmi_(){ echo ${dk_rmi_f} ; }
dk_rmi__(){ eval ${dk_rmi_f} ; }

# 
dk_prn_a='docker system prune --all'
dk_prn(){ echo ${dk_prn_a} ; }
dk_prn_(){ echo ${dk_prn_a} ; }
dk_prn__(){ eval ${dk_prn_a} ; }


#
# [dbg]
#
dk2_rn_i=$(docker images | awk 'NR == 2 {print $3}')
dk2_rn_f='-i -d --entrypoint=bash'
dk2_rn_x="docker run ${dk2_rn_f} ${dk2_rn_i}"
dk2_rn_(){ echo ${dk2_rn_x} ; }
dk2_rn__(){ eval ${dk2_rn_x} ; }

dk2_ex_id=$(docker ps -a | awk 'NR == 2 {print $1}')
dk2_ex_x="docker exec -it ${dk2_ex_id} bash"
dk2_ex(){ echo ${dk2_ex_id} ; }
dk2_ex_(){ echo ${dk2_ex_x} ; }
dk2_ex__(){ eval ${dk2_ex_x} ; }

dk2_cp_id=$(docker ps -a | awk 'NR == 2 {print $1}')
dk2_cp_x="docker exec -it ${dk2_cp_id} bash"
dk2_cp(){ echo ${dk2_cp_id} ; }
dk2_cp_(){ echo ${dk2_cp_x} ; }
dk2_cp__(){ eval ${dk2_cp_x} ; }
```

my_app.py
```
print("hello")
```

my_app.reqr.txt
```
python-dotenv
```