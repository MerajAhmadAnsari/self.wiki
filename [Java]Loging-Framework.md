# Logback
* Logback = Logger + Appender + Layout
* Logger - Context for the log messages
* Appenders - Place log messages in their final destination
* Layout - Prepares message for output

* Logback is mainly dependent on following modules-
1. Logback-core - provide foundation of logging
2. Logback-classic - Use logback-core for logging internally
3. Logback-access - Provide HTTP access log functionalty

* Following is the logging flow
```
    App logging code -->SLF4J API--->logback classic(logback-core)
```

* Logging levels
```
Lowest
Level     
  ^       ERROR
  |       WARN
  |       INFO
  |       DEBUG
  |       TRACE
Lowest
Level

DEBUG is the default log level
ALL - To turn on all log
OFF - Turn off all logs
```
* Use following Maven dependency
```
<dependency>
  <groupId>org.slf4j</groupId>
  <artifactId>slf4j-api</artifactId>
  <version>1.7.21</version>
</dependency>

<dependency>
  <groupId>ch.qos.logback</groupId>
  <artifactId>logback-classic</artifactId>
  <version>1.2.3</version>
</dependency>
```
* Create file "logback.xml" in resource folder
```
<configuration>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <root level="debug">
        <appender-ref ref="STDOUT" />
    </root>
</configuration>
```
* For logging do following steps
```
// Import following packages
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

//create logger
private final Logger logger = LoggerFactory.getLogger(this.getClass());
```

# Spring boot logging

## Enable debug logs of internal spring boot/hibernate libraries
```
application.yaml-> add "debug: true"
```

## Route logs to folder
```
logging:
   file:
      path: <any folder path>
```

## Change logging to file
```
logging:
   file:
      name: <any path>/<filname>
```

## Rotate logs in logging file
```
logging:
   logback:
      rollingpolicy:
         max-file-size: 5KB
```

## Manage root level logging
```
logging:
   level:
      root: ERROR
```

## Manage package/class level logging
```
logging:
   level:
      com: 
        example:
           test: INFO
```

## Club logging for packages
```
logging:
   level:
     root: ERROR
     test-dao: INFO
     test-controller: WARN
     test: DEBUG
   group:
     spring: "org.springframework, org.springdoc"
     test-dao: com.example.test.dao"
     test-controller: com.example.test.controller"
     test: com.example.test"
```

# References
* https://stackify.com/logging-logback/
* https://lankydan.dev/2019/01/09/configuring-logback-with-spring-boot
