# Docker
## Sample Command

## Sample docker file

FROM openjdk:8-jdk-alpine
VOLUME /tmp
ARG JAR_FILE
ADD ${JAR_FILE} app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]

## Create docker image

docker build -t <main category>/<sub category> .
e.g. - docker build -t nightowl/authservice .

## Run container

# K8
