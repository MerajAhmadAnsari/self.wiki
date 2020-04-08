|   #                       |                Kafka                  |                   Kinesis                     |
----------------------------|---------------------------------------|-----------------------------------------------|
|    Data Records           | NA                                    | Max upto1 MB, seq# + partition key+data blob  |
|     is data Immutable     | NA                                    | Yes                                           |
|     Performance           |High Throughput                        | NA                                            |
|     Scalability           |Yes                                    | Yes                                           |
|     Fault Tolerance       |With master  and db handles failure    | Yes                                           |
|     Data Transformation   |Offers provision for deriving new data streams from producers| NA                                            |
|     Durability            |High, Use persistent commit logs       | Yes                                           |
|     Replication           |Yes                                    | Built in cross replication by default         |
|     Security              |NA                                     |Server side encryption/KMS masterkey on sensitive data|
|     Data Retention        |7 days by default and configurable     |24 hours by default, can extend up-to 7 days    |


# Good Readings
Kafka Streams - https://www.slideshare.net/sbaltagi/building-streaming-data-applications-using-apache-kafka?next_slideshow=1