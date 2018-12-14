## Overview
This command is used to create a new YouTube configuration.

## URI
/catramms/v1/conf/youtube

## Method 
POST

## URL Params
### Required
None

### Optional
None

## Payload Data
It is a JSON containing the following fields:
* Label: a name of this configuration
* RefreshToken: a token retrieved from YouTube used to generate the AccessToken

## Success Response
### Code
201 Created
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

`curl -k -v -X POST -u 5:SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP -d @configurationMetadata.json -H "Content-Type: application/json" https://mms-api.catrasoft.cloud/catramms/v1/conf/youtube`
