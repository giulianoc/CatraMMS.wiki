The Change-File-Format Task generates a new media file having the new format. 

This Task for sure will not perform any re-encoding and, in case a format cannot be changed to another format because of a codec that is used inside the source file and cannot be used in the destination file (i.e. h.265 cannot be used inside an .avi file format), an error is generated.

In case the source file format is the same as the output file format specified by this task, nothing is done.

   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.6-Ingestion-a-new-Command) (HTTP POST)
   * Change-File-Format [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_30_Change_File_Format_JSON_Format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * simple ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_30_Example_1.txt))
