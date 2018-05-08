```javascript
"Task": {
        // optional
        Label="...",

        // mandatory
        "Type": "Overlay-Image-On-Video",

        "Parameters": {
                // mandatory
                "References": [
                    // mandatory. Two References needed to identify the Image and the Video needed for the Overlay.
                    // In case this task is placed inside an onSuccess event, the Reference... item can be omitted.
                    // In such a case, the System will automatically add the Reference... item using the key
                    // of the video and the key of the Image by which the Overlay depend on.
                    // As reference can be used "ReferenceMediaItemKey" or "ReferenceUniqueName"

                    { "ReferenceMediaItemKey": 11 },
                    { "ReferenceMediaItemKey": 12 }
                ],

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
