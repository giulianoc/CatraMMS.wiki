Reference manual for
* [Add Encoding Profiles](https://github.com/giulianoc/CatraMMS/wiki/Add-encoding-profiles)

## Input creation (json)
Create a file (videoProfiles.json) having the following content
```javascript
{
    "Label": "Sport",
    "profiles": [
        {
            "Label": "Profile_1",
            "fileFormat": "mp4",
            "video": {
                "codec": "libx264",
                "profile": "high",
                "width": 720,
                "height": 480,
                "kBitRate": 256,
                "twoPasses": true
            },
            "audio": {
                "codec": "aac",
                "kBitRate": 64
            }
        },
        {
            "Label": "Profile_2",
            "fileFormat": "mp4",
            "video": {
                "codec": "libx264",
                "profile": "high",
                "width": 720,
                "height": 480,
                "kBitRate": 128,
                "twoPasses": true
            },
            "audio": {
                "codec": "aac",
                "kBitRate": 64
            }
        }
    ]
}
```

## Command
Run the following HTTP PUT having as input userKey, APIKey and videoProfiles.json:
* curl -k -v -X PUT -u 654:SU1.8AO1O2z0gdezR99BIPvAz2y4LNUsCKcKJrSrQ_S4lS33iZ4zGJ8kfWxQqmOhKL -d @videoProfiles.json -H "Content-Type: application/json" https://mms-api.catrasoft.cloud/catramms/v1/profilesSet/video


The return will be:
* { "workflow": { "ingestionRootKey": 252, "label": "1" }, "tasks": [ { "ingestionJobKey": 841, "label": "My Title of the video_1 content" }, { "ingestionJobKey": 842, "label": "My Title of the video_2 content" } ] }
