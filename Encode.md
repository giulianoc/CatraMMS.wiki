Encode a video, audio or image.

It is possible to specify a single encoding profile or a set of profiles, in this last case several encodings will be executed and several media files will be generated.

The encoding will be done by an Encoder selected among the default pool associated to the Workspace or it is possible to specify the pool of Encoders to be used.

It is also possible to specify a filter to be applied during the encoding. Example of filters are:
* overlay text
* draw box
* crop
* ...

   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.6-Ingestion-a-new-Command) (HTTP POST)
   * Encode [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_12_Encode_JSON_format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * simple ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_12_Example_1.txt))
   * add a new content and encode it using the same workflow ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_12_Example_2.txt))
   * add two new contents, concat, cut and encode it using the same workflow ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_12_Example_3.txt))
   * add two new contents, concat, cut and encode it using the same workflow. The temporary files (the initial two sources and the concat file) will be removed ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_12_Example_4.txt))

