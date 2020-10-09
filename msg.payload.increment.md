|||
|-|-|
|**Name**|`msg.payload.increment`|
|**Type**|Number (integer) array|
|**Text&nbsp;version**|Not available|
|**Valid&nbsp;message&nbsp;types**|16 20|
|**Always&nbsp;present**|No|
|**Description**|When allocating TDMA slots (message 20) this contains the repeat increments for up to four slot reservations. In message type 16, there may be up to two increment values, which control the interpretation of the corresponding [[msg.payload.offset]] properties.<br><br>For a full understanding of TDMA as used by AIS, consult [ITU-R M.1371-4](http://www.allaboutais.com/jdownloads/AIS%20standards%20documentation/itu-m.1371-4-201004.pdf).|
