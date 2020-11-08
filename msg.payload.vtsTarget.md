|||
|-|-|
|**Name**|`msg.payload.vtsTarget`|
|**Type**|Object array|
|**Text&nbsp;version**|Not available|
|**Valid&nbsp;message&nbsp;types**|8 (DAC=1,FID=16)|
|**Always&nbsp;present**|Yes|
|**Description**|The array may have between one and seven members, each representing a Vessel Traffic Services (VTS) target. The `i`th array member is an object, with the properties described in the following table. Note that exactly one of `mmsi`, `shipId` and `callsign` will be present.|

|Property|Always present|Description|
|:-|:-|:-|
|`msg.payload.vtsTarget[i].mmsi`|No|MMSI of the target.|
|`msg.payload.vtsTarget[i].shipId`|No|International Maritime Organisation [ship ID number](https://en.wikipedia.org/wiki/IMO_number) of the target.|
|`msg.payload.vtsTarget[i].callsign`|No|Callsign of the target.|
|`msg.payload.vtsTarget[i].latitude`|Yes|Latitude of the target.|
|`msg.payload.vtsTarget[i].longitude`|Yes|Longitude of the target.|
|`msg.payload.vtsTarget[i].courseOverGround`|Yes|See [[msg.payload.courseOverGround]].|
|`msg.payload.vtsTarget[i].timeStampSeconds`|Yes|See [[msg.payload.timeStampSeconds]].|
|`msg.payload.vtsTarget[i].speedOverGround`|Yes|See [[msg.payload.speedOverGround]].|
