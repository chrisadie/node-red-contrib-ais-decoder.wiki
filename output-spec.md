# Output Payload Specification

__The [output-spec PDF document](https://github.com/chrisadie/node-red-contrib-ais-decoder/blob/master/output-spec.pdf) is currently definitive. It will eventually live here in the wiki. At the moment, it is still being wiki-find. Feel free to continue the process!__

This document describes the payload of the output messages from `node-red-contrib-ais-decoder`. The payload is a Javascript object, the members of which are described below.

* Not every message contains every member. The input AIS message type determines which object members may be present in the output. The table indicates which object members you might find in which AIS message types.
* Certain members have a version ending in `_text`. This contains a textual interpretation of the numeric value. Thus, if `msg.payload.messageType` is 5, `msg.payload.messageType_text` will be “Static and Voyage Related Data”.

All output node-red messages, where `msg.resultCode` is 0, will have `msg.payload` containing at least the following members:

