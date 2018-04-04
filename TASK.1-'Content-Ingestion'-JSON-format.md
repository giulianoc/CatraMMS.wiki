```javascript
"Task": {
        // optional
        Label="...",

        // mandatory
        "Type": "Content-Ingestion",

        "Parameters": {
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
* **ContentType**
   * video
   * audio
   * image
* **EncodingProfilesSet**
   * systemDefault
   * customerDefault
   * \<custom EncodingProfilesSet name\>: name associated by the customer to a set of encoding profiles
* **EncodingPriority** (in case the selected Encoding Priority overcomes the * MaxEncodingPriority of the Customer, this one will be used)
   * low
   * medium
   * high
