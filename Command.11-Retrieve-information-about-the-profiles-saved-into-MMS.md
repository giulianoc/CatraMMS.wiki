## Overview
This command is used to retrieve information about the encoding profiles saved into the MMS repository.

## URI
### Encoding profile
* catramms/v1/profile/[:encodingProfileKey]

### Encoding profiles
* catramms/v1/profiles/[video | audio | image]/[:encodingProfileKey]

### Encoding profiles Set
* catramms/v1/profilesSet/[:encodingProfilesSetKey]

### Encoding profiles Sets
* catramms/v1/profilesSets/[video | audio | image]/[:encodingProfilesSetKey]

## Method 
GET

## URL Params
### Required
* :encodingProfileKey only in case of catramms/v1/profile URI
   * example: encodingProfileKey=123

### Optional
In case it is not the catramms/v1/profile URI, the following parameters are optional:
* encodingProfileKey=[number]
   * example: encodingProfileKey=123
* encodingProfilesSetKey=[number]
   * example: encodingProfilesSetKey=123

## Payload Data
None

## Success Response
### Code
200 OK

### Content
The API returns information about the encoding profiles.
```javascript
{
    "requestParameters" :
    {
        "contentType" : "Video"
    },
    "response" :
    {
        "encodingProfiles" :
        [
            {
                "encodingProfileKey" : 1,
                "label" : "Profile_1",
                "profile" :
                {
                    "Audio" :
                    {
                        "Codec" : "aac",
                        "KBitRate" : 64
                    },
                    "FileFormat" : "mp4",
                    "Label" : "Profile_1",
                    "Video" :
                    {
                        "Codec" : "libx264",
                        "Height" : 480,
                        "KBitRate" : 256,
                        "Profile" : "high",
                        "TwoPasses" : true,
                        "Width" : 720
                    }
                },
                "technology" : "1"
            },
            {
                "encodingProfileKey" : 2,
                "label" : "Profile_2",
                "profile" :
                {
                    "Audio" :
                    {
                        "Codec" : "aac",
                        "KBitRate" : 64
                    },
                    "FileFormat" : "mp4",
                    "Label" : "Profile_2",
                    "Video" :
                    {
                        "Codec" : "libx264",
                        "Height" : 480,
                        "KBitRate" : 128,
                        "Profile" : "high",
                        "TwoPasses" : true,
                        "Width" : 720
                    }
                },
                "technology" : "1"
            }
        ],
        "numFound" : 2
    }
}
```

## Error Response
See [Common Error Responses](https://github.com/giulianoc/CatraMMS/wiki/A.1-Common-error-responses)

## Sample Call
Assuming:
* UserKey: 5
* APIKey: SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP

* curl -k -v -u 5:SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP  "https://mms-api.catrasoft.cloud/catramms/v1/profiles/video"
* curl -k -v -u 5:SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP  "https://mms-api.catrasoft.cloud/catramms/v1/profiles/video/321"
* curl -k -v -u 5:SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP  "https://mms-api.catrasoft.cloud/catramms/v1/profilesSets/video"
