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

# POJO
* Any java class which **does not have any framework** reference
* No restriction on instance variables access modifier
* No restriction on getter/setter method naming convention

# Java Bean
* all properties should be private
* getter/setter must have predefinedFormat - get<FiledName>/set<FieldName>
* Must implements "Serializable" interface
* must have "no-arg" c'tor

# Serialization/De-serialzation
* platform independent process to convert non static instance/properties of object into byte stream and vice versa
* classes must implements "Serializable" interface
* can not marshal static fields
* use following methods to write and read objects-
```
ObjectOutputStream
-public final void writeObject(Object o) throws IOException;

ObjectInputStream
-public final Object readObject() throws IOException, ClassNotFoundException;
```
* If base class is Serializable then all sub class are Serializable 
* If a Serializable object hold reference of other object then reference object should be Serializable otherwise "NotSerializableException" will be thrown. Use "transient" keyword to avoid the NotSerializableException
* Serial version id (private static final long serialVersionUID = 1L;) should be same during marshaling/unmarshaling process otherwise "InvalidClassException" will be thrown.

## Custom Serialization
* By default Java handles object serialization but user can also develop custom marshaling code to handle serialization of "transient" fields.
* Provide definition of these 2 methods in class-
```
private void writeObject(ObjectOutputStream out) throws IOException;
private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException;
``` 
* e.g
```
public class Entity implements Serializable {
    private static final long serialVersionUID = 1L;
    private transient Address address;
    private Person person;

    // setters/getters methods

    private void writeObject(ObjectOutputStream oos) 
      throws IOException {
        oos.defaultWriteObject();
        oos.writeObject(address.getHouseId());
    }

    private void readObject(ObjectInputStream ois) 
      throws ClassNotFoundException, IOException {
        ois.defaultReadObject();
        Integer houseId = (Integer) ois.readObject();
        Address a = new Address();
        a.setHouseId(houseId );
        this.setAddress(a);
    }
}
```


# Clone
* Implement "Cloneable" interface
* for shallow copy, override below method-
```
protected Object clone() throws CloneNotSupportedException {
    return super.clone();
  }
```

* For deep copy override clone method like -
```
public class Person implements Cloneable{
    public int age;
    public Info info;

    public Person() {
        age = 0;
        info = new Info("na");
    }

    public Person(int age, String name) {
        this.age = age;
        info = new Info(name);
    }

    protected Object clone() throws CloneNotSupportedException {
       Person tempPerson = new Person(this.age, this.info.name);
       return tempPerson;
    }

    public String toString() {
        return "Person[" + age + "," + info.name +"]";
    }
}
```

# Singleton
## Serialization problem
* use readResolve method to handle it and return object by using "getInstance" method
```
protected Object readResolve() {
    return getInstance();
}
```

## Cloning problem
* Override clone method and throw "CloneNotSupportedException" exception
```
@Override
  protected Object clone() throws CloneNotSupportedException 
  {
    throw new CloneNotSupportedException();
  }
```

# Java Startup Flags-
* -XmsNg to set initial size
* -XmxNg to set maximum size
* -XX:NewRatio=N ratio of the young generation to the old generation
* -XX:NewSize=N initial size of the young generariton
* -XX:MaxNewSize=N maximum size of the young generation

 
# Java Threading
## wait-notify
## mutex
## Semaphore