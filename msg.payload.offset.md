|||
|-|-|
|**Name**|`msg.payload.offset`|
|**Type**|Number (integer) array|
|**Text&nbsp;version**|Not available|
|**Valid&nbsp;message&nbsp;types**|16 20|
|**Always&nbsp;present**|No|
|**Description**|When allocating TDMA slots (message 20) this contains the TDMA slot offset for up to four slot reservations. In message type 16, there may be up to two offset values - if the corresponding [[msg.payload.increment]] is non-zero, the offset is the number of times per 10-minute interval for the addressed station to report; if zero, the offset is the TDMA slot offset for the addressed station.|
