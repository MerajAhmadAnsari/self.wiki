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

# Java 8 Method References
* Syntactic suger to create lambda expression from existing method reference
* Instead of providing method body, existing class or object's method can be refereed

# Java 8 Lambda
* Introduced in java 8 to support functional programming. 
* Used to define anonymous method which will work as instance s of functional interfaces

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
### Hashcode equals contract
*if two objects are equal to each other based on equals() method, then the hash code must be the same, but if the hash code is the same, then equals() can return false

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

# Object class methods
```
    protected Object clone() throws CloneNotSupportedException
          Creates and returns a copy of this object.
    protected void finalize() throws Throwable
          Called by the garbage collector on an object when garbage
          collection determines that there are no more references to the object
    public final Class getClass()
          Returns the runtime class of an object.
    public int hashCode()
          Returns a hash code value for the object.
    public boolean equals(Object obj)
          Indicates whether some other object is "equal to" this one.
    public String toString()
          Returns a string representation of the object.

    public final void notify()
    public final void notifyAll()
    public final void wait()
    public final void wait(long timeout)
    public final void wait(long timeout, int nanos)

```

# Marker interface
* interface with no method or constant
* Provide additional run time information so the compiler and JVM have additional information about object. Marker interface is the indication to JVM that we can call a specfic function
* They are prone to code smells and newer suggestion is to use annotations.
* Serializable, Cloneable and Remote are the well known example of marker/tagging interface
* Custom marker interface
```
1- create an marker interface
public interface Deletable{
}

2- implement this interface
public DbEntity implements Deletable{
 ----
 ----
}

3-write custom implementation mentioning Deletable interface
public class DbDao {
 ----
 ---
 public boolean delete(Object obj){
   if (!(obj instanceOf Deletable) -----> Indication to JVM
       return false
   // delete object

   return true
 }
}
```
 

# Serialization

# Cloneing

# Java Singleton

# Can a class override static method of class? What type of error it will face after overriding?
* yes, subclass can override it but only base class implementation will be visible during polymorphic method access. The version of the hidden static method that gets invoked depends on whether it is invoked from the superclass or the subclass.
* No compilation/run time error will be raised by system.
```

-------------------------------------------------------------+----------------------------------------
  	                       Superclass Instance Method 	Superclass Static Method
-------------------------------------------------------------+----------------------------------------
Subclass Instance Method  | 	Overrides 	             |  Generates a compile-time error
Subclass Static Method 	  | Generates a compile-time error   | 	Hides
-------------------------------------------------------------+----------------------------------------

class Base {
    public static void sayHello() {
        System.out.println("static base hello");
    }
}

class Sub extends Base{
    public static void sayHello() {
        System.out.println("static sub hello");
    }
}

public class StaticOverrideTest {

    public static void main(String[] args) {
        // This is polymorphism
        Base b = new Sub();
        b.sayHello(); /*Output is - static base hello*/

        // This is not polymorphism
        Sub s = new Sub();
        s.sayHello(); /*Output is - static sub hello*/

    }
}
```

# Overriding method with visibility change
* The access specifier for an overriding method can allow more, but not less, access than the overridden method. For example, a protected instance method in the super class can be made public, but not private, in the subclass.

# Java 8 questions
## Find the duplicate element in the given integer list
```
import java.util.*;
import java.util.function.Function;
import java.util.stream.Collectors;

public class FindDuplicateIntegersInArray {

    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(5, 13, 4, 21, 13, 27, 2, 59, 59, 34);

        // Solution 1
        List<Integer> l1 = list.stream().collect(Collectors.groupingBy(Function.identity(), Collectors.counting())).entrySet().stream()
                .filter( entry -> entry.getValue() > 1).map(entry -> entry.getKey()).collect(Collectors.toList());
        System.out.println("Solution 1");
        l1.forEach(System.out::println);

        // Solution 2
        System.out.println("Solution 2");
        list.stream().filter( item -> Collections.frequency(list, item) > 1).collect(Collectors.toSet()).forEach(System.out::println);


        // Solution 3
        System.out.println("Solution 3");
        list.stream().filter( item -> Collections.frequency(list, item) > 1)
                .collect(Collectors.groupingBy(Function.identity(), Collectors.counting())).entrySet().stream().forEach(System.out::println);

        // Solution 4
        System.out.println("Solution 4");
        Set<Integer> set = new HashSet<>();
        list.stream().filter(item -> !set.add(item)).collect(Collectors.toList()).forEach(System.out::println);
    }
}

```

## Multiply 2 numbers by using functional interface
```
import java.util.function.BiFunction;

public class Multiply2NumByFuncInterface {
    public static void main(String[] args) {
        BiFunction<Integer, Integer, Integer> mutFn = (a, b) -> a*b;
        System.out.println(mutFn.apply(2, 6));
    }
}
```

