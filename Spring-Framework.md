# Spring Bean Scopes
## singleton
* Container will create the single instance of object and this single object can be used everywhere
* For every bean "singleton" is the default scope
```
    @Scope("singleton") 
    or  
    @Scope(value=ConfigurableBeanFactory.SCOPE_SINGLETON)
```

## prototype
* prototype scoped bean will be newly created every time if it is requested by container
```
    @Bean
    @Scope("prototype") // @Scope(value=ConfigurableBeanFactory.SCOPE_PROTOTYPE)
    Person person(){ 
        return new Person();
    }
```
## request(Only for Web app)
* Create a bean instance for a single HTTP request
* To create the "request" scope bean, "proxyMode" attribute is necessary-
```
    @Bean
    @Scope(value=WebApplicationContext.SCOPE_REQUEST, proxyMode=ScopeProxyMode.TARGET_CLASS)
    public HatchBack hatchBack(){
        return new HatchBack();
    }
```
* proxyMode is necessary because during start up there will not be any web application request. so container will create proxy bean and during request-response.
* Use @RequestScope annotation for shortcut of @Scope(value=WebApplicationContext.SCOPE_REQUEST, proxyMode=ScopeProxyMode=TARGET_CLASS)


## session(Only for Web app)
* Create a bean instance for a single  HTTP session
```
    @Bean
    @Scope(value=WebApplicationContext.SCOPE_SESSION, proxyMode=ScopeProxyMode.TARGET_CLASS)
    public HatchBack hatchBack(){
        return new HatchBack();
    }
```
* As a alternate use @SessionScope annotation

## application(Only for Web app)
* Create a bean instance for the full life cycle of "ServletContext"
```
    @Bean
    @Scope(value=WebApplicationContext.SCOPE_APPLICATION, proxyMode=ScoperProxyMode.TARGET_CLASS)
    public HatchBack hatchBack(){
        return new HatchBack();
    }
```
* Shortcut annotation is @ApplicationScope
* It is similar to "singleton" scope bean but their is difference that application scoped bean is shared accross multiple servlet-based application running in the same ServletContext, while singleton scoped beans are scoped to a single application context only.

## websocket(Only for Web app)
* Create a bean instance for a particular "WebSocket" session.
```
    @Bean
    @Scope(scopeName="websocket", proxyMode=ScoperProxyMode.TARGET_CLASS)
    public Hatchback hatchback(){
        return new Hatchback();
    }
```
* its behavior is like singleton but for a web socket session only.

# Spring +Annotations

## Spring Core DI Annotations

Packages mainly responsible for DI-

    1.org.springframework.beans.factory.annotation
    2.org.springframework.context.annotation 

### @Autowired - 
* mark a dependency which Spring is going to resolve and inject. 
* Used with c'tor, setter or field
* @autowired(required=true) has required with default value "true", if no suitable dependency is found to wire then exception is thrown else nothing is wired.
* By default Spring resolve entities by type. If 2 entities of same type are found then spring will throw a fatal exception
* If we use @Autowired c'tor injection then all c'tor params are mandatory

### @Bean
* Mark a factory method which instantiate a Spring bean.
* Newly created bean name will be same as method name
* All methods annotated with @Bean must be in @Configuration classes.

### @Qualifier
* Use @Qualifier with @Autowired.
* if there are more than 1 bean of same super class then @Qualifier is used to instruct spring which concrete class to inject as a dependency.

```
    @Component
    class Ford extends Vehicle{}

    @Component
    class Honda extends Vehicle{}

    @Autowired
    public TestVehicle(Vehicle v)// Ford or Honda??
    
    @Autowired
    public TestVehicle(@Qualifier("honda") Vehicle v)// Explicitly mention Honda
    or
    @Autowired
    @Qualifier("honda")
    public setVehicle(Vehicle v) 
```

### @Primary
* If there are 2 type of Vehicle(like Honda and Ford) then we can use @Qualifier to avoid ambiguity and resolve bean creation at run time but also we can mark a Bean as @Primary and if at some places @Qualifier is not used then Spring will use @Primary annotated Bean
```
    @Component
    @Primary
    class Ford extends Vehicle{}

    @Component
    class Honda extends Vehicle{}

    @Autowired
    public TestVehicle(@Qualifier("honda") Vehicle v) // Here "Honda" bean will be used 
    
     @Autowired
    public TestVehicle(Vehicle v) // Here "Ford" bean will be used 

```

### @Required
* Used with setter methods to mark dependencies that we want to populate by using XML, otherwise "BeanInitializationException" will be thrown
```
    @Required
    void setColor(Stringc){...}

    <bean class="com.test.Vehicle">
        <property name="color" value="green">
    </bean>
```

