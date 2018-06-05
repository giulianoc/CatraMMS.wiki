A content (video, audio or image) can be encoded using one or more profiles.

There are several [Predefined Encoding Profiles](https://github.com/giulianoc/CatraMMS/wiki/Predefined-encoding-profiles) defined by the MMS system,
however a User can define new encoding profiles into MMS.

It is possible to add a single encoding profile as well as a set of profiles and apply the entire set of profiles 
to one content using just one command.

## Video Encoding profiles

* Add **one** video encoding profile into MMS
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/Command.8-Add-profile) (HTTP PUT)
   * Video encoding profile [**JSON format**](https://github.com/giulianoc/CatraMMS/wiki/TASK.16-Video-encoding-profile-JSON-format) (body of the PUT)
   * Examples (body of the PUT)
      * This example adds one profile. ([JSON example](https://github.com/giulianoc/CatraMMS/wiki/JSON-Example.30-Video-Profile))

* Add a **set** of video encoding profiles into MMS
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.1-Add-Profiles-Set-Command) (HTTP PUT)
   * Set of video encoding profiles [**JSON format**](https://github.com/giulianoc/CatraMMS/wiki/TASK.10-Set-of-video-encoding-profiles-JSON-format) (body of the PUT)
   * Examples (body of the PUT)
      * This example adds two profiles (Profile_1 and Profile_2) and associate these two profiles to the 'Sport' profiles set. Both the single profiles and the profiles set can be used to encode a content. ([JSON example](https://github.com/giulianoc/CatraMMS/wiki/JSON-Example.18-Video-Profiles-Set))

## Audio Encoding profiles

* Add **one** audio encoding profile into MMS
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/Command.8-Add-profile) (HTTP PUT)
   * Audio encoding profile [**JSON format**](https://github.com/giulianoc/CatraMMS/wiki/TASK.17-Audio-encoding-profiles-JSON-format) (body of the PUT)
   * Examples (body of the PUT)
      * This example adds one profile. ([JSON example](https://github.com/giulianoc/CatraMMS/wiki/JSON-Example.31-Audio-Profile))

* Add a **set** of audio encoding profiles into MMS
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.1-Add-Profiles-Set-Command) (HTTP PUT)
   * Set of audio encoding profiles [**JSON format**](https://github.com/giulianoc/CatraMMS/wiki/TASK.11-Set-of-audio-encoding-profiles-JSON-format) (body of the PUT)
   * Examples (body of the PUT)
      * ([JSON example](https://github.com/giulianoc/CatraMMS/wiki/JSON-Example.19-Audio-Profiles-Set))

## Image Encoding profiles

* Add **one** image encoding profile into MMS
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/Command.8-Add-profile) (HTTP PUT)
   * Image encoding profile [**JSON format**](https://github.com/giulianoc/CatraMMS/wiki/TASK.18-Image-encoding-profile-JSON-format) (body of the PUT)
   * Examples (body of the PUT)
      * ([JSON example](https://github.com/giulianoc/CatraMMS/wiki/JSON-Example.32-Image-Profile))

* Add a **set** of image encoding profiles into MMS
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.1-Add-Profiles-Set-Command) (HTTP PUT)
   * Set of image encoding profiles [**JSON format**](https://github.com/giulianoc/CatraMMS/wiki/TASK.13-Set-of-image-encoding-profiles-JSON-format) (body of the PUT)
   * Examples (body of the PUT)
      * ([JSON example](https://github.com/giulianoc/CatraMMS/wiki/JSON-Example.20-Image-Profiles-Set))
