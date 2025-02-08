

- classic-debug [yt](https://www.youtube.com/watch?v=qCCj7qy72Bg&t=279s)
- 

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