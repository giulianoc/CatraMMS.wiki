Encode a video, audio or image.

By the 'Encoding profile type' parameter, it is possible to select a single encoding profile or a set of profiles

* 
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.6-Ingestion-a-new-Command) (HTTP POST)
   * Encode [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_12_Encode_JSON_format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * simple ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_12_Example_1.txt))
   * add a new content and encode it using the same workflow ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_12_Example_2.txt))
   * add two new contents, concat, cut and encode it using the same workflow ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_12_Example_3.txt))
   * add two new contents, concat, cut and encode it using the same workflow. The temporary files (the initial two sources and the concat file) will be removed ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_12_Example_4.txt))

