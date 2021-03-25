# Class
* compiler will generate no args c'tor if no c'tor is defined by user
```
class Person
{
 public : 
         Person() = default;
         Person(int i);
};
```

* use"default" key word to ask compiler to generate default ctor if you have multiple arg ctor

## Copy c'tor
```
class Person
{
 public : 
         Person() = default;
         Person(const Person& otherPerson);
};
```

## Assignment operator
```
class Person
{
 public : 
         Person() = default;
         Person& operator=(const Person& otherPerson);
};
```

## Rule of 3
* if class has any one of d'tor/copy c'tor/ assignment operator then class must have all 3 of them

## Rule of 5
* Rule of 3 with move assignment operator and move copy c'tor
 
## Operator Overloading
* As a class member
```
< return type > < class name >::operator < operator symbol >(< const reference of input class name of same or different type or primitive data type >)
{
  // Implementation
}
```

* As a free function
```
< return type > operator < operator symbol >(<first primitive or const ref class name>, ...< const ref second class name >)
{
  // Implementation
}
```

* Always use initialiser list for member data initialization instead of init in ctor

## Constant-ness
* A way to commit to the compiler that you won't change something.
* To specify "nowhere" pointer, use "0", "NULL" or "nullptr". "nullptr" is more modern way
* assigning const variable to non const variable is error
* for all the "const int * const i" type of problem is to read form "right to left"
```
    const X* p means “p points to an X that is const”: the X object can’t be changed via p.
    X* const p means “p is a const pointer to an X that is non-const”: you can’t change the pointer p itself, but you can change the X object via p.
    const X* const p means “p is a const pointer to an X that is const”: you can’t change the pointer p itself, nor can you change the X object via p.
```

## Diamond problem

# Pre-Processor
* "pragma once" is technically non standard pre-processor for one time header file inclusion. Better solution is sto use "include guard"

# Inheritence
* C++ support multiple inheritence
* Base class ctor will be called first and then derived class ctor
* Derived class dtor will be called first and then base class dtor
* base class can get the assignment of derived class variable because of object slicing but not vice versa.
* pointers and references support polymorphism.

# enum
* "enum class" addition in C++ 17. Use them with fully qualified scope. Benefit is to have enum of same name.
```
enum class NetworkError
{
  OK,
  NOT_OK
};

enum class FileError
{
  OK,
  NOT_OK
};

// use
 FileError fe = FileError::OK
```

# Collections
* use std::array if size is fixed
* use stack, queue, deque, priority_queue, list, vector and map if size is dynamic
* map is ordered and keys must be unique
* multimap allows collisions
* unordered_map and unordered_multimap have quicker adds

# Move semantics and rvalues
* For temp object, instead of copying, just move to the target object so that we can avoid extra copy.
* std::move will do the magic for rvalues
* User defined move ctor or move assignment operator will not stop compiler to generate copy ctor/assignment operator
* Example of move ctor/move assignment operator is 
```
class Person 
{
.....
......
Person(Person&& other);// use std::move if needed
Person& operator = (Person&& other);// use std::move if needed
};
```
* std::move is just a cast
* most of the time for rvalues references, move is faster than copy

# Tuple

# Delegated functions

# Lambda expression
* An expression that does something.
* It is defined as [ ] ( ) { }
```
                   []              ()           {}
                    |               |            |
              Capture clause    Parameters      Body
```
* Compiler generates a class with anonymous function object. Captures clause  specify const member variables
* Define it like below
```
 auto < lambda name > = [] (< comma separated input params >) < mutable > {< function body >};
 auto < lambda name > = [] (< comma separated input params >) < mutable >-> < return type > {< function body >};
eg. auto isOdd = [] (int number) { return number % 2  == 0;};
```
* Capture clause can copy variables of outside scope in lambda body. 
```
Use [ = ] to copy all variables by value, if you need all outside scope variable. Compiler will check lambda body and generate optimize code
Use [ & ] to copy all variables by reference, if you need all outside scope variable. Compiler will check lambda body and generate optimize code
BY default all variable are const values so use mutable to make sure that they are modifiable
```

# smart pointers
## shared pointers
## weak pointers
## unique pointers

