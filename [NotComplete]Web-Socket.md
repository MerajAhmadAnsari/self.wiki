# What is Web Socket
* JSR 356 - Java Web Socket Specification

Technique for -
* bidirectional
* fully duplex
* lightweight communication

Used in -
* Micro-services
* M2M communication
* telemetry data exchange
* push notification

Message Type endpoints can handle-
* Text
* Binary
* Pong

Only one message handler for every message type


Based on following annotations-
* @OnOpen
* @OnClose
* @OnMessage
* @OnError
* @ServerEndpoint("<endpoint uri>")

                            Client                              Server
                               |        Get /ws/path HTTP/1.1       |
         Handshake(Over HTTP)  | -------------------------------->  |
                               | HTTP/1.1 101 Switching protocols   |
           ACK(Upgrade to TCP) | <--------------------------------  |
                          Open |                                    |
                               | <-- Web Socket Message Exchange--> |
                               |  <--ws://host:port/path/query-->   |
                               |  <--ws://host:port/path/query-->   |
                         Close | <--------------------------------> |

# Why we need Web Socket
* Other technique(like AJAX, polling etc.) use HTTP protocol and for simple communication extra HTTP headers will be added.
* Resource intensive
* Communication not fully duplex
* More or less different vendors developed workaround solution for communication