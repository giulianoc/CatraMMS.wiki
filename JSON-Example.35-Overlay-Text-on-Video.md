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
            "TextPosition_X_InPixel"="(video_width-text_width)/2"
            "TextPosition_Y_InPixel"="(video_height-text_text_height)/2"
            "FontSize": 24,
            "FontColor": "red",
            "TextPercentageOpacity": 20,
            "BoxEnable": true,
            "BoxColor": "red",
            "BoxPercentageOpacity": 50,

            "UserData": { "MyData": "this is my data" },
            "Title": "${Title}"
        }
    }
}
```