### @Value
* Used to inject property values into beans.
* It will work with c'tor, setter, field injection
```
   Vehicle(@Value("4")int doorsCount){
      this.doorsCount = doorsCount;
   }

   @Autowired
   void setVehicleDoorCount(@Value("4")int doorsCount){
      this.doorsCount = doorsCount;
   }

   @Value("4")
   void setVehicleDoorCount(int doorsCount){
      this.doorsCount = doorsCount;
   }

   @Value("4")
   int doorsCount;
```
* Define "property" in *.properties file and inject value in properties-
```
application.properties-
   vehicle.doorsCount=4

code-
   @Value("${vehicle.doorsCount}")
```

### @DependsOn
* Used this to initialize other beans before the annotated one. Although in Spring, behavior is automatic but user can tweak it.
* Use it when dependencies are implicit
```
   @DependsOn("multijetengine")
   class Swift implements HatchBack{}

or

   @Bean
   @DependsOn("multijetengine")
   HatchBack hatchback(){
      new Swift();
   }
```

### @Lazy
* By default spring create all the singleton beans eagerly during startup of application context
* If user want to delay bean initialization then use @Lazy

```
   @Configuration
   @Lazy   // Global lazy loading
   class CarFactory{

      @Bean
      @Lazy(false) // Lazy bean loading
      Hatchback hatchback(){
         new HatchBack();
      }
   }
```

### @Lookup
* a method with @Lookup annotation tells Spring to return an instance of the method's return type when we invoke it.
* Normally used to inject "prototype" scoped bean into "singleton" bean
```
   @Component
   @Scope("prototype")
   public class FirebaseNotificationManager { }

   @Component
   public class NotificationServices {

      @Lookup
      public FirebaseNotificationManager getNotificationManager(){
      return null;
      }
   }
```
* Also used to inject dependencies programmatically.
* @Lookup methods, must be concrete.
* If surrounding class is @Bean managed then @Lookup will not work


### @Scope
* Use @Scope to define the scope of @Component/@Bean
```
   @Component
   @Scope('prototype")
   class Hatchback{}
```

## Spring Context Configuration Annotations

Used to configure application context.

### @Profile
* Activate any @Component class of @Bean method when a particular profile is active
```
   @Component
   @Profile("dev")
   class DevProfileConfig{   }

   @Component
   @Profile("!test")
   class GenericProfileConfig{   }

   <beans profile="test">
      <bean id="testClassConfig", class="com.config.TestClassConfig"/>
   </beans>
```

### @Import
* Use specific @Configuration class without component scanning
```
   @Import(TestProfileConfig.class)
   class ProfileConfigurationManager{   }
```

### @ImportResource
* Import XML configurations with this 
* Use "locations" or "value" argument for XML file path configuration

```
 @Configuration
 @ImportResource("classpath:/custom-configuration.xml")
 class CustomConfigurationManager{    }
```

### @PropertySource
* Define property file for the application settings
```
@Configuration
@PropertySource("classpath:/custom.proerties")
class CustomProertiesManager{    }

or

@Configuration
@PropertySource("classpath:/custom1.proerties")
@PropertySource("classpath:/custom2.proerties")
class CustomProertiesManager{    }
```

### PropertySources
* Specify multiple property source configuration in single place
```
@Configuration
@ProertySources({
@PropertySource(classpath:/property-1.xml),
@PropertySource(classpath:/property-2.xml)
})
class VehicleConfig { }
```

## Spring Web Annotations

### @RequestMapping
* Mark request handler method inside @Controller
* Can specify URL path to which method is mapped to at class level and at method level
* Can specify HTTP Method type
* Filter based on the params presence and absence
* Filter request based on the HTTP Header's presence/absence
* Specify producer/consumer content type

### @RequestBody
* Map the HttpRequest body to the domain Java object and also manages automatic de-serilization
* By default the type which we annotate with @RequestBody must correspond to JSON object sent from client
```
@PostMapping("/work")
public void handle(@RequestBody Work work){ }
```
* De-serialization is automatic and based on the consumer content type

### @PathVariable
* @PathVariable annotation is used for data passed in the URI
* mark the method argument to URI template(defined by @RequestMapping) variable

```
@RequestMapping("\player\{playerId}")
public Player getPlayer(@PathVariable("playerId") Integer id){
}

or

@RequestMapping("\player\{playerId}")
public Player getPlayer(@PathVariable("playerId") Integer playerId){
}

or 

@RequestMapping("\player\{playerId}")
public Player getPlayer(Integer playerId){
}
```

* Can mark PathVariable as optional by setting require=false
```
@RequestMapping("\player\{playerId}")
public Player getPlayer(@PathVariable(required=false) Integer playerId){
}
```

