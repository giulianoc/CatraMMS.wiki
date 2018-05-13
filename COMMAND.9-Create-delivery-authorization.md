## Overview
This command creates a delivery authorization valid for a max number of retries (maxRetries parameter) and a time to live (ttlInSeconds parameter). By default this command performs a redirection (redirect parameter) with the download URL. In this case it is not needed to call the download command because it is activated automatically by the redirection.

## URI
/catramms/v1/delivery/:PhysicalPathKey?[:ttlInSeconds=120]&[:maxRetries=10]&[:redirect=true]

## Method 
GET

## URL Params
### Required
PhysicalPathKey: key of the specific file to be authorized for the download

### Optional
ttlInSeconds: time to live in seconds of the authorization
* default: 120
maxRetries: max number of retries of the authorization
* default: 10
redirect: it specifies if this command has to perform a redirection or it has to return a json with several information
* default: true


## Payload Data
None

## Success Response
### Code
301 Moved Permanently in case the redirect parameter is true


### Content
The API returns the identifiers (Keys) and labels about the 'workflow' and every single task just added in the ingestion queue.
```javascript
{ 
    "workflow": { "ingestionRootKey": 8, "label": "..." }, 
    "tasks": [
        { "ingestionJobKey": 16, "label": "..." }, 
        { "ingestionJobKey": 17, "label": "..." }, 
        { "ingestionJobKey": 18, "label": "..." },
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
* contentMetadata.json is a file containing the metadata about the Workflow and related tasks using the [language](https://github.com/giulianoc/CatraMMS/wiki/A.2-Language-used-by-the-ingestion-(workflow-implementation)).

`curl -k -v -X POST -u 5:SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP -d @contentMetadata.json -H "Content-Type: application/json" https://mms-api.catrasoft.cloud/catramms/v1/ingestion`