## Count the number of words in given string("hello how are you you are dumb")
```
import java.util.function.Function;
import java.util.stream.Collectors;
import java.util.stream.Stream;

public class CountNumOfWordInGivenString {
    public static void main(String[] args) {
        String str = "hello how are you you are dumb";

        // Solution 1
        System.out.println("Solution 1");
        Stream<String> stringStream1 = Stream.of(str.split(" "));
        stringStream1.collect(Collectors.groupingBy(Function.identity(), Collectors.counting())).entrySet().forEach(System.out::println);
    }
}
```

## Find the top 5 employees salary and Find the salary of employees after 3rd highest salary
```
import java.util.Comparator;
import java.util.List;
import java.util.Objects;
import java.util.stream.Collectors;

class Employee {
    int id;
    String name;
    int salary;

    public Employee(int id, String name, int salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getSalary() {
        return salary;
    }

    public void setSalary(int salary) {
        this.salary = salary;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Employee employee = (Employee) o;
        return id == employee.id && salary == employee.salary && Objects.equals(name, employee.name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id, name, salary);
    }

    @Override
    public String toString() {
        final StringBuffer sb = new StringBuffer("Employee{");
        sb.append("id=").append(id);
        sb.append(", name='").append(name).append('\'');
        sb.append(", salary=").append(salary);
        sb.append('}');
        return sb.toString();
    }
}
public class EmployeeTest {

    public static void main(String[] args) {
        List<Employee> empList = List.of(
                new Employee(1, "emp1", 2000),
                new Employee(2, "emp2", 5000),
                new Employee(3, "emp3", 4000),
                new Employee(4, "emp4", 8000),
                new Employee(5, "emp5", 1000),
                new Employee(6, "emp6", 4000));

        // Sort salary
        System.out.println("Sorting based on salary and name in asc order");
        empList.stream()
                .sorted(Comparator.comparing(Employee::getSalary).thenComparing(Employee::getName))
                .collect(Collectors.toList())
                .forEach(System.out::println);

        System.out.println("\nSorting based on salary and name in desc order");
        empList.stream()
                .sorted(Comparator.comparing(Employee::getSalary).thenComparing(Employee::getName).reversed())
                .collect(Collectors.toList())
                .forEach(System.out::println);


        // top 3 employee salary
        System.out.println("\nFind top 3 employee based on salary");
        empList.stream()
                .sorted(Comparator.comparing(Employee::getSalary).reversed())
                .limit(3)
                .collect(Collectors.toList())
                .forEach(System.out::println);

        // top 3 employee salary
        System.out.println("\nFind 4th employee based on salary");
        empList.stream()
                .sorted(Comparator.comparing(Employee::getSalary).reversed().thenComparing(Employee::getName))
                .skip(3)
                .limit(1)
                .collect(Collectors.toList())
                .forEach(System.out::println);
    }
}
```

## Sub string counter problem(str = "abcabcabc", substr="abc")

## Given an array of integers, find all the numbers of element which are greater than its right elements(arr = [17, 5, 8, 13, 16, 1, 2] in o(n)

## Delete middle of linked list in o(n)

## Reverse link list

## implement stack by using 1 D array

## well form-ness of brackets

## Find second highest number in integer array with loop or with out loop

## use 3 threads to print 1-10 numbers

## use 2 threads to print even and odd number
```
public class EvenOddThreadNumberPrint {

    int num = 1;
    final int MAX = 10;
    Thread oddThread;
    Thread evenThread;

    Runnable evenWorker = () -> {
        synchronized(this) {
            while (num < MAX)
            {
                if (num % 2 != 0) {
                    try {
                        System.out.println("\t\t\t\t\t\t\t\t\t\t\t\t\tEven Thread  is waiting....");
                        wait();
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                }

                System.out.println("\t\t\t\t\t\t\t\t\t\t\t\t\tEven Thread : " + num);
                num++;
                notify();
                System.out.println("\t\t\t\t\t\t\t\t\t\t\t\t\tEven Thread  is notifying to other thread....");
            }
        }
    };

    Runnable oddWorker = () -> {
        synchronized(this) {
            while (num < MAX)
            {
                if (num % 2 == 0) {
                    try {
                        System.out.println("Odd Thread  is waiting....");
                        wait();
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                }

                System.out.println("Odd Thread  : " + num);
                num++;
                notify();
                System.out.println("Odd Thread  is notifying to other thread....");
            }
        }
    };

    public void startThread(){
        oddThread = new Thread(oddWorker);
        evenThread= new Thread(evenWorker);
        oddThread.start();
        evenThread.start();
    }

    public static void main(String[] args) {

        new EvenOddThreadNumberPrint().startThread();
    }
}
```

# Java generic questions
## Can we use equals operator for double 

## Is it OK to call abstract method from c'tor

## Expose SOAP endpoint in spring boot

## Design immutable class with mutable field

## PermGen vs Metaspace


https://medium.com/thefreshwrites/java-8-stream-api-interview-questions-and-answers-dd559ebffb35
https://blog.devgenius.io/java-8-coding-and-programming-interview-questions-and-answers-62512c44f062
https://www.educative.io/answers/how-to-calculate-a-frequency-map-in-java-8p
https://mindmajix.com/java-stream-interview-questions
https://www.interviewbit.com/java-8-interview-questions/
https://www.baeldung.com/java-8-interview-questions


