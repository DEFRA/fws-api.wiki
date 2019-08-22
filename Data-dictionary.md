The data dictionary is a set of information describing the contents, format and structure of the FWIS API

| Element name  | Description                                                                                                                                          | Format       | Example                                                                                            |
|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------|--------------|----------------------------------------------------------------------------------------------------|
| taID          | Unique ID (combination of TA Code and Version). When a new version is created, so is a taID                                                          | String (50)  | f97b31ac0ab7aa453ff38ba6032cef1e                                                                   |
| taCode        | Unique id used to identify a target area.                                                                                                            | String (50)  | 012FWFL43B                                                                                         |
| taName        | The name of the target area                                                                                                                          | String (100) | River Ribble at Samlesbury, beside the river including the Tickled Trout hotel and service station |
| taDescription | A written description of the area covered                                                                                                            | String (254) | Tidal areas of Littlehampton East Bank including Caffyn's Field, and Riverside Industrial Estate   |
| quickDial     | The telephone quick dial code used to access recorded messages over the phone                                                                        | String (50)  | 316035                                                                                             |
| version       | A new version is created whenever a ‘content’ update is made to the target area. A new version is not created when the target area changes severity. | Int          | 5                                                                                                  |
| State         | ???                                                                                                                                                  | Boolean      | A                                                                                                  |
| taCategory    | ???                                                                                                                                                  | Boolean      | A                                                                                                  |



 