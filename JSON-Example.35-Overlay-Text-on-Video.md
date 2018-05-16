```javascript
{
    "Type": "Workflow",
    "Label": "1",
    "Variables": {
        "Title": "My Title of the content"
    },
    "Task": {
        "Label": "my label",
        "Type": "Overlay-Text-On-Video",
        "Parameters": {
            "References": [
                { "ReferenceMediaItemKey": 12 }
            ],
            "Text": "This video is for adult",                                  
            "ImagePosition_Y_InPixel": "10",                                
            "UserData": { "MyData": "this is my data" },
            "Title": "${Title}"
        }
    }
}
```