### @RequestParam
* @RequestParam is used to extract the data found in query parameters.
```
@RequestMapping("\")
public void handleWork(@RequestParam("name") String name){
}
```

* Request Param can be optional(required=false)
* If no request param is received in request then we can specify default value of  request param

```
@RequestMapping("\gameInit")
public void init(@RequestParam(name="playerCount", defaultValue=5) Integer count){
}
```

### @RequestHeader
* Used to access speciifc or all request HTTP header

```
@GetMapping("\getData")
public ResponseEntity<String> getWorkData(@RequestHeader("accept-language") String language){
}
```

* if request http header is not available then 400 Bad request will be returned by Spring
* If you want to access all incoming HTTP header then use-
1. @RequestHeader Map<String, String> 
2. @RequestHeader MultiValueMap<String, String>
3. @RequestHeader HttpHeaders 

```
@GetMapping("/printHeaders")
public ResponseEntity<String> printAllHeaders(
  @RequestHeader Map<String, String> httpHeaders) {
}

or 

@GetMapping("/printHeaders")
public ResponseEntity<String> printAllHeaders(
  @RequestHeader HttpHeaders httpHeaders) {
}
```

### @ResponseBody
* @ResponseBody tells controller that the response returned back should be serialize as JSON object and returned as HttpResponse object
* Do not add this annotation when @RestController is used. Use it with @Controller only

```
@RequestMapping("/")
@ResponseBody
public String get(){
   return "dummy data";
}
```

### @ExceptionHandler
* Used to define a custom error handler method
* Spring call this when a request handler method throws any of the specified exception

```
@ExceptionHandler(NullPointerException.class)
void onNPE(NullPointerException npe){
}
```

### @ResponseStatus
* In Spring, user can send custom status code from controller by using-
1. @ResponseEntity
2. @ResponseStatus

* In @ResponseEntity user can send HTTP status code(value) and optionally "reason"
* Use @ResponseStatus with exception

```
@GetMapping("/posts")
@ResponseBody
public ResponseEntity sendException(){
   throw new NotPossibleException();
}

@ResponseStatus(value = HttpStatus.FORBIDDEN, reason =" Do not call this method as get method")
public class NotPossibleException extends RuntimeException(){}
```

### @ResponseEntity
* Use @ResponseEntity to send HTTP status code to caller

```
@GetMapping("/posts")
@ResponseBody
public ResponseEntity sendException(){
   return new ResponseEntity(HttpStatus.FORBIDDEN);
}

or 

@GetMapping("/version")
@ResponseBody
public ResponseEntity<String> getVersion(){
   return new ResponseEntity<>("v 1.0", HttpStatus.OK);
}

or 

@GetMapping("/version")
@ResponseBody
public ResponseEntity<String> getVersion(){
   return ResponseEntity.ok("v 1.0");
}

or 

@GetMapping("/version")
@ResponseBody
public ResponseEntity<String> getVersion(){
   return ResponseEntity.status(HttpSttaus.OK).body("v 1.0");
}

or 

@GetMapping("/version")
@ResponseBody
public ResponseEntity<String> getVersion(){
   return ResponseEntity.badRequest().body("Wrong request");
}

```

* We can also set HttpHeaders in @ResponseEntity

```
@GetMapping("/version")
@ResponseBody
public ResponseEntity<String> getVersion(){
   HttpHeaders headers = new HttpHeaders();
   headers.add("Custome-header", "foo");  

   return new ResponseEntity<>("v 1.0", headers, HttpStatus.OK);
}
```

### @RestController
* Combines @Controller + @ResponseBody
* Class level annotation

### @CrossOrigin
* @CrossOrigin enables cross domain communication for the annotated request handler method or @Controller

```
@CrossOrigin
@GetMapping("/data")
public ResponseEntity<String> data(){
}
``` 

* We can specify different configuration in @CrossOrigin also

```
@CrossOrigin(origins="http://example.com", maxAge=3600)
@RestController
public class DataController{
}
```
* Filter based cors handling
```
@Configuration
public class MyConfiguration {

	@Bean
	public FilterRegistrationBean corsFilter() {		
		CorsConfiguration config = new CorsConfiguration();
		config.setAllowCredentials(true);
		config.addAllowedOrigin("http://domain1.com");
		config.addAllowedHeader("*");
		config.addAllowedMethod("*");

		UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
		source.registerCorsConfiguration("/**", config);

		FilterRegistrationBean bean = new FilterRegistrationBean(new CorsFilter(source));
		bean.setOrder(0);
		return bean;
	}
}
```

