# Docker
## Helper URL
    https://docs.docker.com/samples/

## Sample Command
    docker images - check images on local system
    docker search <image>   - search image on docker hub
    docker build – Builds an image form a Docker file
    docker run – Runs a command in a new container.
    docker start – Starts one or more stopped containers
    docker stop – Stops one or more running containers    
    docker pull – Pulls an image or a repository from a registry
    docker push – Pushes an image or a repository to a registry
    docker export – Exports a container’s filesystem as a tar archive
    docker exec – Runs a command in a run-time container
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

## Create docker image

    docker build -t <user name>:<tag> .
    e.g. - docker build -t nightowl/authservice .

## Run container

# Docker Postgres
```
docker run --name pg_docker_1 -e POSTGRES_PASSWORD=postgres -p 5432:5432 postgres
docker exec -it pog_docker_1  bash
psql -U postgres
```
# K8
