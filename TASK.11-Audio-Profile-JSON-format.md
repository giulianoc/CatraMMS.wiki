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
            "audio": {

                // mandatory: aac, libfdk_aac, libvo_aacenc, libvorbis
                "codec": "aac",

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