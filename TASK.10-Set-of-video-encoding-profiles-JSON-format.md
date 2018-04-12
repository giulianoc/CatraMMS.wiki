```javascript
{
    // mandatory
    "Label": "Sport",

    "profiles": [
        {
            // mandatory
            "Label": "Sport",

            // mandatory: 3gp, mp4, webm, segment, (avi, hls, mov, mpeg)
            "fileFormat": "segment",

            // mandatory
            "video": {

                // mandatory: libx264, libvpx, ...
                "codec": "libx264",

                // optional: if libx264: high, baseline, main --- if libvpx: best, good
                "profile": "",

                // mandatory: it could be even -1 or -2
                "width": 200,
 
                // mandatory: it could be event -1 or -2
                "height": 500,

                // mandatory in kbps
                "kBitrate": 500,

                // mandatory only if fileformat is different from segment
                "twoPasses": true,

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