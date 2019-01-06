A content (video, audio or image) can be encoded using one or more profiles.

There are several [Predefined Encoding Profiles](https://github.com/giulianoc/CatraMMS/wiki/Predefined-encoding-profiles) defined by the MMS system,
however a User can define new encoding profiles into MMS.

It is possible to add a single encoding profile as well as a set of profiles and apply the entire set of profiles 
to one content using just one command.

## Video Encoding profiles

* Add **one** video encoding profile into MMS
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/Command.8-Add-profile) (HTTP PUT)
   * Video encoding profile [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_16_Video_encoding_profile_JSON_format.txt) (body of the PUT)
   * Examples (body of the PUT)
      * This example adds one profile. ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_16_Example_1.txt))

## Audio Encoding profiles

* Add **one** audio encoding profile into MMS
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/Command.8-Add-profile) (HTTP PUT)
   * Audio encoding profile [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_17_Audio_encoding_profiles_JSON_format.txt) (body of the PUT)
   * Examples (body of the PUT)
      * This example adds one profile. ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_17_Example_1.txt))

## Image Encoding profiles

* Add **one** image encoding profile into MMS
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/Command.8-Add-profile) (HTTP PUT)
   * Image encoding profile [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_18_Image_encoding_profile_JSON_format.txt) (body of the PUT)
   * Examples (body of the PUT)
      * ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_18_Example_1.txt))

## **Set** of encoding profiles into MMS
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.1-Add-Profiles-Set-Command) (HTTP PUT)
   * Set of encoding profiles [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_10_Set_of_video_encoding_profiles_JSON_format.txt) (body of the PUT)
   * Examples (body of the PUT)
      * This example adds two profiles (Profile_1 and Profile_2) and associate these two profiles to the 'Sport' profiles set. Both the single profiles and the profiles set can be used to encode a content. ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_10_Example_1.txt))

