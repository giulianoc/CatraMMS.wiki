The Live-Recorder Task saves the live stream in segment files, Media Items that are ingested into the MMS.
These Media Items will have the metadata specified by the user but the following three fields:
* Title, a custom Title is filled
* utcChunkStartTime, this is a field added into the UserData json and represents the Start UTC time of the Media Item 
* utcChunkEndTime, this is a field added into the UserData json and represents the End UTC time of the Media Item 

   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.6-Ingestion-a-new-Command) (HTTP POST)
   * Live-Recorder [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_29_Live_Recorder_JSON_Format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * simple ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_29_Example_1.txt))
