## Overview
* A User already registered has to be ‘confirmed’ through the confirmation code received by the User through an email
* Return the API Key to be used to call the MMS APIs

## URI
/catramms/v1/user/:UserKey/:ConfirmationCode

## Method 
GET

## URL Params
### Required
```javascript
* UserKey=[number]
example: UserKey=12
This is the UserKey returned by the register API
* ConfirmationCode=[string] 
example: ConfirmationCode=1387270786
```

### Optional
None

## Payload Data
None

## Success Response
### Code
200 OK
### Content
```javascript
{ 
   "apiKey": "SU1.8ZO1O2zRs.gL_nWYV4AZ0uU_dy89CXogV2eLaeQ0"
}
```

## Error Response
See [Common Error Responses](https://github.com/giulianoc/CatraMMS/wiki/A.1-Common-error-responses)

## Sample Call
Assuming:
* UserKey to be confirmed: 2
* Confirmation Code of the User to be confirmed: 2049792014

curl -k -v -X GET https://mms-api.catrasoft.cloud/catramms/v1/user/2/2049792014
