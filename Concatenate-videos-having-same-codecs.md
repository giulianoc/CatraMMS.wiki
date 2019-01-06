* Concatenate videos having same codecs and add the new generated video into the MMS
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.6-Ingestion-a-new-Command) (HTTP POST)
   * Concat Demuxer [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_7_Concat_Demuxer_JSON_format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * simple ([JSON example](https://github.com/giulianoc/CatraMMS/wiki/JSON-Example.14-Concat-Demuxer))
   * add several contents and their concatenation using the same workflow ([JSON example](https://github.com/giulianoc/CatraMMS/wiki/JSON-Example.15-Contents-and-Concatenation))
   * add two new contents, concat, cut and encode it using the same workflow ([JSON example](https://github.com/giulianoc/CatraMMS/wiki/JSON-Example.25-Contents-Concat-Cut-and-Encode))
   * add two new contents, concat, cut and encode it using the same workflow ([JSON example](https://github.com/giulianoc/CatraMMS/wiki/JSON-Example.25-Contents-Concat-Cut-and-Encode))
   * add two new contents, concat, cut and encode it using the same workflow. The temporary files (the initial two sources and the concat file) will be removed ([JSON example](https://github.com/giulianoc/CatraMMS/wiki/JSON-Example.29-Contents-Concat-Cut-Encode-and-Remove))
