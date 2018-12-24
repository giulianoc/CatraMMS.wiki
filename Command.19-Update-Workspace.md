## Overview
* Update a Workspace using the values provided in the body of the request
* The userKey and workspaceKey are returned to the client

## URI
/catramms/v1/workspace

## Method 
PUT

## URL Params
### Required
None

### Optional
None


## Payload Data
```javascript
{
   "Enabled": true,
   "MaxEncodingPriority": "High",
   "EncodingPeriod": "Daily",
   "MaxIngestionsNumber": 20,
   "MaxStorageInMB": 20000,
   "LanguageCode": "en",
   "IngestWorkflow": true,
   "CreateProfiles": true,
   "DeliveryAuthorization": true,
   "ShareWorkspace": true,
   "EditMedia": true
}
```

## Success Response
### Code
200 Created

### Content
```javascript
{ 
   "Enabled": true,
   "MaxEncodingPriority": "High",
   "EncodingPeriod": "Daily",
   "MaxIngestionsNumber": 20,
   "MaxStorageInMB": 20000,
   "LanguageCode": "en",
   "IngestWorkflow": true,
   "CreateProfiles": true,
   "DeliveryAuthorization": true,
   "ShareWorkspace": true,
   "EditMedia": true
}
```

## Error Response
See [Common Error Responses](https://github.com/giulianoc/CatraMMS/wiki/A.1-Common-error-responses)


## Sample Call
curl -k -v -X PUT -d '{"Enabled": true, "MaxEncodingPriority": "High", "EncodingPeriod": "Daily", "MaxIngestionsNumber": 20, "MaxStorageInMB": 20000, "LanguageCode": "en", "IngestWorkflow": true, "CreateProfiles": true, "DeliveryAuthorization": true, "ShareWorkspace": true, "EditMedia": true }' https://mms-api.catrasoft.cloud/catramms/v1/workspace

