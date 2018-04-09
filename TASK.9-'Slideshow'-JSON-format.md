```javascript
"Task": {
        // optional
        Label="...",

        // mandatory
        "Type": "Slideshow",

        "Parameters": {
                // mandatory
                "SourceFileName": "2523221.jpg",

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

                // optional
                "Title": "My title",

                // optional
                "Ingester": "my ingester",

                // optional
                "Keywords": "my keywords",

                // optional
                "ContentProviderName": "default",

                "Territories": {
                        "Default": {
                                "StartPublishing": "NOW",
                                "EndPublishing": "FOREVER"
                        }
                }
       }
}
```
