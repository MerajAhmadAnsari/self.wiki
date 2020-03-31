# Spring boot actuator
1. Add dependency in pom.xml-
```
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
```
2. Enable management properties-
```
    management.endpoints.web.exposure.include=*
    management.endpoint.health.show-details=always
```