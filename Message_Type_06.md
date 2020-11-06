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

|DAC|FID|Meaning|Implemented<br>in node version|Properties|
|:-|:-|:-|:-|:-|
|0|0|Navigation aid status|1.1.0|[[msg.payload.batteryLow]]|
|||||[[msg.payload.lanternDrainCurrent]]|
|||||[[msg.payload.lanternSupplyVoltage]]|
|||||[[msg.payload.lightOn]]|
|||||[[msg.payload.powerDC]]|
|||||[[msg.payload.offPosition]]|
|||||[[msg.payload.subApplicationId]]|
|1|2|Capability interrogation for specified DAC/FID|1.1.0|[[msg.payload.requestedDAC]]|
|||||[[msg.payload.requestedFID]]|
|1|3|Capability interrogation for specified DAC|1.1.0|[[msg.payload.requestedDAC]]|
|1|4|Capability reply|1.1.0|[[msg.payload.supportedFID]]|
|1|40|Number of persons on board|1.0.0|[[msg.payload.numberOfPersons]]|
|235|10|Navigation aid status|1.1.0|[[msg.payload.offPosition]]|
|||||[[msg.payload.statusBitsExternal]]|
|||||[[msg.payload.statusBitsInternal]]|
|||||[[msg.payload.voltageExternal1]]|
|||||[[msg.payload.voltageExternal2]]|
|||||[[msg.payload.voltageInternal]]|
