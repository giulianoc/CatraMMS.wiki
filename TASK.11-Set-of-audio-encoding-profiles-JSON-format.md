```javascript
{
    // mandatory
    "Label": "Sport",

    "profiles": [
        {
            // mandatory
            "Label": "Sport",

            // mandatory: 3gp, mp4, webm, segment, (avi, hls, mov, mpeg)
            "fileFormat": "mp4",

            // mandatory
            "audio": {

                // mandatory: aac, libfdk_aac, libvo_aacenc, libvorbis
                "codec": "aac",

                // mandatory (kbps)
                "kBitRate": 64,

                // optional: 1: mono, 2: stereo
                "channelsNumber": 2,

                // optional (Hz)
                "sampleRate": 44100
            }   
        }
    ]
}
```