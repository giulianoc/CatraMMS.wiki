## Overview
This command is used to add a 'Profiles Set' into the CatraMMS.
In case the set of profiles is already present, this one will be updated.
Same, in case a single profile is already present, this one will be updated.

## URI
### Video profiles URI
* /catramms/v1/profilesSet/video to add a set of video profiles
### Audio profiles URI
* /catramms/v1/profilesSet/audio to add a set of audio profiles
### Image profiles URI
* /catramms/v1/profilesSet/image to add a set of image profiles

## Method 
PUT

## URL Params
### Required
None

### Optional
None

## Payload Data
See the JSON format for the appropriate 'Profiles Set'

## Success Response
### Code
201 Created
### Content
The API returns the identifiers (Keys) and name about the 'workflow' and every single task just added in the ingestion queue.
```javascript
{ 
    "encodingProfilesSet": { "encodingProfilesSetKey": 8, "label": "..." }, 
    "profiles": [
        { "encodingProfileKey": 16, "label": "..." }, 
        { "encodingProfileKey": 17, "label": "..." }, 
        { "encodingProfileKey": 18, "label": "..." },
        ... 
    ]
}
```

## Error Response
See [Common Error Responses](https://github.com/giulianoc/CatraMMS/wiki/A.1-Common-error-responses)

## Sample Call
Assuming:
* UserKey: 5
* APIKey: SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP
* profilesMetadata.json is a file containing the **video** metadata about the 'Profiles Set'

`curl -k -v -X PUT -u 5:SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP -d @profilesMetadata.json -H "Content-Type: application/json" https://mms-api.catrasoft.cloud/catramms/v1/profilesSet/video`
