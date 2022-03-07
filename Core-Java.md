# Java multiple inheritence
* Not supported like C++. Reason is Diamond problem. 
* But we can use interfaces and implements multiple interfaces simulatenously

# Java 8 Interfaces
* Can include default method implementaion. Implement method and add "default" keyword. Can create diamond proble if 2 interfaces have same default method and a class in implemting both, so in this case class need to override default method explicitly
* Can also have static method, only visible to interfaces method only. If we implement same type of method in  class(without adding @Override) then it willl class specific method
* We can call interface static method by using classname.static method()

# Abstract classes vs Interface
* abstract class can have abstract and non abstract method but interface can have only abstract method
* abstract classes can have final, nonfinal, static, non static variable but interfaces only contain static  and final variables
* Abstract classes can have public, private, protected member but interface can have only public member

# Java static block
* Used to initialize static variable
* called when class load and before c'tor and only once
* Can have more than 1 static block

# Java initializer block
* Use to execute some code always before c'tor

## POJO
* Any java class which **does not have any framework** reference
* No restriction on instance variables access modifier
* No restriction on getter/setter method naming convention

## Java Bean
* all properties should be private
* getter/setter must have predefinedFormat - get<FiledName>/set<FieldName>
* Must implements "Serializable" interface
* must have "no-arg" c'tor
 
# Java Threading
## wait-notify
## mutex
## Semaphore