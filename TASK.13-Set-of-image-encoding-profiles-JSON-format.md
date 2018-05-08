```javascript
{
    // mandatory
    "Label": "Sport",

    "profiles": [
        {
            // mandatory
            "Label": "Sport",

            // mandatory: JPG, GIF, PNG
            "format": "JPG",

            // mandatory
            "width": 200,

            // mandatory
            "height": 300,

            // mandatory
            // if aspectRatio is true the proportion are not mantained
            // if aspectRatio is false the proportion are mantained
            "aspectRatio": false,

            // mandatory: NoInterlace, LineInterlace, PlaneInterlace, PartitionInterlace
            "interlaceType": "NoInterlace"
        }
    ]
}
```