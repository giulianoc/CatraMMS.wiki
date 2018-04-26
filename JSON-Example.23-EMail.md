```javascript
{
    "Type": "Workflow",
    "Label": "1",
    "Task": {
        "Label": "my label",
        "Type": "Email-Notification",
        "Parameters": {
            "References": [
                { "ReferenceIngestionJobKey": 11 }
            ],
            "EmailAddress": "giulianoc@catrasoftware.it",
            "Subject": "Task finished",
            "Message": "Task __INGESTIONJOBKEY__ has finished"
        }
    }
}
```
