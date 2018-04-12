## Overview
This command is used to add a 'Profiles Set' into the CatraMMS.
In case the set of profiles was already present, this one will be updated.
Same, in case a profile is already present, this one will be updated.

## URI
* /catramms/profilesSet/video to add a set of video profiles
* /catramms/profilesSet/audio to add a set of audio profiles
* /catramms/profilesSet/image to add a set of image profiles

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
The API returns the identifiers (Keys) and labels about the 'workflow' and every single task just added in the ingestion queue.
```javascript
{ 
    "encodingProfilesSet": { "encodingProfilesSetKey": 8, "encodingProfilesSetName": "..." }, 
    "profiles": [
        { "encodingProfileKey": 16, "name": "..." }, 
        { "encodingProfileKey": 17, "name": "..." }, 
        { "encodingProfileKey": 18, "name": "..." },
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

`curl -v -X PUT -u 5:SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP -d @profilesMetadata.json -H "Content-Type: application/json" http://mms.calber.org/catramms/profilesSet/video`
