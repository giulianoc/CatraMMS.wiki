```javascript
{
        // mandatory
        "Type": "Screenshot",

        "Screenshot": {
                // mandatory. It is the key used to identify the video by which retrieve the image (screenshot)
                "ReferenceUniqueName": "",

                // mandatory
                "TimePositionInSeconds": 3,

                // mandatory
                "SourceFileName": "2523221.jpg",

                // optional: it might contain any kind of user data (json format).
                // The platform stores them and returns this data to the Customer 
                // every time is requested.
                // The UserData are involved in searches as well
                "userData": { },

                // optional
                "Title": "RiscaldamentoDiMaradona.mpg",

                // optional
                "Ingester": "aaaa",

                // optional
                "Keywords": "aaa",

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