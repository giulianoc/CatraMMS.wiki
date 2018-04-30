```javascript
{
    "Type": "Workflow",
    "Label": "...",
    "Variables": {
        "Title": "My Title of the content"
    },
    "Task": {
        "Label": "...",
        "Type": "Content-Ingestion",
        "Parameters": {
            "SourceURL": "http://techslides.com/demos/sample-videos/small.mp4",
            "FileFormat": "mp4",
            "UserData": { "MyData": "this is my data" },
            "Title": "${Title}"
        }
    }
}
```