* Global CORS configuration
```
@Configuration
public class MyConfiguration {

    @Bean
    public WebMvcConfigurer corsConfigurer() {
        return new WebMvcConfigurerAdapter() {
            @Override
            public void addCorsMappings(CorsRegistry registry) {
                /*   registry.addMapping("/**") will allow everything  */

                registry.addMapping("/api/**")
		.allowedOrigins("http://domain2.com")
                .allowedMethods("PUT", "DELETE")
		.allowedHeaders("header1", "header2", "header3")
		.exposedHeaders("header1", "header2")
		.allowCredentials(false).maxAge(3600);
            }
        };
    }
}
```
* Enable CORS at spring security level
```
@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {

	@Override
	protected void configure(HttpSecurity http) throws Exception {
		http.cors().and()...
	}
}
```


## Spring Bean Annotations

### @Configuration
* @Configuration class can contain bean definition methods annotated with @Bean

```
   @Configuration
   public class AppConfig{

      @Bean
      Vehicle vehicle(){
         return new Vehicle();
      }
   }
```

### @ComponentScanning
* @ComponentScan configures which package to scan for class with configuration(@Component, @Service, @Repository etc) annotation.

* If no package is specified then it will treat current packages as base package

```
@Configuration
@ComponentScan
class AppConfig{
}
```

* We can specify the base packages

```
@Configuration
@ComponentScan(basePackages="com.learning")
class AppConfig{
}
```

* We can also specify base package classes

```
@Configuration
@ComponentScan(basePackageClasses=GlobalConfig.class)
class AppConfig{
}
```

* Can combine base package and base package class

```
@Configuration
@ComponentScan(basePackages="com.learning")
@ComponentScan(basePackageClasses=GlobalConfig.class)
class AppConfig{
}

or 

@Configuration
@ComponentScans({
@ComponentScan(basePackages="com.learning"),
@ComponentScan(basePackageClasses=GlobalConfig.class)
})
class AppConfig{
}
```

### @Component
* class level annotation to mark a class as bean
* By default bean name will be "className"

```
@Component
public class MediaPerson{} //bean name will be "mediaPerson"

or 

@Component(value = "bestMediaPerson")//bean name will be "bestMediaPerson"
public class MediaPerson{}

```
* @Component is the base of @Repository, @Service @Controller

                       @Component
                            |
           -------------------------------------
           |                |                  |
         @Service       @Repository      @Controller

### @Service
* Used to mark a component as business layer bean

```
@Service
public class MediaService{ 

}
```

### @Controller
* Used to mark a component as spring mvc controller
* Used to mark a component as business layer bean

```
@Controller
public class MediaController{ 

}
```

### @Repository
* Used to mark a component as DAO layer bean
```
@Repository
public class MediaRepository{ 

}
```

* @Repository has automatic persistence exception translation enabled so ORM/persistence framework/native exceptions will be automatically translated to **@DataAccessException**

* To enable exception translation we need t declare our own **PersistenceExceptionTranslationPostProcessor** bean

```
@Bean
public PersistenceExceptionTranslationPostProcessor exceptionTranslation() {
    return new PersistenceExceptionTranslationPostProcessor();
}
```


## Spring Boot Annotations

### @SpringBootApplication
* mark the main class of Spring boot application
* @SpringBootAppplication = @Configuration + @EnableAutoConfiguration + ComponentScan


### @EnableAutoConfiguration
* Use it to instruct spring to auto configure beans
* Always  use it with @Configuration

```
@Configuration
@EnableAutoConfiguration
public class AppConfig{ }
```


### @ConditionalOnClass/ConditionalOnMissingClass
* Spring will only use @Configuration class based on the presence/absence on mentioned class

```
@Configuration
@ConditionalOnClass(DataSource.class)
class MyCustomDataSource{ }
```

### @ConditionalOnBean/ConditionalOnMissingBean 
```
@Bean
@ConditionalOnBean(name="dataSource")
CustomDataSource MyCustomDataSource() { }
```

### @ConditionalOnProperty
* Make conditions on the value of property.

```
@Bean
@ConditionalOnProperty(name="dataSource", havingValue="local")
CustomDataSource MyCustomDataSource() { }
```

### @ConditionalOnWebApplication /ConditionalOnNotWebApplication 

