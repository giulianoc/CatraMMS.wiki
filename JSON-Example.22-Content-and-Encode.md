```javascript
{
    "Type": "Workflow",
    "Label": "1",
    "Variables": {
        "TitleOfVideo": "My Title of the video content",
        "TitleOfFrame": "My Title of the frame content"
    },
    "Task": {
        "Label": "...",
        "Type": "Content-Ingestion",
        "Parameters": {
            "SourceURL": "http://techslides.com/demos/sample-videos/small.mp4",
            "SourceFileName": "123456.mp4",
            "userData": { "MyData": "this is my video data" },
            "Title": "${TitleOfVideo}"
        },
        "OnSuccess": {
            "Task": {
                "Label": "my label",
                "Type": "Encode",
                "Parameters": {
                    "EncodingPriority": 0,
                    "EncodingProfilesSetKey": 1
                }
            }
        }
    }
}
```