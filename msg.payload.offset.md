|||
|-|-|
|**Name**|`msg.payload.offset`|
|**Type**|Number (integer) array|
|**Text&nbsp;version**|Not available|
|**Valid&nbsp;message&nbsp;types**|15 16 20|
|**Always&nbsp;present**|No|
|**Description**|When allocating TDMA slots (message 20) this contains the TDMA slot offset for up to four slot reservations.<br><br>In message type 16, there may be up to two offset values - if the corresponding [[msg.payload.increment]] is non-zero, the offset is the number of times per 10-minute interval for the addressed station to report; if the increment is zero, the offset is the TDMA slot offset for the addressed station.<br><br>In message type 15, the offset is a request for the addressed station to respond using that TDMA time slot. Up to three offsets may be returned.<br><br>For a full understanding of TDMA as used by AIS, consult [ITU-R M.1371-4](http://www.allaboutais.com/jdownloads/AIS%20standards%20documentation/itu-m.1371-4-201004.pdf).|