```
@ConditionalOnWebApplication
MetricsController metricsController () {
    // ...
}
```
## Bean validation
* use following dependency-
```
1)either use - 
	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-validation</artifactId>
	</dependency>
2)or use(totally different then hibernate persistence layer) -
	<dependency>
    		<groupId>org.hibernate.validator</groupId>
    		<artifactId>hibernate-validator</artifactId>
    		<version>8.0.0.Final</version>
	</dependency>
```
* Below is list of bean validiation annotation-
```
    @NotNull validates that the annotated property value is not null.
    @AssertTrue validates that the annotated property value is true.
    @Size validates that the annotated property value has a size between the attributes min and max; can be applied to String, Collection, Map, and array properties.
    @Min validates that the annotated property has a value no smaller than the value attribute.
    @Max validates that the annotated property has a value no larger than the value attribute.
    @Email validates that the annotated property is a valid email address.

Some annotations accept additional attributes, but the message attribute is common to all of them. This is the message that will usually be rendered when the value of the respective property fails validation.

And some additional annotations that can be found in the JSR:

    @NotEmpty validates that the property is not null or empty; can be applied to String, Collection, Map or Array values.
    @NotBlank can be applied only to text values and validates that the property is not null or whitespace.
    @Positive and @PositiveOrZero apply to numeric values and validate that they are strictly positive, or positive including 0.
    @Negative and @NegativeOrZero apply to numeric values and validate that they are strictly negative, or negative including 0.
    @Past and @PastOrPresent validate that a date value is in the past or the past including the present; can be applied to date types including those added in Java 8.
    @Future and @FutureOrPresent validate that a date value is in the future, or in the future including the present.
```

# Common Problems
## How to save enums as string in DB
* receive enums as String from DTO
* annotate model class entry
```
@Enumerated(EnumType.STRING)
private Difficulty difficulty;
```
## Upload file and send DTO data to backend
* use "form-data" and send DTO data as Json string ( text type) and attach file (file type)
* convert DTO string data in to Java DTO object by using "ObjectMapper"
```
public void createNewObjectWithImage(@RequestParam("model") String model, @RequestParam(value = "file", required = false) MultipartFile file){
...
...
ObjectMapper mapper = new ObjectMapper();
ModelDTO modelDTO = mapper.readValue(model, ModelDTO.class);
....
....
}
```

# Spring Boot Rest service -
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

# Enable SSL in Spring Boot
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

# Handle Multiple DTO(Simple Data and file upload) in rest API
```
    @PostMapping(value = "/reader", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    String handleData(@RequestParam("eventId") String id, @RequestPart(required = false) MultipartFile imageFile) {
    }
```

# Handle Multiple DTO in rest API with file upload
```
    @PostMapping(value = "/reader", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    String handleData(@RequestPart IdentificationInfo identificationInfo,
                                  @RequestPart ReadingDto readingDto,
                                  @RequestPart(required = false) MultipartFile loadFile)) {
   }
```

# Spring Security
## Authentication Strategies
* Basic form
* Digest
* X.509 certificates

## Terms
### Principal
* Authentication is logged in user. Authentication object save principal information
* A user or service can have multiple auth principal
* Spring Sec check auth-prin to check authorization(access rights and privileges) information

* spring-security-core and spring-security-config is the main module for authentication and authorization

* Following is the dependency-
```
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-security</artifactId>
		</dependency>
```

* As soon as spring detects spring security jar file in classpath then it will configure form based authentication and configure test user "user" and password and provides bare minimum authentication infra

* Spring boot enable security by using - "org.springframework.boot.autoconfigure.security.servlet.SecurityAutoConfiguration" class. SecurityAutoConfiguration class enables security based on availability of DefaultAuthenticationEventPublisher class and this class will only be available when spring security jar is available in class path-
```

@Configuration(
    proxyBeanMethods = false
)
@ConditionalOnClass({DefaultAuthenticationEventPublisher.class})-----> Enable spring sec condition
@EnableConfigurationProperties({SecurityProperties.class})
@Import({SpringBootWebSecurityConfiguration.class, WebSecurityEnablerConfiguration.class, SecurityDataConfiguration.class, ErrorPageSecurityFilterConfiguration.class})
public class SecurityAutoConfiguration {
  ...
}
```
```
package org.springframework.security.authentication;

import ...;

public class DefaultAuthenticationEventPublisher implements AuthenticationEventPublisher, ApplicationEventPublisherAware {
   ...
}
```
* Basically for default security, SecurityAutoConfiguration class import "SpringBootWebSecurityConfiguration" and "SpringBootWebSecurityConfiguration" enables "DefaultWebSecurity" which will enables "WebSecurityConfigurerAdapter" and "SecurityFilterChain" classes

