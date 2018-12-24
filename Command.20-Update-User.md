## Overview
* Update a User using the values provided in the body of the request

## URI
/catramms/v1/user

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
   "Name": "lkhlkh",
   "EMail": "jhdd@gimail.com",
   "Password": "Daily",
   "Country": 20
}
```

## Success Response
### Code
200 Created

### Content
```javascript
{ 
   "Name": "lkhlkh",
   "EMail": "jhdd@gimail.com",
   "Password": "Daily",
   "Country": 20
}
```

## Error Response
See [Common Error Responses](https://github.com/giulianoc/CatraMMS/wiki/A.1-Common-error-responses)


## Sample Call
curl -k -v -X PUT -d '{   "Name": "lkhlkh", "EMail": "jhdd@gimail.com", "Password": "Daily", "Country": 20
 }' https://mms-api.catrasoft.cloud/catramms/v1/user

