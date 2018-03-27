## Overview
* Create a new Customer in the MMS
* A Confirmation Code is sent to the Customer through an email
* The Customer will be enabled only when the confirmation code received by email is sent through the confirmCustomer API
* The customer will be able to do Encoding, Processing and Delivery of contents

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
{
“**Name**”: “Mycompany”,
“**EMail**”: “admin@mycompany.com”,
“**Password**”: “kskhkd_3rR”,
“EncodingPriority”: “Low”,
“EncodingPeriod”: “Daily”,
“MaxIngestionsNumber”: 10,
“MaxStorageInGB”: 15
}

* **Bold**: mandatory field
* EncodingPriority options: “Low”, “Medium” or “High”, default is “Low”
* EncodingPeriod options: “Daily”, “Weekly”, “Monthly” or “Yearly”, default is “Daily”
* MaxIngestionsNumber default is 1
* MaxStorageInGB default is 1
* EncodingPeriod and MaxIngestionsNumber are evaluated together, in our example the customer will be able to ingest maximum 10 contents every day


## Success Response
### Code
201 Created

### Content
{ “customerKey”: 12 }


## Error Response
See [Common Error Responses](https://github.com/giulianoc/CatraMMS/wiki/A.1-Common-error-responses)


## Sample Call
Assuming:
* Admin CustomerKey: 1
* Admin APIKey: SU1.8ZO1O2z0geezR97BIPvAz2y4LNUsCKbKJrSrQ_S4z6J3HdZ6~p0q.rUf2xSoyb


`curl -v -X POST -u 1:SU1.8ZO1O2z0geezR97BIPvAz2y4LNUsCKbKJrSrQ_S4z6J3HdZ6~p0q.rUf2xSoyb`
 `-d '{"Name": "CatraSoft", "EMail": "giuliano@catrasoftware.it", "Password": "giuliano" }' http://mms.calber.org/catramms/customer`
