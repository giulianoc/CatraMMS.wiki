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
                "kBitRate": 500,

                // mandatory only if fileformat is different from segment
                "twoPasses": true,

                // optional (kbps)
                "kMaxRate": 1984,

                // optional (kbps)
                "kBufSize": 3968,

                // optional
                "frameRate": 30,

                // optional
                "keyFrameIntervalInSeconds": 2
            }

            // mandatory
            "audio": {

                // mandatory: libaacplus, libfdk_aac, libvo_aacenc, libvorbis
                "codec": "libaacplus",

                // mandatory in kbps
                "kBitRate": 64,

                // optional: 1: mono, 2: stereo
                "channelsNumber": 2,

                // optional in Hz
                "sampleRate": 44100
            }   
        }
    ]
}
```