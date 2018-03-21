
{
        // mandatory
        "Type": "ContentIngestion",

        // mandatory
        "Version": "1.0",

        "ContentIngestion": {
                // optional. It is a unique name that a Customer can specify for the Content.
                "UniqueName": "",

                // mandatory
                "Title": "RiscaldamentoDiMaradona.mpg",

                // optional
                "SubTitle": "aaaa",

                // optional
                "Ingester": "aaaa",

                // optional
                "Keywords": "aaa",

                // optional
                "Description": "aaa",

                // mandatory in case of a pull (http/https/ftp/ftps/move/copy)
                "SourceURL": "http://mediaww.rsi.ch/rsi/unrestricted/2018/02/15/2523221.mp4",

                // mandatory
                "SourceFileName": "2523221.mp4",

                // mandatory: "video" or "audio" or "image"
                "ContentType": "video",

                // optional
                "LogicalType": "Advertising",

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

* **Bold** is used to specify the field is mandatory
* **ContentType** is “video”, “audio” or “image”
* **EncodingProfilesSet** is:
“systemDefault": the system default encoding profiles will be used
"customerDefault": the customer default encoding profiles will be used
“<custom name>”: the encoding profiles identified by <custom name> will be used. A customer could associate a set of encoding profiles to a name defined by him (what here is specified by <custom name>).
* **EncodingPriority** could be “low”, “medium” and “high”. In case the Encoding Priority defined here overcomes the * MaxEncodingPriority of the Customer, this one will be used.
