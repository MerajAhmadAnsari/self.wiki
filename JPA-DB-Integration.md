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