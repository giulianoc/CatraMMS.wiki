[API details](https://github.com/giulianoc/CatraMMS/wiki/Add-a-new-content-Pull)

Create a file (demo_1.json) having the following content
```javascript
{
        "Type": "Workflow",
        "Label": "Workflow 1",
        "Variables": {
                "Title": "My Title of the content"
        },
        "Task": {
                "Label": "This is my video",
                "Type": "Add-Content",
                "Parameters": {
                        "SourceURL": "http://techslides.com/demos/sample-videos/small.mp4",
                        "FileFormat": "mp4",
                        "ContentType": "video",
                        "UserData": { "MyData": "this is my data" },
                        "Title": "${Title}"
                }
        }
}
```

Run the following HTTP POST having as input demo_1.json, userKey and APIKey:
* curl -k -v -X POST -u 654:SU1.8AO1O2z0gdezR99BIPvAz2y4LNUsCKcKJrSrQ_S4lS33iZ4zGJ8kfWxQqmOhKL -d @demo_1.json -H "Content-Type: application/json" https://mms-api.catrasoft.cloud/catramms/v1/ingestion
