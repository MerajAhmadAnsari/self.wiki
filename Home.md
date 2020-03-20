# SQL Join
## Cross Join
    select * from orders JOIN orders;
    select * from orders, orders;

    Just a Cartesian product of one table row with other

## Natural Join
    Tables should have one matching column for Natural join
    Select * from customers NATURAL JOIN orders;

## Inner Join
    Select with join condition
    Select * from customers JOIN orders where customers.customer_id= orders.customer_id;
    Select * from customers JOIN orders where customers.customer_id= orders.customer_id AND orders.amount > 15;

## Left (Outer) Join
    Based on the condition, left table data will be merged with right table and if corresponding to left hand side there         is no matching column then NULL will be present in right table column.

    select * from customers Left Outer Join Using "customer_id) where orders.amount > 15
    select * from customers Left Outer Join Using "customer_id) where orders.order_id is NULL;

## Right (Outer) Join
    Based on the condition, right table data will be merged with left table and if corresponding to right hand side there is no matching column then NULL will be present in left table column.

    select * from customers Right Outer Join Using "customer_id) where orders.amount > 15
    select * from customers Right Outer Join Using "customer_id) where orders.order_id is NULL;


# JPA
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
* * PerProvider must assign primary key by using DB table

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

# Spring Actuator
* Add following dependency-
```
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
  <version>1.4.2.RELEASE</version>
</dependency>
```
* Following are the important endpoints-
1. /health – Shows application health information (a simple ‘status’ when accessed over an unauthenticated connection or full message details when authenticated). It is not sensitive by default.
2. /info – Displays arbitrary application info. Not sensitive by default.
3. /metrics – Shows ‘metrics’ information for the current application. It is also sensitive by default.
4. /trace – Displays trace information (by default the last few HTTP requests). 

# Annotations
* @Nullable
Used to annotate that a parameter will accept null values. It is needed for code analyzer tools.

# Spring boot dev tools
* Add dependency in pom.xml-
```
        <dependency>
            <artifactId>spring-boot-devtools</artifactId>
            <groupId>org.springframework.boot</groupId>
            <optional>true</optional>
        </dependency>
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
    management.endpoints.web.exposure.include=*
    management.endpoint.health.show-details=always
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
# Spring Security
## Good Readings-
    1-https://kariera.future-processing.pl/blog/exploring-spring-boot-and-spring-security-custom-token-based-authentication-of-rest-services-with-spring-security-and-pinch-of-spring-java-configuration-and-spring-integration-testing/
    2-https://www.callicoder.com/spring-boot-spring-security-jwt-mysql-react-app-part-1/