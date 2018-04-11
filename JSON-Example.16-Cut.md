```javascript
{
    "Type": "Workflow",
    "Label": "1",
    "Variables": {
        "Title": "My Title of the content"
    },
    "Task": {
        "Label": "my label",
        "Type": "Cut",
        "Parameters": {
            "SourceFileName": "123456.mp4",
            "References": [
                { "ReferenceMediaItemKey": 11 }
            ],
            "StartTimeInSeconds": 1.0,
            "EndTimeInSeconds": 5.0,
            "userData": { "MyData": "this is my data" },
            "Title": "${Title}"
        }
    }
}
```
