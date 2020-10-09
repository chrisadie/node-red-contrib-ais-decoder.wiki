|||
|-|-|
|**Name**|`msg.payload.increment`|
|**Type**|Array of Number (integer)|
|**Text version**|Not available|
|**Valid message types**|16 20|
|**Always present**|No|
|**Description**|When allocating TDMA slots (message 20) this contains the repeat increments for up to four slot reservations. In message type 16, there may be up to two increment values, which control the interpretation of the corresponding [[msg.payload.offset]] properties.|
