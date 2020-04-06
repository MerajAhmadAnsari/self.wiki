# What is Web Socket
Technique for -
* bidirectional
* fully duplex
* lightweight communication

Used in Micro-services, M2M communication, telemetry data exchange, push notification

                            Client                          Server
                    Handshake  | -------------------------->  |
                           ACK | <--------------------------  |
                          Open |                              |
                               |   <-- Message Exchange-->    |
                               |   <-- Message Exchange-->    |
                         Close |                              |

# Why we need Web Socket
* Other technique(like AJAX, polling etc.) use HTTP protocol and for simple communication extra HTTP headers will be added.
* Resource intensive
* Communication not fully duplex
* More or less different vendors developed workaround solution for communication