* Web app security is basically based on Filters. Keep in mind that a filter can veto handling of incoming request and filters support ordering in filter chain. Container receives the request and filter and then send it to underlying servlet based on the path-
![](https://raw.githubusercontent.com/spring-guides/top-spring-security-architecture/main/images/filters.png) 

* Spring security provides filtering -
![](https://raw.githubusercontent.com/spring-guides/top-spring-security-architecture/main/images/security-filters.png)

* Spring security can also creates filter chains based on the request path-
![](https://raw.githubusercontent.com/spring-guides/top-spring-security-architecture/main/images/security-filters-dispatch.png)

* Following are pre defined important filters-
1. BasicAuthenticationFilter: Tries to find a Basic Auth HTTP Header on the request and if found, tries to authenticate the user with the header’s username and password.
2. UsernamePasswordAuthenticationFilter: Tries to find a username/password request parameter/POST body and if found, tries to authenticate the user with those values.
3. DefaultLoginPageGeneratingFilter: Generates a login page for you, if you don’t explicitly disable that feature. THIS filter is why you get a default login page when enabling Spring Security.
4. DefaultLogoutPageGeneratingFilter: Generates a logout page for you, if you don’t explicitly disable that feature.
5. FilterSecurityInterceptor: Does your authorization.

* AuthenticationManager is basic interface to support authentication. ProviderManager implements it and ProviderManager again provides various AuthenticationProvider(CAS/DAO/LDAP/OpenID/JWT etc) implementation. AuthenticationProviders are usually tried in order until one provides a non-null response. A non-null response indicates the provider had authority to decide on the authentication request and no further providers are tried.
1. DaoAuthenticationProvider uses UserDetailsService for authentication. UserDeatilsService is interface and has various implementation and one of the important is JDBCDaoImpl(https://docs.spring.io/spring-security/site/docs/current/api/org/springframework/security/core/userdetails/jdbc/JdbcDaoImpl.html) which by default needs by default two tables "users" and "authorities". User table contains the "username", "password"and "enabled" fields and authorities Table must contains "username" and "authority" columns. Ultimate aim of using "UserDetailsService" is to get the "UserDetails" object.
2. JwtAuthenticationProvider provides support to handle JWT tokens based authentication
3. OAuth2LoginAuthenticationProvider handles OAuth2 bases authentication
4. LdapAuthenticationProvider authenticates against an LDAP server. 

* To configure security in SpringBoot, do following
1. Use @EnableWebSecurity annotation
2. Implement "WebSecurityConfigurerAdapter" class and use "UserDetailsService" or use "AuthenticationProvider" ifyou do not have access to username/password

* A security filter chain (or, equivalently, a WebSecurityConfigurerAdapter) has a request matcher that is used to decide whether to apply it to an HTTP request. WebSecurityConfigurerAdapter can configure "UserDeatilsService" -
```
       @Override
	public void configure(AuthenticationManagerBuilder auth) throws Exception
	{
               // Configure user details service if you have access to username/password
		auth.userDetailsService(customUserDetailsService).passwordEncoder(passwordEncoder());
                 /* or use In Memory authentication
                 auth.inMemoryAuthentication().withUser("user").password("password").roles("USER").and().withUser("admin").password("password")
                    .roles("USER", "ADMIN");
                 */
	}

         @Bean
         PasswordEncoder passwordEncoder(){
              return new BCryptPasswordEncoder();
         }
}
```

* For password encoding either create it by yourself or usebelow. This will check incoming hashed password and find the algo automatically-
```
@Bean
public PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}

```

* If you do not have username/password access then create "AuthenticationProvider" bean-
```
    @Bean
    public AuthenticationProvider authenticationProvider() {
        return new CustomeAuthenticationProvider extends AuthenticationProvider{
          Authentication authenticate(Authentication authentication){
            ...
            ...
          }        
        }
    }
```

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
    management.endpoints.web.base-path=/actuator
    management.endpoints.web.exposure.include="*" /* For web app -heapdump, logfile, prometheus, 
                                                     Generic - auditevents, beans, caches, conditions, 
                                                               configprops, env, flyway, health, httpexchanges, 
                                                               info, integrationgraph, loggers, liquibase, metrics,
                                                               mappings, quartz, scheduledtasks, sessions, shutdown, 
                                                               startup, threaddump
                                                 */
    management.endpoint.health.show-details=always
    management.server.port=9093
```

3.By default all endpoints except "shutdown" are enabled. To enable individual endpoint  use below
   
```
management.endpoints.enabled-by-default=false
management.endpoint.info.enabled=true
```

3. Following are the important endpoints-
* /health – Shows application health information (a simple ‘status’ when accessed over an unauthenticated connection or full message details when authenticated). It is not sensitive by default.
* /info – Displays arbitrary application info. Not sensitive by default.
* /metrics – Shows ‘metrics’ information for the current application. It is also sensitive by default.
* /trace – Displays trace information (by default the last few HTTP requests).

4. You can also manage logging of components at runtime by using actuator
```
post ""configuredLevel": null" to http://localhost:9093/actuator/loggers/<package name>
```

5. Important read - 
```
https://betterprogramming.pub/how-to-monitor-a-spring-boot-app-with-prometheus-and-grafana-22e2338f97fc
https://www.studytonight.com/post/setup-fluent-bit-with-elasticsearch-and-kibana-efk-for-log-management-on-linux-machine-non-kubernetes
https://www.studytonight.com/post/efk-stack-setup-elasticsearch-fluentbit-and-kibana-for-kubernetes-log-management
```

# Object Mapper
* Use to serialize Java objects into JSON and de-serialize JSON string into Java objects

* Dependency
```
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
        <version>2.10.4</version>
    </dependency>
```
 
* com.fasterxml.jackson.core.jackson-databind dependency will also transitively add the following libraries to the classpath:
** jackson-annotations-2.9.8.jar
** jackson-core-2.9.8.jar
** jackson-databind-2.9.8.jar

* Use
```
// import
import com.fasterxml.jackson.databind.ObjectMapper;

// Object to JSON
ObjectMapper objectMapper = new ObjectMapper();
Car car = new Car("Suzuki", "Ignis");
String carAsString = objectMapper.writeValueAsString(car);

// JSON to JSON Object
String json = "{ \"company\" : \"Suzuki\", \"model\" : \"Ignis\" }";
JsonNode jsonNodeObj = objectMapper.readTree(json);

//Converting Json in Java map
String json = "{ \"company\" : \"Suzuki\", \"model\" : \"Ignis\" }";
Map<String, Object> map 
  = objectMapper.readValue(json, new TypeReference<Map<String,Object>>(){});


//Converting Json in Java list
String jsonCarArray = 
  "[{ \"company\" : \"Suzuki\", \"model\" : \"Ignis\" }, { \"company\" : \"Suzuki\", \"model\" : \"Vitara\" }]";
List<Car> listCar = objectMapper.readValue(jsonCarArray, new TypeReference<List<Car>>(){});
```

# Lombok integration with Springboot
* Add depenendecy
```
<dependency>
	<groupId>org.projectlombok</groupId>
	<artifactId>lombok</artifactId>
	<optional>true</optional>
</dependency>
```
* Modify plugin section of "spring-boot-maven-plugin"
```
<build>
	<plugins>
		<plugin>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-maven-plugin</artifactId>
			<configuration>
				<excludes>
					<exclude>
						<groupId>org.projectlombok</groupId>
						<artifactId>lombok</artifactId>
					</exclude>
				</excludes>
			</configuration>
		</plugin>
	</plugins>
</build>
```

* Start using the lombok annotation

# API path prefix for every request url
* set following 
```
server.servlet.context-path=<prefix like "/api/v1">
```

# Model Mapper
* Use to convert DTO to model.

* Dependency
```
        <dependency>
            <groupId>org.modelmapper</groupId>
            <artifactId>modelmapper</artifactId>
            <version>3.1.0</version>
        </dependency>
```

* Define model mapper bean
```
 @Bean
    public ModelMapper modelMapper() {
        return new ModelMapper();
    }
```

* Use model mapper after autowiring
```
// import 
import org.modelmapper.ModelMapper;

// convert DTO to model
Proposal proposal = modelMapper.map(proposalDto, Proposal.class);
```

# Rest API documentation by using Open API
* Add dependency
```
For spring boot 2-
-------------------
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-ui</artifactId>
    <version>1.6.4</version>
</dependency>

For spring boot 3-
-------------------
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.0.0</version>
</dependency>
```

* By default api documentation will be available at - http://localhost:8080/v3/api-docs but to use custom api docs path, use below property-
```
springdoc.api-docs.path=/api-docs
```

* Configure Open API bean
```
@Configuration
public class OpenApiConfig {

    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
                .components(new Components())
                .info(new Info()
                        .title("Store API")
                        .description(
                        "Project implemented with Spring Boot and Java 8.")
                        .contact(new Contact().name("Test Dev").url("https://github.com/testdev")));
    }
}
```

* Use below to document-
```
@Tag(name = "Store", description = "Endpoints for store operations")
@RequiredArgsConstructor
@RestController
@RequestMapping("/store")
@Validated
public class StoreRestController {

    @Operation(summary = "Get storeinfo", description = "Get store info by id", tags = { "Store" })
    @Parameter(in= ParameterIn.HEADER, description = "Authorization token", name = "X-Auth-Token", content = @Content(schema = @Schema(type = "string")))
    @ApiResponses(value = {
            @ApiResponse(responseCode = "200", description = "Successful operation",
                    content = @Content(schema = @Schema(implementation = BookInfo.class))),
            @ApiResponse(responseCode = "400", description = "Book with given id does not exist.", content = @Content)
    })
```

* By default if you access api-doc(http://localhost:8080/v3/api-docs) it will be json format, For yaml format use url http://localhost:8080/v3/api-docs.yaml -
```
{
  "openapi": "3.0.1",
  "info": {
    "title": "OpenAPI definition",
    "version": "v0"
  },
  "servers": [
    {
      "url": "http://localhost:9094/",
      "description": "Generated server url"
    }
  ],
  "paths": {
    "/user/location": {
      "post": {
        "tags": [
          "user-location-controller"
        ],
        "operationId": "saveUserLocation",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/UserLocationDto"
              }
            }
          },
          "required": true
        },
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "type": "string"
                }
              }
            }
          }
        }
      }
    }
  },
  "components": {
    "schemas": {
      "UserLocationDto": {
        "type": "object"
      }
    }
  }
}
```

* By default "swaggerdoc-openapi" dependency includes swagger ui dependency so we can access html ui be using "http://localhost:9094/swagger-ui.html". To change swagger ui path, use below property-
```
springdoc.swagger-ui.path=/<swaggerui_custom_path>.html
```

* We can also sort API path in order of their HTTP methods by using below property-
```
swaggerdoc.swagger-ui.operationSorter=method
```

# Springboot + Prometheus + Grafana monitoring
## actuator
* add dependency
```
<dependency>
 <groupId>org.springframework.boot</groupId>
 <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

