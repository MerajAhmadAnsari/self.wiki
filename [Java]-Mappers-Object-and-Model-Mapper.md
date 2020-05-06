# Object Mapper
* Use to serialize Java objects into JSON and de-serialize JSON string into Java objects

* Dependency
```
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
        <version>2.10.4</version>
    </dependency>
```
 
* com.fasterxml.jackson.core.jackson-databind dependency will also transitively add the following libraries to the classpath:
** jackson-annotations-2.9.8.jar
** jackson-core-2.9.8.jar
** jackson-databind-2.9.8.jar

* Use
```
// import
import com.fasterxml.jackson.databind.ObjectMapper;

// Object to JSON
ObjectMapper objectMapper = new ObjectMapper();
Car car = new Car("Suzuki", "Ignis");
String carAsString = objectMapper.writeValueAsString(car);

// JSON to JSON Object
String json = "{ \"company\" : \"Suzuki\", \"model\" : \"Ignis\" }";
JsonNode jsonNodeObj = objectMapper.readTree(json);

//Converting Json in Java map
String json = "{ \"company\" : \"Suzuki\", \"model\" : \"Ignis\" }";
Map<String, Object> map 
  = objectMapper.readValue(json, new TypeReference<Map<String,Object>>(){});


//Converting Json in Java list
String jsonCarArray = 
  "[{ \"company\" : \"Suzuki\", \"model\" : \"Ignis\" }, { \"company\" : \"Suzuki\", \"model\" : \"Vitara\" }]";
List<Car> listCar = objectMapper.readValue(jsonCarArray, new TypeReference<List<Car>>(){});
```

# Model Mapper
* Use to convert DTO to model.

* Dependency
```
        <dependency>
            <groupId>org.modelmapper</groupId>
            <artifactId>modelmapper</artifactId>
            <version>2.3.7</version>
        </dependency>
```

* Use
```
// import 
import org.modelmapper.ModelMapper;

// convert DTO to model
Proposal proposal = modelMapper.map(proposalDto, Proposal.class);
```

# References
https://www.baeldung.com/jackson-object-mapper-tutorial