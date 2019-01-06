* Encode a video, audio or image using a set of profiles already present in MMS
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.6-Ingestion-a-new-Command) (HTTP POST)
   * Encode [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_12_Encode_JSON_format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * simple ([JSON example](https://github.com/giulianoc/CatraMMS/wiki/JSON-Example.21-Encode-Video))
   * add a new content and encode it using the same workflow ([JSON example](https://github.com/giulianoc/CatraMMS/wiki/JSON-Example.22-Content-and-Encode))
   * add two new contents, concat, cut and encode it using the same workflow ([JSON example](https://github.com/giulianoc/CatraMMS/wiki/JSON-Example.25-Contents-Concat-Cut-and-Encode))
   * add two new contents, concat, cut and encode it using the same workflow. The temporary files (the initial two sources and the concat file) will be removed ([JSON example](https://github.com/giulianoc/CatraMMS/wiki/JSON-Example.29-Contents-Concat-Cut-Encode-and-Remove))

