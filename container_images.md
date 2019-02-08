---

## Using Hub Registry

 ### Official Images
 To distinguis official images in Hub Registry, we have just to check that onder the image name it is written: **official** and there will be no slashes.

 Docker is taking care of the official images than fulfill all the criteria from docker best practices.  

 * Official images, always are very well documented.
  * Also normally they have different versions, those versios are in reality **TAGS**, there is always a *latest* version (tag) which is the latest version but does **not** mean the latest commit

 ## Image Layers
 Basically docker images are based in *layers* of changes. The file system used is Union file system, and we can see more of this in the Commands/history and Commands/Inspect

 ##  Commands


 ### build
 This command is used to create image from a Dockerfile

 So normally we run from the directory we have our Dockerfile as follows:

 ```
docker image build  -t image_name:tag .
 ```
 

 ### commit



 ### inspect

So this command it will give all details about the metadata of the image
```
 docker image inspect nginx:latest 

 ```

 We have

 ```
 [
    {
        "Id": "sha256:42b4762643dcc9bf492b08064b55fef64942f055f0da91289a8abf93c6d6b43c",
        "RepoTags": [
            "nginx:latest"
        ],
        "RepoDigests": [
            "nginx@sha256:56bcd35e8433343dbae0484ed5b740843dd8bff9479400990f251c13bbb94763"
        ],
        "Parent": "",
        "Comment": "",
        "Created": "2019-01-22T23:27:32.707341021Z",
        "Container": "b286effbae9a81971c40c928ca15a4c12d9690f304a0902f05267d1105abd38a",
        "ContainerConfig": {
            "Hostname": "b286effbae9a",
            "Domainname": "",
            "User": "",
            "AttachStdin": false,
            "AttachStdout": false,
            "AttachStderr": false,
            "ExposedPorts": {
                "80/tcp": {}
            },
            "Tty": false,
            "OpenStdin": false,
            "StdinOnce": false,
            "Env": [
                "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                "NGINX_VERSION=1.15.8-1~stretch",
                "NJS_VERSION=1.15.8.0.2.7-1~stretch"
            ],
            "Cmd": [
                "/bin/sh",
                "-c",
                "#(nop) ",
                "CMD [\"nginx\" \"-g\" \"daemon off;\"]"
            ],
            "ArgsEscaped": true,
            "Image": "sha256:631adb2ddcd756d307cc597477ed3cd2bba366278bfdcf3ab822f9dd47850d9c",
            "Volumes": null,
            "WorkingDir": "",
            "Entrypoint": null,
            "OnBuild": null,
            "Labels": {
                "maintainer": "NGINX Docker Maintainers <docker-maint@nginx.com>"
            },
            "StopSignal": "SIGTERM"
        },
        "DockerVersion": "18.06.1-ce",
        "Author": "",
        "Config": {
            "Hostname": "",
            "Domainname": "",
            "User": "",
            "AttachStdin": false,
            "AttachStdout": false,
            "AttachStderr": false,
            "ExposedPorts": {
                "80/tcp": {}
            },
            "Tty": false,
            "OpenStdin": false,
            "StdinOnce": false,
            "Env": [
                "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                "NGINX_VERSION=1.15.8-1~stretch",
                "NJS_VERSION=1.15.8.0.2.7-1~stretch"
            ],
            "Cmd": [
                "nginx",
                "-g",
                "daemon off;"
            ],
            "ArgsEscaped": true,
            "Image": "sha256:631adb2ddcd756d307cc597477ed3cd2bba366278bfdcf3ab822f9dd47850d9c",
            "Volumes": null,
            "WorkingDir": "",
            "Entrypoint": null,
            "OnBuild": null,
            "Labels": {
                "maintainer": "NGINX Docker Maintainers <docker-maint@nginx.com>"
            },
            "StopSignal": "SIGTERM"
            },                                                    
        "Architecture": "amd64",                
        "Os": "linux",                                                                                   
        "Size": 109202644,                                                              
        "VirtualSize": 109202644,                                                                                                                           
        "GraphDriver": {         
            "Data": null,                                         
            "Name": "aufs"                                 
        },                                                                                 
        "RootFS": { 
            "Type": "layers",                                                       
            "Layers": [                                                                                  
                "sha256:3c816b4ead84066ec2cadec2b943993aaacc3fe35fcd77ada3d09dc4f3937313",
                "sha256:787822cf1b17268c7ad2114a7f58fb2743387a5e183815f3f0f1a8a109d33e07",                                                                  
                "sha256:89decbdf7fb7815678e6f46c9035cdc5c04aeaa1ef63469403d777d5fd14abb8"
            ]                                                  
        },                                  
        "Metadata": {        
            "LastTagTime": "0001-01-01T00:00:00Z"
        }                                                 
    }                                                                                          
]  

```

