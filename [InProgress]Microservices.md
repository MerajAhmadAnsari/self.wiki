# Monolithic architecture
* Monolithic app =  Presentation + Backend

                                                          _____________Single Fat Archive_______
                                                         |  ____________                        |
                                                         | |Presentation|                       |
                                                         | |____________|                       |
                                 ________                |   ___________________                |
                                | Client |------------>  |  |Backend component 1|               |
                                |________|               |  |___________________|               |
                                                         |                                      |
                                                         |  ___________________                 |
                                                         | |Backend component n|                |
                                                         | |___________________|                |
                                                         |______________________________________|
# Benefits of Monolithic architecture
* Easy code reuse
* Minimum overhead
* Easy to extend

# Problems with Monolithic architecture
* Scalability
* Rollbacks
* Single point of failure no circuit breakers
* Not easy to adopt new technology stack in monolithic architecture
* Not easy new member onboarding

## Micro services
* Microservice is SOA with small components
* self contained container based process to serve a specific purpose to consumer over HTTP mainly. It is easy to create with less effort and deploy

## Nano Service
* Very small service with unrealistic small functionality
*  This is Anti Pattern

## Challanges in microservice implementation
* Flow  - Not easy to visualize API flow among various microservices
* Configuration - Not easy to  configure various microservice properly
* Monitoring
* Logging
* Transaction
* Automation - without CI/CD deployment will be problem

# NetFlix OSS 
There are mainly following components-
1. Zuul API Gateway
2. Eureka Server
3. Eureka Client
4. Ribbon
5. Feign Client

## Zuul API Gateway

## Eureka Server
* maintain a service registry of all the client micro services
* Add following dependency in pom.xml

```
    </properties>
        <spring-cloud.version>Greenwich.SR5</spring-cloud.version>
    </properties>

     <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
        </dependency>
    </dependencies>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>${spring-cloud.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>
```
* Create an @SpringbootApplication main class and annotate it with @EnableEurekaServer
* Add following in application.properties-

```
    server.port=8761
    spring.application.name=eureka-service

    eureka.client.register-with-eureka=false
    eureka.client.fetch-registry=false
```


## Eureka Client
## Ribbon
## Feign Client

