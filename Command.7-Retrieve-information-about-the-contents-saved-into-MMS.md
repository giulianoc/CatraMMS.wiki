## Overview
This command is used to retrieve information about the contents saved into the MMS repository.

## URI
catramms/v1/content?[:start]&[:rows]&[:contentType]&[:startIngestionDate]&[:endIngestionDate]

catramms/v1/content?start=0&rows=1&cotentType=image&startIngestionDate=2018-04-26T07:19:11Z&endIngestionDate=2018-04-26T07:20:11Z

## Method 
POST

## URL Params
### Required
None

### Optional
[:start]&[:rows]&[:contentType]&[:startIngestionDate]&[:endIngestionDate]

## Payload Data
See the JSON format of the command it is ingesting

## Success Response
### Code
201 Created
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
