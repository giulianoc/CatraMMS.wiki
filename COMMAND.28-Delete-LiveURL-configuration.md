## Overview
This command is used to delete a Facebook configuration.

## URI
/catramms/v1/conf/facebook/:confKey

## Method 
DELETE

## URL Params
### Required
* confKey: configuration key to be removed
   * Example: 4

### Optional
None

## Payload Data
None

## Success Response
### Code
200 OK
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
* confKey: 4, the key of the configuration to be modified

`curl -k -v -X DELETE -u 5:SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP -H "Content-Type: application/json" https://mms-api.catrasoft.cloud/catramms/v1/conf/facebook/4`
