```javascript
{
    "Type": "Workflow",
    "Label": "My Workflow",
    "Variables": {
        "Title": "My Title of the content"
    },
    "Task": {
        "Label": "My Task",
        "Type": "Content-Ingestion",
        "Parameters": {
            "FileFormat": "mpg",
            "ContentType": "video",
            "userData": { "MyData": "this is my data" },
            "Title": "${Title}"
        }
    }
}
```
