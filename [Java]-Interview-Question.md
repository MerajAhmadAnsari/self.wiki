# SOLID principles
* S - Single Responsibility Principle
* O - Open/Close Principle
* L - Liskov Substitution Principle
* I - Interface Segregation Principle
* D - Dependency Inversion 

## Single Responsibility Principle
* A class should have one and only one reason to change
* Example is JPA API. e.g. EntityManager only responsibility is to perform CRUD operation and not other operation like Security check, logging and validation etc.

## Open/Close Principle
* Software Entities (Class/Modules/function) should be open for extension but closed for modification
* Use "Inheritance" to achieve openness-closeness.
* When we are saying that class is close - it means that class may be in compiled form or in a library
* But it can be open also because we can also be used as parent and client can enhance the functionality by keeping original class functionality intact.

## Liskov Substitution Principle
* Object of super class should be replace-able by object of sub class.
* Override method of sub class should accept same type of parameters like super class.
* This is applicable on method return type also.
* In following example Subclass2 is not overriding "show()" method of base class so it can not replace base class object everywhere. This is violation of Liskov substitution principle.

```
class BaseClass {
    public void show(String type){ }
}

class Subclass1 extends BaseClass {
    @Override
    public void show(String type){ }
}

class Subclass2 extends BaseClass {
    ----
    ----
}
```

## Interface Segregation Principle
* Do not add unwanted methods in interface which client is not going to use.

## Dependency Inversion 
* Entities should depends on abstraction and not concretions.
* High level modules must not be depend on low level modules but they should depend on abstractions

# Java 8 Functional References

# Java 8 Lambda

# Java 8 Optional
* A container object which may or may not contain a non-null value. If a value is present, isPresent() will return true and get() will return the value. 
* Always be careful when using its "orElse()" method. Purpose of this method is to return a value if optional does not have any value. Problem with it is that anything which is written inside orElse will always get executes even though optional does have a value or not
```
String result = Optional.of("test").orElse(methodCallToGetValue()); ----> methodCallToGetValue() will always get executed. JVM wil not do any optimzation
```
* Solution is to use "orElseGet(..)
* Optional is no silver bullet and it may be slow to wrap primitive values in it and also it is not serializable.
* Do not replace every instance of NPE to OPtional container.
* Why it is better than null check-
```
Filter even number and 
int x = list.stream().filter(e -> e%2 == 0).findFirst()
```

# Collections

## HashMap internal working

## Java 8 find unique records by using distinct and toSet

## Java 8 difference between findFirst, findLast

## Purpose of equals and hash methods

# Cross cutting concerns
* Concerns means part of the system divided on the basis of functionality and will be of 2 type-
1 Core Concerns 
* Specific functionality of the system

2 Cross cutting/system wide concerns
* The crosscutting concern is a concern which is applicable throughout the application and it affects the entire application like logging and security

# Multi threading
## Synchronized block

## Locks

## CountdownLatch

## Phaser


## Executor framework


## Java 8 difference between stream and parallel stream

## Points to consider during multi threaded program implementation

