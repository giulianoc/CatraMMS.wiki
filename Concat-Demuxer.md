* Concatenate videos having same codecs details and add the new generated video into the MMS
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.6-Ingestion-a-new-Command) (HTTP POST)
   * Concat Demuxer [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_07_Concat_Demuxer_JSON_format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * simple ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_07_Example_1.txt))
   * add several contents and their concatenation using the same workflow ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_07_Example_2.txt))
   * add two new contents, concat, cut and encode it using the same workflow ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_07_Example_3.txt))
   * add two new contents, concat, cut and encode it using the same workflow. The temporary files (the initial two sources and the concat file) will be removed ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_07_Example_4.txt))
