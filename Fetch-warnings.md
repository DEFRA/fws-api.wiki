# Overview
This endpoint returns active warnings published by the Environment Agency. 

# Request
GET > INSERT PROD URL & PRE-PROD URL

# Request headers

| <div style="width:290px">Parameter name</div> | Values                 | Description                                                                                           |
|----------------|------------------------|--------------------------------------------------------------|
| Content-Type   | application/json       | returns warnings in JSON format                                                                             |
| Content-Type   | application/xml        | returns warnings in XML  format                                                                             |
| x-api-key      | Request your keys here | Authenticates access to the FWIS API. We will provide separate keys for the production and test environment |

# Status codes
The following HTTP status codes may be returned, optionally with a response resource:

| <div style="width:290px">Status code</div>    | Description          | What to do                                                     |
|----------------|------------------------|--------------------------------------------------------------|
| 503            | Service unavailable  | Request help here? (who???)                                    |
| 403            | Unauthorised  access | Check you are using the correct key. Request help here (who??) |

Examples
```` json
{
    "warnings": [
        {
            "situation": "DS Test 2",
            "attr": {
                "taId": 33729,
                "taCode": "065FWC2602",
                "taName": "Littlehampton East Bank",
                "taDescription": "Tidal areas of Littlehampton East Bank including Caffyn's Field, and Riverside Industrial Estate",
                "quickDial": "316035",
                "version": "5",
                "state": "A",
                "taCategory": "Flood Warning",
                "ownerArea": "Solent and South Downs",
                "createdDate": "2017-11-06T00:00:00.000Z",
                "lastModifiedDate": "2018-02-21T00:00:00.000Z",
                "situationChanged": "2019-07-23T17:15:00.000Z",
                "severityChanged": "2019-07-23T17:14:00.000Z",
                "timeMessageReceived": "2019-07-23T17:15:05.818Z",
                "severityValue": "3",
                "severity": "Severe Flood Warning"
            }
        }
    ]
}
````

The data dictionary is a set of information describing the contents, format and structure of the FWIS API

| Element name  | Description                                                                                                                                          | Format       | Values                                                                                             |
|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------|--------------|----------------------------------------------------------------------------------------------------|
| taID          | Unique ID (combination of TA Code and Version). When a new version is created, so is a taID                                                          | String (50)  | f97b31ac0ab7aa453ff38ba6032cef1e                                                                   |
| taCode        | Unique id used to identify a target area.                                                                                                            | String (50)  | 012FWFL43B                                                                                         |
| taName        | The name of the target area                                                                                                                          | String (100) | River Ribble at Samlesbury, beside the river including the Tickled Trout hotel and service station |
| taDescription | A written description of the area covered                                                                                                            | String (254) | Tidal areas of Littlehampton East Bank including Caffyn's Field, and Riverside Industrial Estate   |
| quickDial     | The telephone quick dial code used to access recorded messages over the phone                                                                        | String (50)  | 316035                                                                                             |
| version       | A new version is created whenever a ‘content’ update is made to the target area. A new version is not created when the target area changes severity. | Int          | 5                                                                                                  |
| State         | ???                                                                                                                                                  | Boolean      | ???                                                                                                |
| taCategory    | The state of the warning                                                                                                                             | String (50)  | Can be one of four values. Severe flood warning, flood warning, flood alert, no longer in force    |
| ownerArea     | The name of the area team at the Environment Agency that are responsible for the message                                                             | String (50)  | Cumbria and Lancashire                                                                             |



 