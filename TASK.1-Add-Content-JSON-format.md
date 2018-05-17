```javascript
"Task": {
        // optional
        Label="...",

        // mandatory
        "Type": "Add-Content",

        "Parameters": {
                // mandatory in case of a pull (http/https/ftp/ftps/move/copy)
                "SourceURL": "http://myhost/example.mp4",

                // mandatory: extension of the file
                "FileFormat": "mp4",

                // optional. It is a unique name that a User can specify for the Content.
                // This field has to be unique within a Workspace
                "UniqueName": "",

                // optional: it might contain any kind of user data (json format).
                // The platform stores them and returns this data to the Customer 
                // every time is requested.
                // The UserData are involved in searches as well
                "UserData": { },

                // optional: it specifies the retention in days of the content.
                // By default it is 1 day
                "RetentionInDays": 2,

                // optional
                "Title": "Maradona.mpg",

                // optional
                "Ingester": "aaaa",

                // optional
                "Keywords": "aaa",

                // optional
                "MD5FileCheckSum": null,

                // optional
                "FileSizeInBytes": null,

                // optional
                "ContentProviderName": "default",

                // optional: it specifies the filename without extension when the content will be delivered
                "DeliveryFileName": "myFileName",

                // optional: by default the content is published.
                //    It specifies if and when the content is published.
                //    In case the content is not published, the delivery of the content will fail
                //    Possible values can be:
                //       - NOW
                //       - FOREVER
                //       - Zulu/UTC Date-time having the following format: YYYY-MM-DDTHH:MI:SSZ
                "Publishing": {
                    "StartPublishing": "NOW",
                    "EndPublishing": "FOREVER"
                }
       }
}
```
* **ContentType**
   * video
   * audio
   * image
