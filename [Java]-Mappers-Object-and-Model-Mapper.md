# Object Mapper
*
* Dependency
```
```

* Use
```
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