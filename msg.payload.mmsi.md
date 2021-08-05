|||
|-|-|
|**Name**|`msg.payload.mmsi`|
|**Type**|String array|
|**Text&nbsp;version**|Not available|
|**Valid&nbsp;message&nbsp;types**|7 13 15 16 22|
|**Always&nbsp;present**|Yes (types 7 13 15 & 16); no (type 22)|
|**Description**|List of destination MMSIs. Message types 7 and 13 may have between one and four destinations; message type 16 may have one or two destinations; message type 22 will have zero or two. Message type 15 may have one, two or three destination MMSIs, though the second one (`msg.payload.mmsi[1]`) may only be zero, or the same as the first.|
