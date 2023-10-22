# DB Integration

## Spring Boot JPA base/core dependency
```
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
```
* You often won’t need to specify the driver-class-name since Spring boot can deduce it for most databases from the spring.datasource.url
* spring.datasource.driver-class-name  is same as spring.datasource.driverClassName

## Spring boot PostgreSQL driver integration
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
    spring.datasource.driver-class-name=org.postgresql.Driver
```
3. Add Hibernate properties-
```
    spring.jpa.hibernate.ddl-auto=update
    spring.jpa.show-sql: true
    //spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

## Spring boot MySQL driver integration
1. Add dependency in pom.xml-
```
    <dependency>
      <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
    </dependency>
```
2. Add DB connection properties-
```
    spring.datasource.url=jdbc:mysql://${MYSQL_HOST:localhost}:3306/db_example
    spring.datasource.username=springuser
    spring.datasource.password=springuserpwd
    spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
```
3. Add Hibernate properties-
```
    spring.jpa.hibernate.ddl-auto=update
    spring.jpa.show-sql: true
    //spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQL5InnoDBDialect
```

## Spring boot H2 DB integration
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

# JPA Relationships
## GenerationType 

1. GenerationType.AUTO
* Default generation type
*  delegate responsibility to persistence provider to decide best strategy. 
* Normally persistence provider choose SEQUENCE
2. GenerationType.IDENTITY
* PerProvider must assign primary key by using DB identity column
* For DB point of view it is very good/easy but If used then persistence provider may face Performance hit because it disable batch updates.
3. GenerationType.SEQUENCE
* PerProvider must assign primary key by using DB sequence
* No performance impact
* Client can define custom schema of their choice
* Client can define sequence like -
`CREATE SEQUENCE emp_sequence`
      `INCREMENT BY 1`
      `START WITH 1`
4. GenerationType.TABLE
* Slow and rarely used nowdays.
* PerProvider must assign primary key by using DB table

|   DB name        |AUTO       |        IDENTITY           |              SEQUENCE       |     Table       |
-------------------|-----------|---------------------------|-----------------------------|------------------
|   Oracle         | ---       |        No                 |             Yes             |                 | -------------------|-----------|---------------------------|-----------------------------|------------------
|   PostgreSQL     | ---       |        Yes                |             Yes             |                 | -------------------|-----------|---------------------------|-----------------------------|------------------
|   MySQL          | ---       |        Yes                |             Yes             |                 | -------------------|-----------|---------------------------|-----------------------------|------------------
|  SQL Server      | ---       |        Yes                |             --              |                 | -------------------|-----------|---------------------------|-----------------------------|------------------
|   H2             | ---       |        Yes                |             ---             |                 |

## Mapping
### One to One mapping
There are 3 ways to handle 1-1 mapping-
1. Using a foreign key-

