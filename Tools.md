# Maven
* Archtype command for basic java creation
```
mvn archetype:generate -DgroupId=com.mycompany.app -DartifactId=my-app -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.4 -DinteractiveMode=false
```

# Gradle
## Creating gradle project from scratch
```
mkdir testproject
cd testproject
gradle init
```
## settings.gradle file
```
rootProjectName: 'testproject'
includes ('project1', 'project2')
```

## Project structure
```
testproject
|_____build.gradle
|
|______src
|        |________main
|        |         |______java
|        |         |      |_______<source package>
|        |         |
|        |         |______resources
|        |                |_______application.properties
|        |                |_______<SQL files>
|        |________test
|                  |______java
|                         |_______<test source package>
|_____ build
      |_____________classes
      |_____________libs
      |_____________reports
      |_____________resources
      |_____________test-results
```

## Multi Project structure
```
Project with 2 inbuilt project
|_____settings.gradle
|
|______project1---->1st gradle project
|______project2---->2nd gradle project
|_____ gradlew
|_____ gradlew.bat
```

## Gradle build commands
* gradle build
* gradle test
* gradle test -p < project name > 

## gradle.build structure
```
# plugins declaration
plugins {
    # general structure - id <plugin name> version <version number> apple <true|false>
    id  'java' ---> find java files in src/main or src/test and compile
}

group : 'com.example
version : '0.0.1.snapshot'
sourceCompatibility : '1.8'-----> which java compiler to use

# dependency repo declaration
repositories {
   mavenCentral()
   mavenLocal()
   google()
}

# dependency declaration
dependencies {
         #implementation  - build and run time dependency
         implementation 'org.springframework.boot:spring-boot-starter-web'
         implementation project(':project1)

         #testImplementation  - build and test time dependency
         testImplementation 'org.springframework.boot:spring-boot-starter-test
         
        # api expose dependency as public api also. Use plugin "java-library" instead of "java" to use 'api'
         api 'com.google.guava:guava:31.1-jre'----> use this to compile project and expose this to any other project which includes this project
}

# additional test configuration
test {
  useJunitPlatform()-----> Explicitly asking gradle to use  juint platform only Other options are testNg specific libs
}
```
