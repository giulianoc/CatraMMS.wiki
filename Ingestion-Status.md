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
200 OK

### Content
The API returns the identifiers (Keys), labels and the Status about every tasks of the 'workflow' identified by the IngestionRootKey parameter.
```javascript
{
	"workflow" : 
	{
		"ingestionRootKey" : 79,
		"label" : "1"
	},
	"tasks" : 
	[
		{
			"ingestionJobKey" : 235,
			"label" : "My video",
			"status" : "End_TaskSuccess"
		},
		{
			"encodingFailuresNumber" : 0,
			"encodingJobEnd" : "",
			"encodingJobStart" : "2018-04-20 21:12:08",
			"encodingProfileKey" : 1,
			"encodingProgress" : 4,
			"encodingStatus" : "Processing",
			"ingestionJobKey" : 236,
			"label" : "my label - EncodingProfileKey 1",
			"status" : "Start_TaskQueued"
		},
		{
			"encodingFailuresNumber" : 0,
			"encodingJobEnd" : "",
			"encodingJobStart" : "",
			"encodingProfileKey" : 2,
			"encodingProgress" : 0,
			"encodingStatus" : "ToBeProcessed",
			"ingestionJobKey" : 237,
			"label" : "my label - EncodingProfileKey 2",
			"status" : "Start_TaskQueued"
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
