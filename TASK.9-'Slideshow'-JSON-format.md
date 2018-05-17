```javascript
"Task": {
        // optional
        Label="My Workflow",

        // mandatory
        "Type": "Slideshow",

        "Parameters": {
                // mandatory
                "References": [
                    // mandatory. As many References as the number of images.
                    // As reference can be used "ReferenceMediaItemKey" or "ReferenceUniqueName"

                    { "ReferenceMediaItemKey": 11 },
                    { "ReferenceMediaItemKey": 12 }
                ],

                // optional. default is 3 
                "DurationOfEachSlideInSeconds": 5,

                // optional. default is 30 
                "OutputFrameRate": 30,

                // optional: it might contain any kind of user data (json format).
                // The platform stores them and returns this data to the Customer 
                // every time is requested.
                // The UserData are involved in searches as well
                "UserData": { },

                // optional: it specifies the retention in days of the content.
                // By default it is 1 day
                "RetentionInDays": 2,

                // optional
                "Title": "My title",

                // optional
                "Ingester": "my ingester",

                // optional
                "Keywords": "my keywords",

                // optional
                "ContentProviderName": "default",

                // optional: it specifies the filename without extension when the content will be delivered
                "DeliveryFileName": "myFileName",

                // optional: by default the content is published.
                //    It specifies if and when the content is published.
                //    In case the content is not published, the delivery of the content will fail
                //    Possible values can be:
                //       - NOW
                //       - FOREVER
                //       - Zulu/UTC Date-time having the following format: YYYY-MM-DDTHH:MI:SSZ
                "Publishing": {
                    "StartPublishing": "NOW",
                    "EndPublishing": "FOREVER"
                }
       }
}
```
