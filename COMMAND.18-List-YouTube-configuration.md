## Overview
This command is used to list all the YouTube configurations.

## URI
/catramms/v1/conf/youtube

## Method 
GET

## URL Params
### Required
None

### Optional
None

## Payload Data
None

## Success Response
### Code
20o OK
### Content
The API returns information about the contents satisfying the conditions identified by the URL parameters.
```javascript
{
	"requestParameters" : 
	{
		"workspaceKey" : 10
	},
	"response" : 
	{
		"youTubeConf" : 
		[
			{
				"confKey" : 3,
				"label" : "My YouTube account",
				"refreshToken" : "dkjhdkeejhefjkhlhaslkewhlfehl"
			}
		],
		"numFound" : 1
	}
}
```

## Error Response
See [Common Error Responses](https://github.com/giulianoc/CatraMMS/wiki/A.1-Common-error-responses)

## Sample Call
Assuming:
* UserKey: 5
* APIKey: SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP

`curl -k -v -X GET -u 5:SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP -H "Content-Type: application/json" https://mms-api.catrasoft.cloud/catramms/v1/conf/youtube`
