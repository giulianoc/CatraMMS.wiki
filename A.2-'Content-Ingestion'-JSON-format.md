```javascript
{
        // mandatory
        "**Type**": "ContentIngestion",

        "ContentIngestion": {
                // mandatory in case of a pull (http/https/ftp/ftps/move/copy)
                "SourceURL": "http://myhost/example.mp4",

                // mandatory
                "SourceFileName": "2523221.mp4",

                // mandatory: "video" or "audio" or "image"
                "ContentType": "video",

                // optional. It is a unique name that a Customer can specify for the Content.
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

                // optional: "systemDefault" or "customerDefault" or <custom name>
                // if not present, "customerDefault" is used
                "EncodingProfilesSet": "customerDefault",

                // optional: "low", "default", "high"
                "EncodingPriority": "low",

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
* **Bold** is used to specify the field is mandatory
* **ContentType** is “video”, “audio” or “image”
* **EncodingProfilesSet** is:
“systemDefault": the system default encoding profiles will be used
"customerDefault": the customer default encoding profiles will be used
“<custom name>”: the encoding profiles identified by <custom name> will be used. A customer could associate a set of encoding profiles to a name defined by him (what here is specified by <custom name>).
* **EncodingPriority** could be “low”, “medium” and “high”. In case the Encoding Priority defined here overcomes the * MaxEncodingPriority of the Customer, this one will be used.
