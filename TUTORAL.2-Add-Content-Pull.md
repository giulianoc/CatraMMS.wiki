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
* curl -k -v -X POST -u 5:SU1.8ZO1O2zVeBMNv9lzZ0whABXSAdjWrR~rpcnI5eaHNO2gysrNdAv8BNoWZB1eLP -d @demo_1.json -H "Content-Type: application/json" https://mms-api.catrasoft.cloud/catramms/v1/ingestion
