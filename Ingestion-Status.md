## Overview
This command is used to retrieve information about an ingestion.

## URI
/catramms/ingestion/:IngestionRootKey

## Method 
GET

## URL Params
### Required
* IngestionRootKey=[number] example: IngestionRootKey=12

### Optional
None

## Payload Data
None

## Success Response
### Code
200 Created
### Content
The API returns the identifiers (Keys), labels and the Status about every taks of the 'workflow' identified by the IngestionRootKey parameter.
```javascript
{
	"workflow" : 
	{
		"ingestionRootKey" : 74,
		"label" : "1"
	},
	"tasks" : 
	[
		{
			"ingestionJobKey" : 220,
			"label" : "My video",
			"status" : "End_ValidationMediaSourceFailed"
		},
		{
			"ingestionJobKey" : 221,
			"label" : "my label - EncodingProfileKey 1",
			"status" : "End_NotToBeExecuted"
		},
		{
			"ingestionJobKey" : 222,
			"label" : "my label - EncodingProfileKey 2",
			"status" : "End_NotToBeExecuted"
		}
	]
}
```

## Error Response
See [Common Error Responses](https://github.com/giulianoc/CatraMMS/wiki/A.1-Common-error-responses)

## Sample Call
Assuming:
* UserKey: 5
* APIKey: SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP

`curl -v -u 5:SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP http://mms.catrasoft.cloud/catramms/ingestion/74`
