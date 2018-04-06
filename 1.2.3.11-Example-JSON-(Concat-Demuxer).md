```javascript
{
    "Type": "Workflow",
    "Label": "1",
    "Variables": {
        "Title": "My Title of the content"
    },
    "Task": {
        "Label": "my label",
        "Type": "Concat-Demuxer",
        "Parameters": {
            "SourceFileName": "123456.mp4",
            "References": [
                { "ReferenceMediaItemKey": 11 },
                { "ReferenceMediaItemKey": 12 }
            ],
            "userData": { "MyData": "this is my data" },
            "Title": "${Title}"
        }
    }
}
```
