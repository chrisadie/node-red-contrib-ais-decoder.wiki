__The [output-spec PDF document](https://github.com/chrisadie/node-red-contrib-ais-decoder/blob/master/output-spec.pdf) is currently definitive. The information therein will eventually live here in the wiki, which will then become definitive. At the moment, it is still being wiki-fied. Feel free to continue the process!__

This document describes the node-red output messages from `node-red-contrib-ais-decoder`. Output messages contains the following values:

**`msg.resultCode`**: Integer indicating the success or otherwise of decoding the input AIS message. Possible values are:
  * 0 = Success
  * 1 = Input was blank
  * 2 = Input was non-final part of a partial message
  * 3 = Decode error

**`msg.originalAisMessage`**: Array of strings, each element of which contains a (possibly partial) AIS message. Present if `resultCode` is 0 or 3. 

**`msg.errorInfo`**: String containing the reason for failure. Present if `resultCode` is 3. 

**`msg.payload`**: Javascript object containing the decoded information. Present only if `resultCode` is 0. The payload contents differ depending on the type of the input AIS message; however every output message will contain at least the following values:

* [**`msg.payload.talkerId`**](https://github.com/chrisadie/node-red-contrib-ais-decoder/wiki/msg.payload.talkerId)
* [**`msg.payload.messageType`**](https://github.com/chrisadie/node-red-contrib-ais-decoder/wiki/msg.payload.messageType)
* [**`msg.payload.repeatIndicator`**](https://github.com/chrisadie/node-red-contrib-ais-decoder/wiki/msg.payload.repeatIndicator)
* [**`msg.payload.senderMmsi`**](https://github.com/chrisadie/node-red-contrib-ais-decoder/wiki/msg.payload.senderMmsi)

All payload members are documented under the relevant message types below.

|Message type||
|------------|-------|
|[[1]]|Position Report Class A|
|[[2]]|Position Report Class A (Assigned schedule)|
|[[3]]|Position Report Class A (Response to interrogation)|
|[[4]]|Base Station Report|
|[[5]]|Static and Voyage Related Data|
|[[6]]|Binary Addressed Message|
|[[7]]|Binary Acknowledge|
|[[8]]|Binary Broadcast Message|
|[[9]]|Standard SAR Aircraft Position Report|
|[[10]]|UTC and Date Inquiry|
|[[11]]|UTC and Date Response|
|[[12]]|Addressed Safety Related Message|
|[[13]]|Safety Related Acknowledgement|
|[[14]]|Safety Related Broadcast Message|
|[[15]]|Interrogation|
|[[16]]|Assignment Mode Command|
|[[17]]|DGNSS Binary Broadcast Message|
|[[18]]|Standard Class B CS Position Report|
|[[19]]|Extended Class B Equipment Position Report|
|[[20]]|Data Link Management|
|[[21]]|Aid-to-Navigation Report|
|[[22]]|Channel Management|
|[[23]]|Group Assignment Command|
|[[24]]|Static Data Report|
|[[25]]|Single Slot Binary Message|
|[[26]]|Multiple Slot Binary Message With Communications State|
|[[27]]|Position Report For Long-Range Applications|
