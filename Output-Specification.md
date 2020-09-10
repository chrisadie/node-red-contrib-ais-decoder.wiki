__The [output-spec PDF document](https://github.com/chrisadie/node-red-contrib-ais-decoder/blob/master/output-spec.pdf) is currently definitive. The information therein will eventually live here in the wiki, which will then become definitive. At the moment, it is still being wiki-fied. Feel free to continue the process!__

These wiki pages describes the node-red output messages from [node-red-contrib-ais-decoder](https://github.com/chrisadie/node-red-contrib-ais-decoder). Output messages contains the following values:

**`msg.resultCode`**: Integer indicating the success or otherwise of decoding the input AIS message. Possible values are:
  * 0 = Success
  * 1 = Input was blank
  * 2 = Input was non-final part of a partial message
  * 3 or above = Decode error

**`msg.originalAisMessage`**: Array of strings, each element of which contains a (possibly partial) AIS message. Present if `msg.resultCode` is 0 or >=3. 

**`msg.errorInfo`**: String containing the reason for failure. Present if `msg.resultCode` is >=3. 

**`msg.payload`**: Javascript object containing the decoded information. Present if `msg.resultCode` is 0. The payload contents differ depending on the type of the input AIS message; however every output message will contain at least the following values:

* [**`msg.payload.talkerId`**](https://github.com/chrisadie/node-red-contrib-ais-decoder/wiki/msg.payload.talkerId)
* [**`msg.payload.messageType`**](https://github.com/chrisadie/node-red-contrib-ais-decoder/wiki/msg.payload.messageType)
* [**`msg.payload.repeatIndicator`**](https://github.com/chrisadie/node-red-contrib-ais-decoder/wiki/msg.payload.repeatIndicator)
* [**`msg.payload.senderMmsi`**](https://github.com/chrisadie/node-red-contrib-ais-decoder/wiki/msg.payload.senderMmsi)

All payload members are documented under the relevant message type. See [[this table of message types|Message Types]].