### history

 So if we do: 

 ```
 docker image history nginx:latest 

 ```

 We have

 ```
 IMAGE               CREATED             CREATED BY                                      SIZE                COMMENT
42b4762643dc        13 days ago         /bin/sh -c #(nop)  CMD ["nginx" "-g" "daemon…   0B                  
<missing>           13 days ago         /bin/sh -c #(nop)  STOPSIGNAL SIGTERM           0B                  
<missing>           13 days ago         /bin/sh -c #(nop)  EXPOSE 80                    0B                  
<missing>           13 days ago         /bin/sh -c ln -sf /dev/stdout /var/log/nginx…   22B                 
<missing>           13 days ago         /bin/sh -c set -x  && apt-get update  && apt…   53.9MB              
<missing>           13 days ago         /bin/sh -c #(nop)  ENV NJS_VERSION=1.15.8.0.…   0B                  
<missing>           13 days ago         /bin/sh -c #(nop)  ENV NGINX_VERSION=1.15.8-…   0B                  
<missing>           13 days ago         /bin/sh -c #(nop)  LABEL maintainer=NGINX Do…   0B                  
<missing>           2 weeks ago         /bin/sh -c #(nop)  CMD ["bash"]                 0B                  
<missing>           2 weeks ago         /bin/sh -c #(nop) ADD file:a65337a57a064a79a…   55.3MB

 ```
So actually it's a *history* of images layers, so from the scratch, and then after little change it is here.  

When we have for example a change of **0B** means that there is no change in data but just in metadata, for example:

```
 CMD ["bash"]                 0B 
 ```
So what it's done, is that in order to save space the same thing is not saved twice, that is why layers are just incremental changes.


* Furthermore, docker when creates a container from an image what is actually doing is adding one more layer to the image (from which the container was created). Even if we create one more container from the same image, it will create one more layer in which will be the differences between these two containers.



### push

This will push the image to the  registry  (hub by default) so it is similar to **git push**

```
docker image push SOURCE_IMAGE:TAG
```

But for example for pushing to the Docker Hub it will be needed to log in and log out with:

```
docker login
docker logout
```



### tag

 ```
 docker image tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
 ```

 ** If we dont specify the tag , automatically will be set to **latest**, as for the best practice better to use latest for the last stable image.



 ## Docker file

By default always **Dockerfile** is the name of the file or

```docker build -f docker_file . ```

So the Dockerfile has different parts, and the order of them matters because it has a top-down structure. And every stand will generate a new layer in the image. So another best practice always put the things which are less likely to change at the beginning of the Dockerfile and the ones which will be changing more at the end.

For building an image from a Dockerfile check the *build command* section


 ### FROM part

 Here we specify from where we are creating the image as for example:

 ```FROM debian:jessie```

 ### WORKDIR part
 As a best practice, also use WORKDIR for set the current directory where everything should be done.

 
 ### COPY part
 This one is simply for copying files from the local machine to the container.


 ### ENV part
 It is the way of setting environment variables. The main way to set keys and valules

 ### RUN part

 Actually it is just executing some shell-scripts inside the container. So as best practices better to concatenate as many commands (for example using &&) as we can, so we will not generate many layers.

 Here very typical thing for doing the login is to do the following:

 ```
 ln -sf /dev/stdout /var/log/blablaba.log \
 ln -sf /dev/stderr /var/log/error_balbla.log
 ```

 So we will log properly...

 ### EXPOSE part
  * By default **no** TCP/UDP ports are opened by default, so here we have to open to the network here. 

  ```
  EXPOSE 80 443
  ```

  ### CMD part  
   It is a required parameter where is the final command which will be executed, whenever we will run a new container from the image. Or we start a container.





 ## Tagging images




So for example if we do:

```
docker image ls

```

we get:

```
REPOSITORY                     TAG                 IMAGE ID            CREATED             SIZE
linuxserver/transmission       latest              daa5ba436593        4 days ago          37.4MB
nginx                          latest              42b4762643dc        13 days ago         109MB
debian                         7.11-slim           1c46cced47f2        2 months ago        46.9MB
homeassistant/home-assistant   latest              4074b530a92c        10 months ago       1.54GB
```
We can see that nginx an ddebian are official images and as TAG we have *latest* 

So TAGs are **not** actually *versions* **nor** a *branch* but actually a bit of both.(like git tags) What are actually tags?

So it just labels which are pointed to the actual **image ID** and we can have many of them for one same **image ID**

