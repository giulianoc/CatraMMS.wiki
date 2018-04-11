## Overview
* A User already registered has to be ‘confirmed’ through the confirmation code sent by email
* Only a ‘confirmed’ customer is able to ingest, process and deliver contents

## URI
/catramms/customer/:CustomerKey/:ConfirmationCode

## Method 
PUT

## URL Params
### Required
* CustomerKey=[number]
example: CustomerKey=12
* ConfirmationCode=[string] 
example: ConfirmationCode=1387270786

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
* Admin CustomerKey: 1
* Admin APIKey: SU1.8ZO1O2z0geezR97BIPvAz2y4LNUsCKbKJrSrQ_S4z6J3HdZ6~p0q.rUf2xSoyb
* CustomerKey to be confirmed: 2
* Confirmation Code of the Customer to be confirmed:
2049792014

`curl -v -X PUT -u 1:SU1.8ZO1O2z0geezR97BIPvAz2y4LNUsCKbKJrSrQ_S4z6J3HdZ6~p0q.rUf2xSoyb`
 `http://mms.calber.org/catramms/customer/2/2049792014`
