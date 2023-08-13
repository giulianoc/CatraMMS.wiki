The Live-Recorder Task saves the live stream in segment files or chunks (Media Items) that are ingested into the MMS.
Therefore, the output of the Live-Recorder task are the chunks generated periodically.

The Workflow ingested by the MMS Task Manager to add the generated Chunks                              
will have the following variables:                                                                     
* currentUtcChunkStartTime, integer, UTC Start Time of the current chunk                               
* currentUtcChunkStartTime_HHMISS, string, Local Time having the HH:MI:SS format                       
* previousUtcChunkStartTime, integer, UTC Start Time of the previous chunk                             
* recordingCode, integer, delivery code of the Live Recorder                                           
* ingestionJobLabel, string, ingestion job label of the Live Recorder                                  

The [JSON format](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_29_Live_Recorder_JSON_Format.txt) specifies the metadata associated to each Media Item (chunk), however, the following metadata are filled by the MMS Task Manager:
* title, a custom Title containing the stream name (configuration label), the start and end time
* utcStartTimeInMilliSecs, this is a field added into the userData json and represents the Start UTC time of the Media Item 
* utcEndTimeInMilliSecs, this is a field added into the userData json and represents the End UTC time of the Media Item 

   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.6-Ingestion-a-new-Command) (HTTP POST)
   * Live-Recorder [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_29_Live_Recorder_JSON_Format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * simple ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_29_Example_1.txt))