* add config
```
management:
  endpoint:
    metrics:
      enabled: true
    prometheus:
      enabled: true
  endpoints:
    web:
      exposure:
        include: prometheus
```

* Should be able to see actuator prometheus logs at http://localhost:8080/actuator/prometheus

## For prometheus-
* add dependency
```
<dependency>
 <groupId>io.micrometer</groupId>
 <artifactId>micrometer-regeistry-prometheus</artifactId>
 <scope>runtime</scope>
</dependency>
```

* download proemtheus package and configure below in prometheus.yaml
```
scrape_configs:
  - job_name: 'prometheus' # Job to scrape Prometheus metrics
    scrape_interval: 5s
    static_configs:
      - targets: ['localhost:9090']
  - job_name: "<job name>"
    scrape_interval: 2s
    metrics_path: <metrics path e,g. - /actuator/prometheus>
    static_configs:
      - targets: ["localhost:8080"] -------> spring app port from where to read metrics
```

* Run the server. Should be able to see prometheus UI-http://localhost:9090

## Grafana
* download it and run. Configure data source for observability
* Add prometheus data source
* add template dashboard provided by micrometer website - https://grafana.com/grafana/dashboards/4701

# SpringBoot Redis integration
* Spring boot and Redis can be integrated in 2 different flavours-
1. Redis as Cache provider
2. Redis as NoSQL Database

