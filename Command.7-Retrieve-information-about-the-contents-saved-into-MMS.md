## Overview
This command is used to retrieve information about the contents saved into the MMS repository.

## URI
catramms/v1/content/[:mediaItemKey]/?[:start]&[:rows]&[:contentType]&[:startIngestionDate]&[:endIngestionDate]

## Method 
POST

## URL Params
### Required
None

### Optional
* mediaItemKey=[number]
   * example: mediaItemKey=123
* start=[number starting from 0]
   * default: 0
   * example: start=20
* rows=[number]
   * default: 10
   * example: rows=10
* contentType=[string: video, audio or image]
   * example: contentType=video
* startIngestionDate=[string, format: YYYY-MM-DDTHH:MI:SSZ]
   * example: startIngestionDate=2018-04-26T07:19:11Z
* endIngestionDate=[string, format: YYYY-MM-DDTHH:MI:SSZ]
   * example: endIngestionDate=2018-04-27T07:19:11Z

## Payload Data
See the JSON format of the command it is ingesting

## Success Response
### Code
200 OK
### Content
The API returns information about the contents satisfying the conditions identified by the URL parameters.
```javascript
{
	"requestParameters" : 
	{
		"contentType" : "Video",
		"endIngestionDate" : "2018-04-26T07:20:11Z",
		"mediaItemKey" : 141,
		"rows" : 1,
		"start" : 0,
		"startIngestionDate" : "2018-04-26T07:19:11Z"
	},
	"response" : 
	{
		"mediaItems" : 
		[
			{
				"contentType" : "Video",
				"ingester" : null,
				"ingestionDate" : "2018-04-26T07:20:08Z",
				"keywords" : null,
				"mediaItemKey" : 141,
				"profiles" : 
				[
					{
						"creationDate" : "2018-04-26T07:20:08Z",
						"encodingProfileKey" : null,
						"physicalPathKey" : 186,
						"sizeInBytes" : 383631
					}
				],
				"providerName" : "default",
				"title" : "My Title of the video content",
				"videoDetails" : 
				{
					"audioBitRate" : 83050,
					"audioChannels" : 1,
					"audioCodecName" : "aac",
					"audioSampleRate" : 48000,
					"bitRate" : 551193,
					"durationInMilliSeconds" : 5000,
					"videoAvgFrameRate" : "30/1",
					"videoBitRate" : 465641,
					"videoCodecName" : "h264",
					"videoHeight" : 320,
					"videoProfile" : "Constrained Baseline",
					"videoWidth" : 560
				}
			}
		],
		"numFound" : 91
	}
}
```

## Error Response
See [Common Error Responses](https://github.com/giulianoc/CatraMMS/wiki/A.1-Common-error-responses)

## Sample Call
Assuming:
* UserKey: 5
* APIKey: SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP

`curl -k -v -u 5:SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP  "https://mms-api.catrasoft.cloud/catramms/v1/content?start=0&rows=1&contentType=video&startIngestionDate=2018-04-26T07:19:11Z&endIngestionDate=2018-04-26T07:20:11Z"`

or 

`curl -k -v -u 5:SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP  "https://mms-api.catrasoft.cloud/catramms/v1/content/**141**?start=0&rows=1&contentType=video&startIngestionDate=2018-04-26T07:19:11Z&endIngestionDate=2018-04-26T07:20:11Z"`
