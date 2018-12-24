## Overview
* Create a new Workspace (disabled) in the MMS
* An email is sent to the User containing the confirmation code. It will be used to confirm the User-Workspace and enable the Workspace ([confirm](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.2-Confirm-the-User-registration)).
* The workspaceKey is returned to the client

## URI
/catramms/v1/workspace

## Method 
POST

## URL Params
### Required
None

### Optional
None


## Payload Data
```javascript
{
   "WorkspaceName": "MyWorkspace"
}
```

## Success Response
### Code
201 Created

### Content
```javascript
{ 
   "workspaceKey": 12
}
```

## Error Response
See [Common Error Responses](https://github.com/giulianoc/CatraMMS/wiki/A.1-Common-error-responses)


## Sample Call
curl -k -v -X POST -d '{"WorkspaceName": "CatraSoft" }' https://mms-api.catrasoft.cloud/catramms/v1/workspace
