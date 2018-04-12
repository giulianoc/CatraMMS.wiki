```javascript
{
    "EncodingProfilesSetName": "Sport",     // mandatory
    "profiles": [
        {
            "EncodingProfileName": "Sport",     // mandatory
            "fileFormat": "segment", // // mandatory: oppure?
            "video": {  // optional
                "codec": "libx264",    // mandatory: libx264 or libvpx
                "profile": "",  // optional: if libx264: high, baseline, main - if libvpx: best, good
                "width": "", // mandatory: it could be event -1 or -2, perchè è una stringa?
                "height": "", // mandatory: it could be event -1 or -2, perchè è una stringa?
                "bitrate": "",  // mandatory: perchè stringa?
                "twoPasses": true, // mandatory only if fileformat is different from segment
                "maxRate": "", // optional: perchè è una stringa?
                "bufSize": "" // optional: perchè è una stringa?
                frameRate?
                keyFrameIntervalInSeconds?
            }   
            "audio": {  // mandatory
                "codec": "libaacplus",    // mandatory: libaacplus, libfdk_aac, libvo_aacenc, libvorbis
                "bitrate": "",  // mandatory: perchè stringa?
                channels?
                sampling rate?
            }   
        }
    ]
}
```