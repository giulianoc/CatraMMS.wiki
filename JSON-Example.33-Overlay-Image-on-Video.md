```javascript
{
    "Type": "Workflow",
    "Label": "1",
    "Variables": {
        "Title": "My Title of the content"
    },
    "Task": {
        "Label": "my label",
        "Type": "Overlay-Image-On-Video",
        "Parameters": {
            "References": [
                { "ReferenceMediaItemKey": 11 },
                { "ReferenceMediaItemKey": 12 }
            ],
            "imagePosition_X_InPixel": "10",                                  
            "imagePosition_Y_InPixel": "10",                                
            "UserData": { "MyData": "this is my data" },
            "Title": "${Title}"
        }
    }
}
```
