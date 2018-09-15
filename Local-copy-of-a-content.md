* Local copy of the content, the file is copied to a local directory of the MMS system. In order this Task to work the following requirements has to be fulfilled
   * the Task has to be enabled through the 'LocalCopyTaskEnabled' configuration item. By default this Task is disabled and it cannot be enabled in the MMS cloud services.
   * the destination directory cannot be within the dedicated storage managed by MMS.
* A use case for this Task is when the MMS system is deployed in your premises and it is needed to copy the file in a specific mounted directory for your purposes.

   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.6-Ingestion-a-new-Command) (HTTP POST)
   * Local-Copy [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_23_Local_Copy_JSON_Format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * simple ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_23_Example_1.txt))
