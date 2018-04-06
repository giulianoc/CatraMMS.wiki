```javascript
"Task": {
        // optional
        Label="...",

        // mandatory
        "Type": "Cut",

        "Parameters": {
                // mandatory
                "SourceFileName": "2523221.jpg",

                // mandatory
                "References": [
                    // mandatory. Just one Reference needed to identify the video by which
                    // retrieve the Frame (screenshot).
                    // In case this task is placed inside an onSuccess event, the Reference... item can be omitted.
                    // In such a case, the System will automatically add the Reference... item using the key
                    // of the video by which this frame depend on.
                    // As reference can be used "ReferenceMediaItemKey" or "ReferenceUniqueName"

                    { "ReferenceMediaItemKey": 11 }
                ],

                // mandatory 
                "StartTimeInSeconds": 0.5,

                // optional: EndTimeInSeconds or MaxFramesNumber have to be present
                "EndTimeInSeconds": 3.5,

                // optional: EndTimeInSeconds or MaxFramesNumber have to be present
                "MaxFramesNumber": 10,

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
