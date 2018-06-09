## Overview
This command is used to retrieve information about an ingestion.

## URI
/catramms/v1/ingestionsRoot/[:IngestionRootKey]?[:start]&[:rows]&[:contentType]&[:startIngestionDate]&[:endIngestionDate]

## Method 
GET

## URL Params
### Required
None

### Optional
* IngestionRootKey=[number]
   * example: IngestionRootKey=12
* start=[number starting from 0]
   * default: 0
   * example: start=20
* rows=[number]
   * default: 10
   * example: rows=10
* startIngestionDate=[string, format: YYYY-MM-DDTHH:MI:SSZ]
   * example: startIngestionDate=2018-04-26T07:19:11Z
* endIngestionDate=[string, format: YYYY-MM-DDTHH:MI:SSZ]
   * example: endIngestionDate=2018-04-27T07:19:11Z

## Payload Data
None

## Success Response
### Code
200 OK

### Content
The API returns the identifiers (Keys), labels and the Status about every task of the 'workflow' identified by the IngestionRootKey parameter. 
Here follows a sample:
```javascript
{
	"workflow" : 
	{
		"ingestionRootKey" : 102,
		"label" : "1",
		"tasks" : 
		[
			{
				"downloadingProgress" : 100,
				"endIngestion" : "2018-04-23 09:24:05",
				"errorMessage" : null,
				"ingestionJobKey" : 309,
				"ingestionType" : "Add-Content",
				"label" : "My Title of the video_1 content",
				"mediaItemKey" : 65,
				"startIngestion" : "2018-04-23 09:23:45",
				"status" : "End_TaskSuccess",
				"uploadingProgress" : null,
				"videoDetails" : 
				{
					"audioBitRate" : 128517,
					"audioChannels" : 2,
					"audioCodecName" : "aac",
					"audioSampleRate" : 48000,
					"bitRate" : 936267,
					"durationInMilliSeconds" : 2378000,
					"videoAvgFrameRate" : "25/1",
					"videoBitRate" : 765777,
					"videoCodecName" : "h264",
					"videoHeight" : 360,
					"videoProfile" : "Constrained Baseline",
					"videoWidth" : 640
				}
			},
			{
				"downloadingProgress" : 100,
				"endIngestion" : "2018-04-23 09:24:06",
				"errorMessage" : null,
				"ingestionJobKey" : 310,
				"ingestionType" : "Add-Content",
				"label" : "My Title of the video_2 content",
				"mediaItemKey" : 66,
				"startIngestion" : "2018-04-23 09:23:45",
				"status" : "End_TaskSuccess",
				"uploadingProgress" : null,
				"videoDetails" : 
				{
					"audioBitRate" : 128517,
					"audioChannels" : 2,
					"audioCodecName" : "aac",
					"audioSampleRate" : 48000,
					"bitRate" : 936267,
					"durationInMilliSeconds" : 2378000,
					"videoAvgFrameRate" : "25/1",
					"videoBitRate" : 765777,
					"videoCodecName" : "h264",
					"videoHeight" : 360,
					"videoProfile" : "Constrained Baseline",
					"videoWidth" : 640
				}
			},
			{
				"endIngestion" : "2018-04-23 09:24:15",
				"errorMessage" : null,
				"ingestionJobKey" : 311,
				"ingestionType" : "Concat-Demuxer",
				"label" : "",
				"mediaItemKey" : 67,
				"startIngestion" : "2018-04-23 09:23:45",
				"status" : "End_TaskSuccess",
				"videoDetails" : 
				{
					"audioBitRate" : 128516,
					"audioChannels" : 2,
					"audioCodecName" : "aac",
					"audioSampleRate" : 48000,
					"bitRate" : 898950,
					"durationInMilliSeconds" : 4756000,
					"videoAvgFrameRate" : "1522073600/60883763",
					"videoBitRate" : 765918,
					"videoCodecName" : "h264",
					"videoHeight" : 360,
					"videoProfile" : "Constrained Baseline",
					"videoWidth" : 640
				}
			},
			{
				"endIngestion" : "2018-04-23 09:24:17",
				"errorMessage" : null,
				"ingestionJobKey" : 312,
				"ingestionType" : "Cut",
				"label" : "",
				"mediaItemKey" : 68,
				"startIngestion" : "2018-04-23 09:23:45",
				"status" : "End_TaskSuccess",
				"videoDetails" : 
				{
					"audioBitRate" : 128496,
					"audioChannels" : 2,
					"audioCodecName" : "aac",
					"audioSampleRate" : 48000,
					"bitRate" : 899753,
					"durationInMilliSeconds" : 1800000,
					"videoAvgFrameRate" : "575936000/23038259",
					"videoBitRate" : 766792,
					"videoCodecName" : "h264",
					"videoHeight" : 360,
					"videoProfile" : "Constrained Baseline",
					"videoWidth" : 640
				}
			},
			{
				"encoding" : 
				{
					"encodingFailuresNumber" : 0,
					"encodingJobEnd" : null,
					"encodingJobStart" : "2018-04-23 09:24:24",
					"encodingProfileKey" : 1,
					"encodingProgress" : 0,
					"encodingStatus" : "Processing"
				},
				"endIngestion" : null,
				"errorMessage" : null,
				"ingestionJobKey" : 313,
				"ingestionType" : "Encode",
				"label" : "my label - EncodingProfileKey 1",
				"startIngestion" : "2018-04-23 09:23:45",
				"status" : "Start_TaskQueued"
			},
			{
				"encoding" : 
				{
					"encodingFailuresNumber" : 0,
					"encodingJobEnd" : null,
					"encodingJobStart" : null,
					"encodingProfileKey" : 2,
					"encodingProgress" : null,
					"encodingStatus" : "ToBeProcessed"
				},
				"endIngestion" : null,
				"errorMessage" : null,
				"ingestionJobKey" : 314,
				"ingestionType" : "Encode",
				"label" : "my label - EncodingProfileKey 2",
				"startIngestion" : "2018-04-23 09:23:45",
				"status" : "Start_TaskQueued"
			}
		]
	}
}
```

## Error Response
See [Common Error Responses](https://github.com/giulianoc/CatraMMS/wiki/A.1-Common-error-responses)

## Sample Call
Assuming:
* UserKey: 5
* APIKey: SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP

`curl -k -v -u 5:SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP https://mms-api.catrasoft.cloud/catramms/v1/ingestionsRoot/74`
