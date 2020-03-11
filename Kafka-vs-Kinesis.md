|   #                       |                Kafka                  |                   Kinesis                     |
----------------------------|---------------------------------------|-----------------------------------------------|
|    Data Records           | NA                                    | Max upto1 MB, seq# + partition key+data blob  |
|     is data Immutable     | NA                                    | Yes                                           |
|     Performance           |High Throughput                        | NA                                            |
|     Scalability           |Yes                                    | NA                                            |
|     Fault Tolerance       |With master  and db handles failure    | NA                                            |
|     Data Transformation   |Offers provision for deriving new data streams from producers| NA                                            |
|     Durability            |High, Use persistent commit logs       | NA                                            |
|     Replication           |Yes                                    | NA                                            |