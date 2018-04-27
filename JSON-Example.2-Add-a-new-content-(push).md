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
            "FileFormat": "mp4",
            "userData": { "MyData": "this is my data" },
            "Title": "${Title}"
        }                                                                                            
    }                                                                                                
}                                              
```
