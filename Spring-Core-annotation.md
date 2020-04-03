Packages mainly responsible for DI-

    1.org.springframework.beans.factory.annotation
    2.org.springframework.context.annotation 

# Spring Core Annotations

## @Autowired - 
* mark a dependency which Spring is going to resolve and inject. 
* Used with c'tor, setter or field
* @autowired(required=true) has required with default value "true", if no suitable dependency is found to wire then exception is thrown else nothing is wired.
* By default Spring resolve entities by type. If 2 entities of same type are found then spring will throw a fatal exception
* If we use @Autowired c'tor injection then all c'tor params are mandatory

## @Bean
* Mark a factory method which instantiate a Spring bean.
* Newly created bean name will be same as method name
* All methods annotated with @Bean must be in @Configuration classes.

## @Qualifier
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

## @Primary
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

## @Required
* Used with setter methods to mark dependencies that we want to populate by using XML, otherwise "BeanInitializationException" will be thrown
```
    @Required
    void setColor(Stringc){...}

    <bean class="com.test.Vehicle">
        <property name="color" value="green">
    </bean>
```

## @Value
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

## @DependsOn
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

## @Lazy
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

## @Lookup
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


## @Scope
* Use @Scope to define the scope of @Component/@Bean
```
@Component
@Scope('prototype")
class Hatchback{}
```





## Good Readings-
    1-https://www.baeldung.com/spring-core-annotations
    2-https://www.baeldung.com/spring-mvc-annotations
    3-https://www.baeldung.com/spring-boot-annotations