![1-1 mapping image](https://www.baeldung.com/wp-content/uploads/2018/12/1-1_FK.png)

Lets consider the relation ship between user and address. A user can have 1 address. An address can be a independent entity  but a user can not exist without address. So that means user is owning address entity.
* Define non owning entity object(Address) in owning entity
* Annotate newly defined non owning entity with @OneToOne annotation in owning entity(User)
* Define @JoinColumn(name = "<foreign_key_column_name>", referencedColumnName = "<non owning entity primary key name>") annotation in owning entity(User) 

```
    @OneToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "address_id", referencedColumnName = "id")
    private Address address;
```
* Define Owning entity object in non owning entity and annotate it with @OneToOne(mappedBy = "<name of owning entity's non owning object name>")
```
    @OneToOne(mappedBy = "address")
    private User user;
```

**Problem ** with this approach is to use one unwanted foreign key reference column in owning entity

2. Using a shared Primary key-

![1-1 mapping image](https://www.baeldung.com/wp-content/uploads/2018/12/1-1-SK.png)

Instead of creating new "address_id" column in owning entity, mark primary key of non owning entity as foreign key of owning entity.
* At owning side, define non owning entity with @OneToOne(mappedBy = "<reference of owning entity in Non owning entity>") annotation -
```
    @OneToOne(mappedBy = "user", cascade = CascadeType.ALL)
    `private Address address;
```
* At non owning side, define primary key without any generation strategy-
```
   public class Address { 
   @Id
   @Column(name = "id")
   private Long id;
```

* Define owning entity in non woning entity with @OneToOne and @MapsId annotation-
```
    @OneToOne
    @MapsId
    private User user;
```

3. Using a join table-
This depicts non mandatory relationship. Think about user and workstation entity where an user can have/have not workstation and vice versa.

![1-1 mapping image](https://www.baeldung.com/wp-content/uploads/2018/12/1-1-JT.png)

Use Join table to depict optional 1-1 relationship.
* Owning entity can have following fields-
```
    @OneToOne(cascade = CascadeType.ALL)`
    @JoinTable(name = "emp_workstation", `
      joinColumns = 
        { @JoinColumn(name = "employee_id", referencedColumnName = "id") },
          inverseJoinColumns = 
        { @JoinColumn(name = "workstation_id", referencedColumnName = "id") })
    private WorkStation workStation;
```

* Non owning entity can have -
```
    @OneToOne(mappedBy = "workStation")
    private Employee employee;
```

### One to many mapping
* Lets consider the example of "Order" and "OrderItem" table. User table rows can refer one role table entity
 Order<1 ---- M> OrderItem

* Can be classified as -
1. Unidirectional Many to One
* Lets assume OrderItem entity represent "many" side owns the foreign key of "one" side(here Order)
```
@Entiry
public class OrdeItem{

@ManyToOne
private Order order;//Note-1/2
--------------------
--------------------
}
```

Note 1 - By default Hibernate will create foreign key relation ship based on <Entity name>_<pk name> So hibernate will create a new column "order_id" representing as the foreign key relationship

Note 2 - In case custom foreign key column name instead of "order_id", use @JoinColumn(name = "<custom column name>"). 
e.g. - 

```
@Entiry
public class OrdeItem{
@ManyToOne
@JoinColumn(name = "fk_order")
private Order order;
……………………………………………………………………………………
……………………………………………………………………………………
}
```

* To save data, use following code-
```
Order o = em.find(Order.class, 1L); 
OrderItem i = new OrderItem();
i.setOrder(o); 
em.persist(i);
```
2. Unidirectional One to Many
* Define entity like this-

```
@Entity
public class Order {
 
    @OneToMany
    @JoinColumn(name = “fk_order_item”)
    private List<OrderItem> items = new ArrayList<OrderItem>();
    ……………………………………………………………………………………
    ……………………………………………………………………………………
}
```

* Persist data like -
```
Order o = em.find(Order.class, 1L); 
OrderItem i = new OrderItem(); 
o.getItems().add(i); 
em.persist(i);
```

3. Bi-directional One to Many
* Used  to navigate data from both associations
* Define Ownning entit as -
```
@Entity
public class OrderItem {
     @ManyToOne
    @JoinColumn(name = “fk_order”)
    private Order order;
     …
}
```

* Define non-owning entity as -
```
@Entity
public class Order { 
    @OneToMany(mappedBy = “order”)
    private List<OrderItem> items = new ArrayList<OrderItem>(); 
    …
}
```

* Persist entity like -
```
Order o = em.find(Order.class, 1L); 
OrderItem i = new OrderItem();
i.setOrder(o); 
o.getItems().add(i); 
em.persist(i);
```

### Many to many mapping
* Lets consider the scenario of "products" and "stores".
Product can be sold in multiple stores
one store can sell multiple product

* Can be demonstrate by using third table

Classified in following categories-
1. Uni-directional many to many associations
* Define entity as -
```
@Entity
public class Store{

@ManyToMany
@JoinTable(name = “store_product”,
           joinColumns = { @JoinColumn(name = “fk_store”) },
           inverseJoinColumns = { @JoinColumn(name = “fk_product”) })
  private Set<Product> product;
..................
..................
}
```

* Persist entity as-
```
Store s = em.find(Store.class, 1L); 
Product p = new Product(); 
s.getProducts().add(p); 
em.persist(p);
```
2. Bi-directional many to many associations
* Used to navigate association in both directions.
* Define owning entity as -
```
@Entity
public class Store { 
    @ManyToMany
    @JoinTable(name = “store_product”,
           joinColumns = { @JoinColumn(name = “fk_store”) },
           inverseJoinColumns = { @JoinColumn(name = “fk_product”) })
    private Set<Product> products = new HashSet<Product>();
     …
}
```

* Define non-owning entity as -
```
@Entity
public class Product{
     @ManyToMany(mappedBy=”products”)
    private Set<Store> stores = new HashSet<Store>();
     …
}
```
## Javax validation framework
* From Spring Boot 2.3, validation starter is no longer included in web starters. Add it explicitly
```
        <dependency>
            <groupId>javax.validation</groupId>
            <artifactId>validation-api</artifactId>
            <version>2.0.1.Final</version>
        </dependency>
```

## Entity validation
* Use following annotation
```
 @Column(name = "mobile_number", nullable = false)
 String mobileNumber;
```

* Handle "DataIntegrityViolationException" exception. If constraints are not met then JPA will throw exception

# Generic JPA/DB tricks
* Change table column size
```
ALTER TABLE <Table_name> ALTER COLUMN <column name> VARCHAR (255);
```

* Receive enum value from UI and save it in DB, add following annotation
```
    @NotNull
    @Enumerated(EnumType.STRING)
    eOrderAction nextAction;
```

* H2 is not showing anything after login with spring security enabled. Write following line in spring security configure method
```
http.headers().frameOptions().disable();
```

# Spring boot data sql and data update by using scripts
* We can create data by using "schema.sql" and update data by using "data.sql"
* Script base initialization is default for embedded database. 
* For non embedded databases, set following property -
```
spring.sql.init.mode=always  /*always, never, embedded*/  // This is mandatory if we are using any script based operation(schema.sql or data.sql)
```

* Schema based creation and initialization if used with JPA/hibernate initialization then they both can cause error. To avoid set following property-
```
spring.jpa.hibernate.ddl-auto=none  // disable hibernate schema creation and use only script based schema based generation/modification/initialization will be performed
```

* If still hibernate and script based initialization is needed then use below properties to avoid smooth initialization-
```
spring.jpa.defer-datasource-initialization=true
```

* Spring Boot processes the schema-${platform}.sql and data-${platform}.sql files (if present), where platform is the value of spring.sql.init.platform. This allows you to switch to database-specific scripts if necessary. For example, you might choose to set it to the vendor name of the database (hsqldb, h2, oracle, mysql, postgresql, and so on)

* For database initialization, we need to create "data.sql" file for data initialization. If file is in classpath then data will be initilaized by JPA/Hibernate but we need to set following property-
```
spring.jpa.defer-datasource-initialization=true //This is needed so that JPA/Hibernate layer can run script after table creation(@Entity based)
```



# References
http://dolszewski.com/java/save-enum-database-jpa/