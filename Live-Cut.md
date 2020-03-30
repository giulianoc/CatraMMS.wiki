Live-Cut performs a cut on a live feed.
In order to make the Live-Cut working fine, it is supposed that a Live-Recorder task is active on the same live feed.
Live-Cut generates a new Workflow to concatenate all the chunks needed and then performs a cut generating a new Media Item.

* Cut a live feed and add the new generated video into the MMS
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.6-Ingestion-a-new-Command) (HTTP POST)
   * Live Cut [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_36_Live_Cut_JSON_Format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * simple ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_36_Example_1.txt))

