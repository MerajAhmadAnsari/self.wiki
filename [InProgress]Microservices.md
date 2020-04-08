# Monolithic architecture
* Monolithic app =  Presentation + Backend

                                                          _____________Single Fat Archive_______
                                                         |  ____________                        |
                                                         | |Presentation|                       |
                                                         | |____________|                       |
                                 ________                |   ___________________                |
                                | Client |------------>  |  |Backend component 1|               |
                                |________|               |  |___________________|               |
                                                         |                                      |
                                                         |  ___________________                 |
                                                         | |Backend component n|                |
                                                         | |___________________|                |
                                                         |______________________________________|
# Benefits of Monolithic architecture
* Easy code reuse
* Minimum overhead
* Easy to extend

# Problems with Monolithic architecture
* Scalability
* Rollbacks
* Single point of failure no circuit breakers
* Not easy to adopt new technology stack in monolithic architecture
* Not easy new member onboarding

## Micro services
* Microservice is SOA with small components
* self contained container based process to serve a specific purpose to consumer over HTTP mainly. It is easy to create with less effort and deploy

## Nano Service
* Very small service with unrealistic small functionality
*  This is Anti Pattern

## Challanges in microservice implementation
* Flow  - Not easy to visualize API flow among various microservices
* Configuration - Not easy to  configure various microservice properly
* Monitoring
* Logging
* Transaction
* Automation - without CI/CD deployment will be problem

# NetFlix OSS 

