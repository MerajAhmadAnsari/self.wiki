Packages mainly responsible for DI-

    1.org.springframework.beans.factory.annotation
    2.org.springframework.context.annotation 

# Spring Core Annotations

## @Autowired - 
* mark a dependency which Spring is going to resolve and inject. 
* Used with c'tor, setter or field
* @autowired(required=true) has required with default value "true", if no suitable dependency is found to wire then exception is thrown else nothing is wired.
* By default Spring resolve entities by type. If 2 entities of same type are found then spring will throw a fatal exception



## Good Readings-
    1-https://www.baeldung.com/spring-core-annotations
    2-https://www.baeldung.com/spring-mvc-annotations
    3-https://www.baeldung.com/spring-boot-annotations