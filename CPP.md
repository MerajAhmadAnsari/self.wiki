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
