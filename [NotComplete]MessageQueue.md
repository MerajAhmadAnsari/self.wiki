

 |    Param     |   Kafka      | Kinesis   | AMQP  Protocol|  MQTT Protocol| Rabbit MQ Broker
 ---------------|--------------|-----------|---------------|---------------|-----------------
 |**Architecture** | ![](https://content.cdntwrk.com/files/aHViPTYzOTc1JmNtZD1pdGVtZWRpdG9yaW1hZ2UmZmlsZW5hbWU9aXRlbWVkaXRvcmltYWdlXzVkMGMxMTc4ODNkYjgucG5nJnZlcnNpb249MDAwMCZzaWc9YTU1OGJlMWY4YzQwNGI4Zjg0MWJjOGM4Y2M3ZDRjODE%253D)          | NA         | NA         | NA    |![](https://content.cdntwrk.com/files/aHViPTYzOTc1JmNtZD1pdGVtZWRpdG9yaW1hZ2UmZmlsZW5hbWU9aXRlbWVkaXRvcmltYWdlXzVkMGMxMDc2N2IxMmQucG5nJnZlcnNpb249MDAwMCZzaWc9MTliODkyOWEyMWZjMmU5MWI4Nzc5YTEwN2E4MjY4ODc%253D)
 |  **Focus On**   | High Volume.Replay | NA         | Best for message oriented middleware | Small code footprint/NW bandwidth constraint    | Hybrid Broker(work with AMQP,MQTT, WebSocket etc). Consistent delivery of messages to consumers that consume at roughly same speed as broke. Decoupling producers from queue via exchange. No message replay
 |  **Use case**    | Website Activity Tracking, Metrics, Log Aggregation, Stream Processing, Event Sourcing and Commit logs| NA         | NA         |IOT, Embedded,Mobile devices   | NA
 | **Through Put**  | 100k/sec+          | NA         | NA         |  NA   | 20k+/sec(1 Mil/sec with lots of resources)
 |  **Comm-Mode**   | NA                 | NA         | NA         |  NA   | Async and Sync
 |  **Message ACK** | NA                 | NA         | NA         |  Based on CMD andCMD-ACK|
 |  **Topics**      | Yes                | NA         | NA         |  Yes  | Has Queues
 |    **S&F**       | Yes                | NA         |  NA        | NA    |
 |  **HA support**  | Need to enable     | NA         | NA         |  NA   | Yes
 | **Message Size** | NA                 |  NA        |  NA        | NA    |
 | **Header Size**  | NA                 |  NA        |  NA        |2 byte |
 | **Payload Size** | NA                 |  NA        |  NA        | NA    |
 | **Msg Content**  | Key+value+timestamp|  NA        |  NA        | ![](http://www.steves-internet-guide.com/wp-content/uploads/MQTT-Standard-Packet.jpg)|
 | **Persistence**  | By default supported| NA        |  NA        | Need to enable explicitly|NA    
 |**Data Retention**| By default supported|  NA        |  NA       | NA    |NA
 |  **Is Pub-Sub** |     YES             |  NA        |  NA        | Yes   |    Yes
 |  **Producer**    | NA                 |  NA        |  NA        | Yes   |    Yes
 |  **Consumer**    |Yes(SmartConsumer)  |  NA        |  NA        | Yes   |    Yes (Dumb Consumer)
 |    **Broker**    |Yes(Dumb Broker)    |  NA        |  NA        | Yes   |    Yes (Smart Broker)
 |     **P2P**     | NA                 |  NA        |  NA        | NA    |    Yes
 | **Request-Reply**| NA                 |  NA        |  NA        | NA    |    Yes
 |**Lang Binding**  | Java, community developed clients|  NA        |  NA        | NA    |Java, Spring, .NET, PHP, Python, Ruby, JavaScript, Go, Elixir, Objective-C, Swift, community developed clients
 | **Security**| NA                 |  NA        |  NA        | Credential based, TCP connection may use TLS/SSL for encryption|    NA


# Informative URL
	https://hackernoon.com/rabbitmq-amqp-mqtt-rest-of-the-world-74433c5ff8c7
	http://www.steves-internet-guide.com/mqtt-protocol-messages-overview/
	https://developer.ibm.com/articles/iot-mqtt-why-good-for-iot/