## Redis dependency
```
Either add -
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>

Or add -

<dependency>
    <groupId>org.springframework.data</groupId>
    <artifactId>spring-data-redis</artifactId>
    <version>3.1.0</version>
</dependency>

<dependency>
    <groupId>redis.clients</groupId>
    <artifactId>jedis</artifactId>
    <version>5.0.0-beta1</version>
</dependency>
```

## Redis as Cache provider
* Do 3 things to enable redis caching-
1. Enable redis configuration
```
spring.cache.type=redis
spring.redis.host=localhost
spring.redis.port=6379
``` 
2. Activate cching in springboot appliction by using "EnableCaching" annotation

3. Enable entity caching by using -
```
@Cachable(values="products", key="#productId", unless="#product.count < 1000")
@CachePut(values="products", key="#product.id")
@CacheEvict(values="products", allEntries=true)
```
## Redis as NoSQL Database

https://developer.redis.com/develop/java/redis-and-spring-course/lesson_2
# Java Annotations
### @Nullable
Used to annotate that a parameter will accept null values. It is needed for code analyzer tools.

### @Inject
* generic Java specific annotation.
* Work like @Autowired.  
* @Autowired is spring specific but @Inject is generic
* Useful if you want to change IOC container (from Spring to Google Guice)
# References

### Good Readings-
#### Spring Framework
    1-https://www.baeldung.com/spring-core-annotations
    2-https://www.baeldung.com/spring-mvc-annotations
    3-https://www.baeldung.com/spring-boot-annotations
    4-https://stackoverflow.com/questions/51938056/spring-boot-upload-form-data-and-file
#### Spring Security
    1-https://kariera.future-processing.pl/blog/exploring-spring-boot-and-spring-security-custom-token-based-authentication-of-rest-services-with-spring-security-and-pinch-of-spring-java-configuration-and-spring-integration-testing/
    2-https://www.callicoder.com/spring-boot-spring-security-jwt-mysql-react-app-part-1/
#### Object mapper
    1-https://www.baeldung.com/jackson-object-mapper-tutorial