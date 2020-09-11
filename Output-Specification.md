__The [output-spec PDF document](https://github.com/chrisadie/node-red-contrib-ais-decoder/blob/master/output-spec.pdf) is currently definitive. The information therein will eventually live here in the wiki, which will then become definitive. At the moment, it is still being wiki-fied. Feel free to continue the process!__

These wiki pages describes the node-red output messages from [node-red-contrib-ais-decoder](https://github.com/chrisadie/node-red-contrib-ais-decoder). Output messages contains the following properties:

|Property|Type|Description|
:--------|:---|:----------|
|`msg.resultCode`|Integer|Indicates the outcome of decoding the input AIS message. Possible values are: 0 (success); 1 (input was blank); 2 (input was non-final part of a message sequence); 3 or above (decode error).|
|`msg.originalAisMessage`|String array|Each element contains a (possibly partial) AIS message. Present if `msg.resultCode` is 0 or >=3.|
|`msg.errorInfo`|String|The reason for failure. Present if `msg.resultCode` is >=3.|
|`msg.payload`|Object|Contains the decoded information. Present if `msg.resultCode` is 0. The payload contents differ depending on the type of the input AIS message; however every output message will contain a set of [[ubiquitous properties]]. All payload properties are documented under [`msg.payload`](msg.payload) and under the relevant [[message types]].|

**`msg.resultCode`**: Integer indicating the success or otherwise of decoding the input AIS message. Possible values are: 
  * 0 = Success
  * 1 = Input was blank
  * 2 = Input was non-final part of a partial message
  * 3 or above = Decode error

**`msg.originalAisMessage`**: Array of strings, each element of which contains a (possibly partial) AIS message. Present if `msg.resultCode` is 0 or >=3. 

**`msg.errorInfo`**: String containing the reason for failure. Present if `msg.resultCode` is >=3. 

**`msg.payload`**: Javascript object containing the decoded information. Present if `msg.resultCode` is 0. The payload contents differ depending on the type of the input AIS message; however every output message will contain a set of [[ubiquitous properties]]. All payload properties are documented under [`msg.payload`](msg.payload) and under the relevant [[message types]].