```javascript
{
        // mandatory
        "Type": "Screenshot",

        // mandatory
        "Version": "1.0",

        "Screenshot": {
                // One between "UniqueName" and "MediaItemKey" fields has to exist.
                // It is the key used to identify the video by which retrieve the image (screenshot)
                "UniqueName": "",
                "MediaItemKey": 1234,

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

                // mandatory
                "SourceFileName": "2523221.jpg",

                // optional
                "LogicalType": "Advertising",

                // optional: "systemDefault" or "customerDefault" or <custom name>
                // if not present, "customerDefault" is used
                "EncodingProfilesSet": "customerDefault",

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
* **EncodingProfilesSet** is:
  “systemDefault": the system default encoding profiles will be used
  "customerDefault": the customer default encoding profiles will be used
  “<custom name>”: the encoding profiles identified by <custom name> will be used. A customer could associate a 
  set of encoding profiles to a name defined by him (what here is specified by <custom name>).