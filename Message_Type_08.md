|||
|-|-|
|**Message type**|8|
|**Description**|Binary Broadcast Message|
|**Properties**|[[Ubiquitous properties]]|
||[[msg.payload.binaryData]]|
||[[msg.payload.designatedAreaCode]] (DAC)|
||[[msg.payload.functionalId]] (FID)|
||[[msg.payload.messageSubtype]]|

The following subtypes of this message type are decoded.

|DAC|FID|Meaning|Implemented<br>in node version|Properties|
|:-|:-|:-|:-|:-|
|1|11|Meterological and hydrological data|1.1.0|[[msg.payload.airPressure]]|
|||||[[msg.payload.airPressureTrend]]|
|||||[[msg.payload.currentDepth2]]|
|||||[[msg.payload.currentDepth3]]|
|||||[[msg.payload.currentDirectionDepth2]]|
|||||[[msg.payload.currentDirectionDepth3]]|
|||||[[msg.payload.currentDirectionSurface]]|
|||||[[msg.payload.currentSpeedDepth2]]|
|||||[[msg.payload.currentSpeedDepth3]]|
|||||[[msg.payload.currentSpeedSurface]]|
|||||[[msg.payload.dewPoint]]|
|||||[[msg.payload.humidity]]|
|||||[[msg.payload.ice]]|
|||||[[msg.payload.precipitationType]]|
|||||[[msg.payload.salinity]]|
|||||[[msg.payload.seaState]]|
|||||[[msg.payload.swellDirection]]|
|||||[[msg.payload.swellHeight]]|
|||||[[msg.payload.swellPeriod]]|
|||||[[msg.payload.temperature]]|
|||||[[msg.payload.timeStampDay]]|
|||||[[msg.payload.timeStampHour]]|
|||||[[msg.payload.timeStampMinute]]|
|||||[[msg.payload.visibility]]|
|||||[[msg.payload.waterLevel]]|
|||||[[msg.payload.waterLevelTrend]]|
|||||[[msg.payload.waterTemperature]]|
|||||[[msg.payload.waveDirection]]|
|||||[[msg.payload.waveHeight]]|
|||||[[msg.payload.wavePeriod]]|
|||||[[msg.payload.windDirection]]|
|||||[[msg.payload.windGustDirection]]|
|||||[[msg.payload.windSpeedAverage]]|
|||||[[msg.payload.windSpeedGust]]|
|1|16|Vessel traffic services target list|1.1.0|[[msg.payload.vtsTarget]]|
|1|29|Text description (broadcast)|1.2.1|[[msg.payload.messageLinkageId]]|
|||||[[msg.payload.textMessage]]|
|200|10|Inland ship voyage-related data|1.1.0|[[msg.payload.beamOfVessel]]|
|||||[[msg.payload.courseAccurate]]|
|||||[[msg.payload.draught]]|
|||||[[msg.payload.europeanVesselIdentificationNumber]]|
|||||[[msg.payload.hazardousCargo]]|
|||||[[msg.payload.headingAccurate]]|
|||||[[msg.payload.inlandVesselType]]|
|||||[[msg.payload.lengthOfVessel]]|
|||||[[msg.payload.loaded]]|
|||||[[msg.payload.speedAccurate]]|
