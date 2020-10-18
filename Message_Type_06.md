|||
|-|-|
|**Message type**|6|
|**Description**|Binary Addressed Message|
|**Properties**|[[Ubiquitous properties]]|
||[[msg.payload.binaryData]]|
||[[msg.payload.designatedAreaCode]] (DAC)|
||[[msg.payload.destinationMmsi]]|
||[[msg.payload.messageSubtype]]|
||[[msg.payload.functionalId]] (FID)|
||[[msg.payload.retransmitted]]|
||[[msg.payload.sequenceNumber]]|

The following subtypes of this message type are decoded.

|DAC|FID|Meaning|
|:-|:-|:-|
|1|40|Number of persons on board|
|||[[msg.payload.numberOfPersons]]|
