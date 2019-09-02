# Overview
This endpoint returns active warnings published by the Environment Agency. 

# GET request 
Pre-production: https://prefws-agw.aws.defra.cloud 
Production: TBC

# Request headers

| Parameter name | Values                 | Description                                                                                                 |
|----------------|------------------------|-------------------------------------------------------------------------------------------------------------|
| Content-Type   | application/json       | returns warnings in JSON format                                                                             |
| Content-Type   | application/xml        | returns warnings in XML  format                                                                             |
| x-api-key      | Request your keys here | Authenticates access to the FWIS API. We will provide separate keys for the production and test environment |

# Status codes
The following HTTP status codes may be returned, optionally with a response resource:

| Status code | Description          | What to do                                                     |
|-------------|----------------------|----------------------------------------------------------------|
| 503         | Service unavailable  | Request help here? (who???)                                    |
| 403         | Unauthorised  access | Check you are using the correct key. Request help here (who??) |

# Examples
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
# Data dictionary
Information describing the contents when fetching warnings 

| Element name        | Description                                                                                                                                          | Format          | Values                                                                                                                                                                                                                                                                                                                                                                     |
|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| situation           | A written description published by the Environment Agency for a specific target area, that provides information and guidance on the flood situation  | String          | The lake level has now peaked and is dropping in response to drier weather overnight. The level at the Lodore gauge still remains above the 1.8m flood warning level. The lake is expected to continue to fall and may drop below warning level today, Friday 23/8/19. We continue to monitor the situation closely and will update this message if the situation changes. |
| taID                | Unique ID (combination of TA Code and Version). When a new version is created, so is a taID                                                          | String (50)     | f97b31ac0ab7aa453ff38ba6032cef1e                                                                                                                                                                                                                                                                                                                                           |
| taCode              | Unique id used to identify a target area.                                                                                                            | String (50)     | 012FWFL43B                                                                                                                                                                                                                                                                                                                                                                 |
| taName              | The name of the target area                                                                                                                          | String (100)    | River Ribble at Samlesbury, beside the river including the Tickled Trout hotel and service station                                                                                                                                                                                                                                                                         |
| taDescription       | A written description of the area covered                                                                                                            | String (254)    | Tidal areas of Littlehampton East Bank including Caffyn's Field, and Riverside Industrial Estate                                                                                                                                                                                                                                                                           |
| quickDial           | The telephone quick dial code used to access recorded messages over the phone                                                                        | String (50)     | 316035                                                                                                                                                                                                                                                                                                                                                                     |
| version             | A new version is created whenever a ‘content’ update is made to the target area. A new version is not created when the target area changes severity. | Int             | 5                                                                                                                                                                                                                                                                                                                                                                          |
| State               | ???                                                                                                                                                  | Boolean         | ???                                                                                                                                                                                                                                                                                                                                                                        |
| taCategory          | The state of the warning                                                                                                                             | String (50)     | Can be one of four values. Severe flood warning, flood warning, flood alert, no longer in force                                                                                                                                                                                                                                                                            |
| ownerArea           | The name of the area team at the Environment Agency who are responsible for the waring message                                                       | String (50)     | Cumbria and Lancashire                                                                                                                                                                                                                                                                                                                                                     |
| createdDate         | The date and time the current version of the target area was created                                                                                 | date/time (UTC) | 2017-11-06T00:00:00.000Z                                                                                                                                                                                                                                                                                                                                                   |
| lastModifiedDate    | The date and time the current version of the target was last modified                                                                                | date/time (UTC) | 2017-12-06T00:00:00.000Z                                                                                                                                                                                                                                                                                                                                                   |
| situationChanged    | The date and time the situation was changed                                                                                                          | date/time (UTC) | 2019-08-06T00:00:00.000Z                                                                                                                                                                                                                                                                                                                                                   |
| severityChanged     | The date and time the severity was changed                                                                                                           | date/time (UTC) | 2019-08-06T00:00:00.000Z                                                                                                                                                                                                                                                                                                                                                   |
| timeMessageReceived | The date and time the warning message was received by the API gateway                                                                                | date/time (UTC) | 2019-08-06T00:00:00.000Z                                                                                                                                                                                                                                                                                                                                                   |
| severityValue       | an int value that maps to severity                                                                                                                   | int             | 1 = flood alert, 2 = flood warning, 3 = severe flood warning, 4 = no longer in force                                                                                                                                                                                                                                                                                       |
| severity            | a description of the flooding severity                                                                                                               | String (50)     | flood alert, flood warning, severe flood warning, no longer in force                                                                                                                                                                                                                                                                                                       |


# Changes from fwis.nfwc.ea.gov/xml ? 
If your currently consuming fwis.nfwc.ea.gov/xml the below lists the changes you will need to be aware of when switching. 

| Element name in FWIS API | Comments                                                                | Element used in fwis.nfwc.ea.gov/xml |
|--------------------------|-------------------------------------------------------------------------|--------------------------------------|
| situation                | The FWIS API publishes English language only                            | rim_english                          |
| taID                     | Does not feature in fwis.nfwc.ea.gov/xml                                | N/A                                  |
| taCode                   | N/A                                                                     | fwacode                              |
| taName                   | N/A                                                                     | description                          |
| taDescription            | Does not feature in fwis.nfwc.ea.gov/xml                                | N/A                                  |
| quickDial                | Does not feature in fwis.nfwc.ea.gov/xml                                | N/A                                  |
| version                  | Does not feature in fwis.nfwc.ea.gov/xml                                | N/A                                  |
| State                    | Does not feature in fwis.nfwc.ea.gov/xml                                | N/A                                  |
| taCategory               | Does not feature in fwis.nfwc.ea.gov/xml                                | N/A                                  |
| ownerArea                | N/A                                                                     | area                                 |
| createdDate              | Does not feature in fwis.nfwc.ea.gov/xml                                | N/A                                  |
| lastModifiedDate         | Does not feature in fwis.nfwc.ea.gov/xml                                | N/A                                  |
| situationChanged         | N/A                                                                     | rim_changed                          |
| severityChanged          | N/A                                                                     | severity_changed                     |
| timeMessageReceived      | N/A                                                                     | timerasied                           |
| severityValue            | The mapping to warning has changed. See the data dictionary for details | severityvalue                        |

Elements used in fwis.nfwc.ea.gov/xml that are not used in the FWIS API

- Warningkey
- Region
- Fwakey
- Rim_welsh
- Language 

# Is there anything wrong with this page?
Contact whom???? and tell us how it can be improved



