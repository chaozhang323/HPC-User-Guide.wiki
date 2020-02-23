```sh  
$ sudo docker run -it horovod/horovod:0.18.2-tf2.0.0-torch1.3.0-mxnet1.5.0-py3.6-cpu
```
List images
```sh 
$ sudo docker images -a  
``` 
```sh 
REPOSITORY          TAG                                              IMAGE ID            CREATED             SIZE
horovod/horovod     0.18.2-tf2.0.0-torch1.3.0-mxnet1.5.0-py3.6-cpu   10931d51e70d        4 months ago        3.75GB
```

```sh 
$ sudo docker image rm -f IMAGE_ID 
``` 

