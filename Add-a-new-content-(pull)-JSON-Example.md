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
            "SourceFileName": "123456.mp4",
            "userData": { "MyData": "this is my data" },
            "Title": "${Title}"
        }
    }
}
```