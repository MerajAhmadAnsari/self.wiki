# Docker

## Docker desktop start-stop command
```
systemctl --user start docker-desktop
systemctl --user stop docker-desktop
```

## Helper URL
    https://docs.docker.com/samples/

## Sample Command
* docker info -  shows  docker env information. You can find info where docker is saving images.

* docker images - check and display images on local system
```
REPOSITORY    TAG       IMAGE ID       CREATED         SIZE
nginx         latest    88736fe82739   11 hours ago    142MB
hello-world   latest    feb5d9fea6a5   13 months ago   13.3kB
```

* docker image pull or docker pull – Pulls an image or a repository from a registry
```
docker pull alpine:edge
docker image pull nginx
```

* docker inspect or docker image inspect - inspect the images and provide information
```
LowerDir - read only files for layer
UpperDir - read-write layer for image
WorkDir - should be empty
```
* docker search <image name>   - search image on docker hub
```
~/dev/devops$ sudo docker search nginx
NAME                                              DESCRIPTION                                     STARS     OFFICIAL   AUTOMATED
nginx                                             Official build of Nginx.                        17671     [OK]       
linuxserver/nginx                                 An Nginx container, brought to you by LinuxS…   180                  
bitnami/nginx                                     Bitnami nginx Docker Image                      142                  [OK]
ubuntu/nginx                                      Nginx, a high-performance reverse proxy & we…   65                   
bitnami/nginx-ingress-controller                  Bitnami Docker Image for NGINX Ingress Contr…   22                   [OK]

```

## Docker commands

* show all docker images
```
docker images
docker images --all
```

* show running docker containers
```
docker ps
docker ps --all
docker container ls
```

* Runs a command in a new container
```
- docker run <image name>
  docker run hello-world

- docker run -d -p <host port>:<docker image target port> <image name>
  docker run -d -p 5000:80 nginx

- docker run -d -p <host port>:<docker image target port>  --name <custom docker container name> <image name>
  docker run -d -p 5000:80 -name mycustomnginxserver nginx

- docker run -d -p <host port>:<docker image target port>  --name <custom docker container name>  -v <host file path>:<docker container file path> <image name>
  docker run -d -p 5000:80 -name mycustomnginxserver -v /home/test.html:/usr/share/nginx/html/test.html nginx
```

* Create docker image
```
    docker build -t <repo>/<user name>:<tag> .
    e.g. - docker build -t nightowl/authservice:tag .
```

* Tag image - used to tage image with new repo details
```
docker tag <old_repo/old_image_name:old_image_tag> <new_repo/new_image_name:new_image_tag> 
```

* Save docker image as a tar file
```
docker save -o <filename>.tar <repo/image_name:image_tag> 
```

* Load image tar in docker repo
```
docker load -i <filename>.tar
```

* Docker container bash shell 
```
docker exec -it <container name> <shell>
docker exec --it mynginxcontainer /bin/bash
```

* Start/stop docker container 
```
docker start <container name> 
docker start <container id> 
docker stop <container name> 
docker stop <container id> 
```

* Remove stopped docker container 
```
docker rm <container name> 
docker rm <container id> 
```

    docker export – Exports a container’s filesystem as a tar archive    
    docker search – Searches the Docker Hub for images
    docker attach – Attaches to a running container
    docker commit – Creates a new image from a container’s changes
    docker port <container name>

## Sample docker file

    FROM openjdk:8-jdk-alpine
    VOLUME /tmp
    ARG JAR_FILE
    ENV PROFILE=dev
    ADD ${JAR_FILE} app.jar
    ENTRYPOINT ["java", "-Dspring.profiles.active=${PROFILE}", "-jar", "/app.jar"]

## Run container

# Docker PostgreSQL
```
docker run --name pg_docker_1 -e POSTGRES_PASSWORD=postgres -p 5432:5432 postgres
docker exec -it pog_docker_1  bash
psql -U postgres
```
# K8
# Show pod
* kubectl get pods
* kubectl get pods -o wide
* kubectl get pods --show-labels

# remove pods
