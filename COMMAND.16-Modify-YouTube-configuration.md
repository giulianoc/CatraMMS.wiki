## Overview
This command is used to modify a YouTube configuration.

## URI
/catramms/v1/conf/youtube/:confKey

## Method 
PUT

## URL Params
### Required
* confKey: configuration key to be removed
   * Example: 4

### Optional
None

## Payload Data
It is a JSON containing the following fields:
* Label: the new name of this configuration
* RefreshToken: the new token retrieved from YouTube used to generate the AccessToken

## Success Response
### Code
200 Created
### Content
The API returns the confKey identifying the configuration.
```javascript
{ 
    "confKey": 8
}
```

## Error Response
See [Common Error Responses](https://github.com/giulianoc/CatraMMS/wiki/A.1-Common-error-responses)

## Sample Call
Assuming:
* UserKey: 5
* APIKey: SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP
* configurationMetadata.json is a file containing the metadata about the YouTube configuration.
* confKey: 4, the key of the configuration to be modified

`curl -k -v -X PUT -u 5:SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP -d @configurationMetadata.json -H "Content-Type: application/json" https://mms-api.catrasoft.cloud/catramms/v1/conf/youtube/4`
