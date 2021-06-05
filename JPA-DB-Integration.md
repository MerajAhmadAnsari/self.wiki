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

3. H2 DB setting
There is no need to provide additional setting except dependency in pom.xml but there is option to customize DB setting-
```
   spring.datasource.url=jdbc:h2:<mem/file>:<InMemory DB name/Persistence DB name>
   spring.datasource.driverClassName=org.h2.Driver
   spring.datasource.username=sa
   spring.datasource.password=
```

4. Enable remote H2 Console access if deployed in Tomcat
```
spring.h2.console.settings.web-allow-others=true
```

5. Add Hibernate property
If needed then add -
```
    spring.jpa.hibernate.ddl-auto=create
    spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
```
# Generic DB tricks
* Change table column size
```
ALTER TABLE <Table_name> ALTER COLUMN <column name> VARCHAR (255);
```
# References
http://dolszewski.com/java/save-enum-database-jpa/