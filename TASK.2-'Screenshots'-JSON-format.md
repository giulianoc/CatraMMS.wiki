```javascript
"Task": {
        // optional
        Label="...",

        // mandatory
        "Type": "Screenshots",

        "Parameters": {
                // mandatory. It is the key used to identify the video by which retrieve the image (screenshot)
                "ReferenceUniqueName": "video id",

                // mandatory
                "SourceFileName": "2523221.jpg",

                // optional. default is 0 
                "StartTimeInSeconds": 3.5,

                // optional
                "VideoFilter": "PeriodicFrame",

                // mandatory in case VideoFilter is present and it is 'PeriodicFrame' (i.e.: one image every 5 seconds)
                "PeriodInSeconds": 5,

                // optional
                // If not present, it will be generated screenshots up to the end of the video
                "FramesNumber": 5,
width
                // optional
                // if false (default), several files (images) are generated
                // if true one unique m-jpeg video is generated
                "M-JPEG": false,

                // optional
                // default is the width of the video
                "Width": 320,

                // optional
                // default is the height of the video
                "Height": 640,

                // optional: it might contain any kind of user data (json format).
                // The platform stores them and returns this data to the Customer 
                // every time is requested.
                // The UserData are involved in searches as well
                "UserData": { },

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
                        "Default": {
                                "StartPublishing": "NOW",
                                "EndPublishing": "FOREVER"
                        }
                }
       }
}
```

* **VideoFilter**
   * PeriodicFrame
   * All-I-Frames
* **EncodingProfilesSet**
   * systemDefault
   * customerDefault
   * \<custom EncodingProfilesSet name\>: name associated by the customer to a set of encoding profiles
