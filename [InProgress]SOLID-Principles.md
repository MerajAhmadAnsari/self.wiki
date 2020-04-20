* S - Single Responsibility Principle
* O - Open/Close Principle
* L - Liskov Substitution Principle
* I - Interface Segregation Principle
* D - Dependency Inversion 

# Single Responsibility Principle
* A class should have one and only one reason to change
* Example is JPA API. e.g. EntityManager only responsibility is to perform CRUD operation and not other operation like Security check, logging and validation etc.

# Open/Close Principle
* Software Entities (Class/Modules/function) should be open for extension but closed for modification
* Use "Inheritance" to achieve openness-closeness.
* When we are saying that class is close - it means that class may be in compiled form or in a library
* But it can be open also because we can also be used as parent and client can enhance the functionality by keeping original class functionality intact.

# Liskov Substitution Principle
