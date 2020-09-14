__The [output-spec PDF document](https://github.com/chrisadie/node-red-contrib-ais-decoder/blob/master/output-spec.pdf) is currently definitive. The information therein will eventually live here in the wiki, which will then become definitive. At the moment, it is still being wiki-fied. Feel free to continue the process!__

The node-red output messages from [node-red-contrib-ais-decoder](https://github.com/chrisadie/node-red-contrib-ais-decoder) contain the following properties:

|Property|Type|Description|
:--------|:---|:----------|
|`msg.resultCode`|Integer|The outcome of decoding the input AIS message. Possible values are: 0 (success); 1 (input was blank); 2 (input was non-final part of a message sequence); 3 or above (decode error).|
|`msg.originalAisMessage`|String&nbsp;array|The input AIS message. If the input was a sequence of partial AIS messages, the array elements contain those partial messages. Present if `msg.resultCode` is 0 or >=3.|
|`msg.errorInfo`|String|The reason for failure. Present if `msg.resultCode` is >=3.|
|`msg.payload`|Object|The decoded information. Present if `msg.resultCode` is 0. The object contains a set of [[ubiquitous properties]], and further properties which depend on the type of the input AIS message. See the list of [payload properties](msg.payload) and the list of [[AIS message types]].|

