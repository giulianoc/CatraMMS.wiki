## Overview
* Update a Workspace using the values provided in the body of the request
* The userKey and workspaceKey are returned to the client

## URI
/catramms/v1/workspace

## Method 
PUT

## URL Params
### Required
* userAlreadyPresent=[boolean], it specifies if the sharing will be with a User that is already present in MMS or it has to be created.
   * example: userAlreadyPresent=true
* ingestWorkflow=[boolean]
   * example: ingestWorkflow=true
* createProfiles=[boolean]
   * example: createProfiles=true
* deliveryAuthorization=[boolean]
   * example: deliveryAuthorization=true
* shareWorkspace=[boolean]
   * example: shareWorkspace=true

### Optional
None


## Payload Data
* In case the userAlreadyPresent parameter is false the body needs all the below fields. Otherwise only the EMail parameter is needed.

```javascript
{
   "Name": "giuliano",
   "EMail": "admin@mycompany.com",
   "Password": "kskhkd_3rR",
   "Country": "Italy"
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

