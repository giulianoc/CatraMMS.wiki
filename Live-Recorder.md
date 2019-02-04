The Live-Recorder Task save the live stream in segment files, Media Items ingested into the MMS.
These Media Items will have:
* a custom Title metadata
* two custom fields added to the UserData json:
   * utcChunkStartTime containing the UTC time of the Start Time of the Media Item 
   * utcChunkEndTime containing the UTC time of the End Time of the Media Item 

   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.6-Ingestion-a-new-Command) (HTTP POST)
   * Live-Recorder [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_29_Live_Recorder_JSON_Format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * simple ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_29_Example_1.txt))
