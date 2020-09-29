|||
|-|-|
|**Name**|`msg.payload.messageSubtype`|
|**Type**|String|
|**Text version**|`msg.payload.messageSubtype_text`|
|**Valid message types**|6 8 24 25|
|**Always present**|No|
|**Description**|Indicates the subtype of the message. The format is the message number, followed by a dash and then the subtype. Message type 24 has two subtypes, labelled A and B - thus 24A would be represented as "24-A". Subtypes of types 6, 8 and 25 are represented by the Designated Area Code and the Functional ID, separated by a dash. Thus "6-1-40" is the subtype of message 6 with DAC = 1 and FID = 40. Note that the DAC and FID are more conveniently available in their own properties [[msg.payload.designatedAreaCode]] and [[msg.payload.functionalId]].<br><br>The `_text` version of this property has further information about the subtype meaning.|

