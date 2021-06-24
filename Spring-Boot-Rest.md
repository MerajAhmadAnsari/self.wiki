# Spring boot rest service -
* Create maven project

* Add following in pom.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.4.3</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>

    <groupId>com.mrp.backend</groupId>
    <artifactId>MeterProcessor</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>
```

* Add main class as
```
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ActuatorServiceApplication {

  public static void main(String[] args) {
    SpringApplication.run(ActuatorServiceApplication.class, args);
  }

}
```

# Enable SSL in Spring boot
* Create self signed certificate
```
keytool -genkeypair -keyalg RSA -keysize 2048 -storetype PKCS12 -keystore <certificate name>.p12 -validity 365
```

* Copy certificate in "resources" directory

* Configure ssl in resources\application.properties
```
# SSL
#server.port=8443
server.ssl.key-store=classpath:mrpapp_certificate.p12
server.ssl.key-store-password=1234567890

# JKS or PKCS12
server.ssl.keyStoreType=PKCS12

# if enable then only accept SSL connection
server.ssl.enabled=true
```

# Handle Single DTO in rest API
```
    @PostMapping("/login")
    ResponseEntity<RespDto> doLogin(@RequestBody LoginDto loginDto) {
    }
```

# Handle Multiple DTO in rest API
```
    @PostMapping(value = "/reader", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    String handleData(@RequestPart IdentificationInfo identificationInfo,
                                  @RequestPart ReadingDto readingDto) {
    }
```

# Handle Multiple DTO in rest API with file upload
```
    @PostMapping(value = "/reader", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    String handleData(@RequestPart IdentificationInfo identificationInfo,
                                  @RequestPart ReadingDto readingDto,
                                  @RequestPart(value = "file", required = false) MultipartFile file) {
   }
```