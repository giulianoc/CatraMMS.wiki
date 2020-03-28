## Overview
This command is used to remove a WorkflowAsLibrary from the CatraMMS.

## URI
* /catramms/v1/workflowAsLibrary/:workflowAsLibraryKey

## Method 
DELETE

## URL Params
### Required
* workflowAsLibraryKey: workflow as library key to be removed
   * Example: 456

### Optional
None

## Payload Data
None

## Success Response
### Code
200 OK

### Content
None

## Error Response
See [Common Error Responses](https://github.com/giulianoc/CatraMMS/wiki/A.1-Common-error-responses)

## Sample Call
Assuming:
* UserKey: 5
* APIKey: SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP

`curl -k -v -X DELETE -u 5:SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP https://mms-api.catrasoft.cloud/catramms/v1/workflowAsLibrary/456`
