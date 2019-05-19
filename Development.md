# Docker

To debug docker images using e.g. gdb the docker images has to be started with the following options

```sh                                                                                                                                           
 $ docker run --rm -it --cap-add=SYS_PTRACE --security-opt seccomp=unconfined <DOCKER-IMAGE-NAME>                                                
```



