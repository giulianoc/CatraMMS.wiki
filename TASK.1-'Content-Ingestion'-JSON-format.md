```javascript
"Task": {
        // optional
        Label="...",

        // mandatory
        "Type": "Content-Ingestion",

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
                "userData": { },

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

                "Territories": {
                        "default": {
                        "startPublishing": "NOW",
                        "endPublishing": "FOREVER"
                        }
                }
       }
}
```
* **ContentType**
   * video
   * audio
   * image
