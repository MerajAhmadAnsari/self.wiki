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