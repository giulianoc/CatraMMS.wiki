## Overview
* Create a new User and his relative Workspace (disabled) in the MMS
* The userKey is returned to the client

## URI
/catramms/customer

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
   "EMail": "admin@mycompany.com",
   "Password": "kskhkd_3rR",
   "WorkspaceName": "MyWorkspace",
}
```

## Success Response
### Code
201 Created

### Content
```javascript
{ 
   "userKey": 12
}
```

## Error Response
See [Common Error Responses](https://github.com/giulianoc/CatraMMS/wiki/A.1-Common-error-responses)


## Sample Call
Assuming:
* Admin CustomerKey: 1
* Admin APIKey: SU1.8ZO1O2z0geezR97BIPvAz2y4LNUsCKbKJrSrQ_S4z6J3HdZ6~p0q.rUf2xSoyb


`curl -v -X POST -u 1:SU1.8ZO1O2z0geezR97BIPvAz2y4LNUsCKbKJrSrQ_S4z6J3HdZ6~p0q.rUf2xSoyb`
 `-d '{"Name": "CatraSoft", "EMail": "giuliano@catrasoftware.it", "Password": "giuliano" }' http://mms.calber.org/catramms/customer`
