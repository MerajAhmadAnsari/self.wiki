# Spring Boot JPA base/core dependency
```
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
```
# Spring boot PostgreSQL DB integration
1. Add dependency in pom.xml-
```
        <dependency>
            <artifactId>postgresql</artifactId>
            <groupId>org.postgresql</groupId>
        </dependency>
```
2. Add DB connection properties-
```
    spring.datasource.url=jdbc:postgresql://localhost:5432/authservice
    spring.datasource.username=postgres
    spring.datasource.password=initpw#00
```
3. Add Hibernate properties-
```
    spring.jpa.hibernate.ddl-auto=update
    spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

# Spring boot H2 DB integration
1. Add dependency in pom.xml-
```
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>
```
2. Enable H2-Console

Add following in application***.properties file- 
```
    spring.h2.console.enabled=true
```