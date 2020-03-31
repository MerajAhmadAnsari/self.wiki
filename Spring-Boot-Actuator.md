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

3. Following are the important endpoints-
* /health – Shows application health information (a simple ‘status’ when accessed over an unauthenticated connection or full message details when authenticated). It is not sensitive by default.
* /info – Displays arbitrary application info. Not sensitive by default.
* /metrics – Shows ‘metrics’ information for the current application. It is also sensitive by default.
* /trace – Displays trace information (by default the last few HTTP requests). 