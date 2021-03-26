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

## Rule of 0
* if class data is of type movable then do not follow rule of 3 or 5. Compiler will automatically take care of it.
 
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

* Always use initializer list for member data initialization instead of init in ctor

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

# Pre-Processor
* "pragma once" is technically non standard pre-processor for one time header file inclusion. Better solution is sto use "include guard"

# Inheritence
* C++ support multiple inheritence
* Base class ctor will be called first and then derived class ctor
* Derived class dtor will be called first and then base class dtor
* base class can get the assignment of derived class variable because of object slicing but not vice versa.
* pointers and references support polymorphism.
* if base pointer is pointing to derived object then d'tor will be called properly after making base class d'tor virtual. It guarantees that first derived class d'tor are and then base class d'tor will be called by runtime

## Diamond problem
* if a class has 2 parent classes which are derived from common base class then at the time of derived creation 2 times grand parent class's c'tor will be invoked.
* To solve it, make sure both the parent class are using "virtual public" at the time of deriving from grand parent.
```
#include<iostream>
using namespace std;
  
class Base
{
protected:
  string* name;
    
public:
  Base()  { name = new string("base"); cout << "Base's c'tor called" << endl; }
  ~Base()  { delete name; name = NULL; cout << "Base's d'tor called" << endl; }
  
  virtual void print(){ cout<<"Base Name : "<< *name<<endl; };
};

class A : virtual public Base
{
public:
  A():Base()  { cout << "A's c'tor called" << endl; }
  ~A()  { cout << "A's d'tor called" << endl; }
   void print(){ cout<<"A Name : "<< *name<<endl; };
};
  
class B : virtual public Base
{
public:
  B():Base()  { cout << "B's c'tor called" << endl; }
  ~B()  { cout << "B's d'tor called" << endl; }
  void print(){ cout<<"B Name : "<< *name<<endl; };
};
  
class C: public B, public A  // Note the order
{
public:
  C()  { cout << "C's c'tor called" << endl; }
  ~C()  { cout << "C's d'tor called" << endl; }
  void print(){ cout<<"C Name : "<<endl; A::print(); };
};
  
int main()
{
    C c;
    c.print();
    return 0;
}
```

# Templates
* Templates resolved at compile time

## Template function
* Use following to define templated function
```
template<class T>
T max_value(T const& t1, T const& t2)
{
  return t1 < t2 ? t2 : t1;
}
```

* Use following to use templated function
```
 max_value(x, 5);
 max_value(string_1, string_2);
 max_value(personObj_1, personObj_2);
 max_value<double>(22, 30.1); // forcefully use double as T
```
## Template class
* Class member data can be of type Generic
```
template<class T>
class Adder
{
    private:
            T data;
     public:
            Adder(T t1) 
            {
                data = t1;
            }
            T& operator+= (T const& otherValue) {...}
};
```
* Use of templated class
```
int main()
{
Adder<int> integers(0);
integers += 3;

Adder<string> strings("");
strings += "Hello";
strings += "World";

Adder strings(""); // few compiler will deduce type of T
strings += "Hello";
strings += "World";

Adder strings(string(""));// few compiler requires additional info  about "" type
strings += "Hello";
strings += "World";

}
```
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
    private :
        std::string name;
        .....
    public:
        ......
        Person(Person&& other):name(std::move(other.name)) 
        {  
        }
        Person& operator = (Person&& other)
        {
            if (this != &other)
            {
                name = std::move(other.name)l
                other.name.clear(); // needed to avoid double memory free
             }
        }
};
```
* std::move is just a cast
* most of the time for rvalues references, move is faster than copy

# Tuple
* **[TODO]**

# Delegated functions
* **[TODO]**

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
* **[TODO]**
## shared pointers
* **[TODO]**
## weak pointers
* **[TODO]**
## unique pointers
* **[TODO]**

# Exceptions
* std:exception is the base class. User can throw anything like int, string or instance of class
```

Hierarchy-
----------
                               exception
                                   |
    _______________________________|_______________________________
   |                                                               |
logic_error                                                   runtime_error
   |                                                               |
   |---domain_error                                                |---range_error
   |                                                               |
   |---invalid_argument                                            |---overflow_error
   |                                                               |
   |---length_error                                                |---underflow_error
   |                                                               |
   |---out_of_range                                                |---regex_error(C++11)
   |                                                               |
   |---future_error                                                |---system_error(C++11) 
   |                                                               |         |
   |                                                               |         |---ios_base::failure(C++11)
   |                                                               |         |---ios_base::failure(C++11)
   |                                                               |
   |                                                               |----tx_exception(TM TS)
   |                                                                        |
   |                                                                        |---nonexistent_local_time(C++20)
   |                                                                        |---ambiguous_local_time(C++20)
   |                                                                        |---format_error(C++20)


Usage-
------
try
{
....
....
}
catch(out_of_range &e)
{
}
```

* use "e.what()" to get error message
* Exceptions come with their own trade-off. Best for rare situations like - network outage, file io etc
* "noexcept" means that function will not throw exception or it will not throw a exception worth handling. "Move c'tor", "move= operator" or "swap" API's must be noexcept function other wise instead of moving you will get copy functionality



