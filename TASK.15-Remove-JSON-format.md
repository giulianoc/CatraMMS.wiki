```javascript
"Task": {
        // optional
        Label="...",

        // mandatory
        "Type": "Remove-Content",

        "Parameters": {
                // mandatory
                "References": [
                    // mandatory. Just one Reference needed to identify the video to be removed.
                    // In case this task is placed inside an onSuccess event, the Reference... item can be omitted.
                    // In such a case, the System will automatically add the Reference... item using the key
                    // of the video by which this frame depend on.
                    // As reference can be used "ReferenceMediaItemKey", "ReferenceUniqueName" or "ReferencePhysicalPathKey"

                    { "ReferenceMediaItemKey": 11 }
                ]
       }
}
```
