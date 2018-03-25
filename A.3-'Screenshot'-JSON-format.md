```javascript
{
        // mandatory
        "Type": "Screenshot",

        "Screenshot": {
                // mandatory. It is the key used to identify the video by which retrieve the image (screenshot)
                "ReferenceUniqueName": "video id",

                // mandatory
                "Type": "SingleFrame",

                // mandatory in case Type is 'SingleFrame'
                "TimePositionInSeconds": 3.5,

                // mandatory in case Type is 'PeriodicFrame'
                "PeriodInSeconds": 5,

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

* **Screenshot->Type**
   * SingleFrame
   * PeriodicFrame
   * All-I-Frames
* **EncodingProfilesSet**
   * systemDefault
   * customerDefault
   * \<custom EncodingProfilesSet name\>: name associated by the customer to a set of encoding profiles
