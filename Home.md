# System architecture

<img width="400" alt="system implementation" src="https://user-images.githubusercontent.com/36133669/198823974-b3c2fb97-fc09-42dd-876f-9337141e1c84.png">

# Nodes Interconnection
The nodes will communicate each other via RF with customize data format. Then the data will be transferred via RF by HC12 module. We could connect our PC to the module with USB TTL, because there are 2 node (Sensor and Forwarder) we need 2 pair of HC12 and USB TTL. Or we could just use USB TTL to simulate the firmware. 

Forwarder node will forward sensor request (to publish it's sensors value) via MQTT protocol over TCP directly to MQTT broker

Finally user could control and supervise the system through web browser. Web browser will have 2 connections: via websocket directly to MQTT broker, and http to Flask web server.

## Costum Data Link for UART Communication
<img width="373" alt="RF data format" src="https://user-images.githubusercontent.com/36133669/198836595-acc388d2-bd3b-47ed-9bad-0dc46638bf9a.png">


> NOTE: I want integrity of data. So i need to know the source of data that I read. If we need data more authentic we could encrypt our data on the information field. 

There are 8 sub field of serial data
| Sub Field           | Description                                                          |  Data size (Byte)| Note                                |   
|---------------------|----------------------------------------------------------------------|------------------|-------------------------------------|
| Start Flag          | Act as header of data frame                                          |  1               | 0x7e                                |   
| Data length         | Length of data frame from source address until information field     |  2               | HighByte & LowByte                  |   
| Source Address      | Address of node who send the data                                    |  1               | 0 for Forwared, 1 to 255 for node   |
| Destination Address | Address of node who will receive the data                            |  1               | 0 for Forwared, 1 to 255 for node   |  
| Control Field       | Indicate what does the source node want. Refer to #Control field     |  1               | refer to Control field              |
| Information field   | You can write data or API or another protocol here                   |  n               | I am using json format              |
| CRC                 | Check sum. It is sum all bytes from frame length to information field| 2                | HighByte & LowByte                  |
| End   Flag          | Act as footer of data frame                                          |  1               | 0x7e                                |   

### Control Field
| Enumerator          | Description                                                      |Example Case|
|---------------------|------------------------------------------------------------------|---|
| 1         | READ    | Read request. Information is OPTIONAL |Read sensor value or configurations from server to node|
| 2         | WRITE   | Write request. Information is MANDATORY|Write configuration with value|
| 3         | ACTION  | Action request. Information is MANDATORY|Request forwarder node to publish value to MQTT broker|
| 4         | ACK     | Acknowledge of a request. Information is OPTIONAL | Forwarder send 'OK' or 'FAIL' to response node's request|
| 5         | PING    | Just pinging node. Information is OPTIONAL | Just check the connection is OK|

> This would be expanded later if we need to inform destination node that the data is encrypted

