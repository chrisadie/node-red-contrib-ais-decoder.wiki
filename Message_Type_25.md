|||
|-|-|
|**Message type**|25|
|**Description**|Single Slot Binary Message|
|**Properties**|[[Ubiquitous properties]]|
||[[msg.payload.binaryData]]|
||[[msg.payload.designatedAreaCode]] (DAC)|
||[[msg.payload.destinationMmsi]]|
||[[msg.payload.functionalId]] (FID)|
||[[msg.payload.messageSubtype]]|

The following subtypes of this message type are decoded.

|DAC|FID|Meaning|Properties|
|:-|:-|:-|:-
|1|0|Text using 6-bit ASCII|[[msg.payload.textMessage]]|
||||[[msg.payload.textMessageSequenceNumber]]|
