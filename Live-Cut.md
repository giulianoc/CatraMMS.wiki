Live-Cut performs a cut on a recording that is still in progress or already finished.
It works on the Chunks of the recording.
Live-Cut selects all the Chunks to be used for the Live-Cut.
Then it creates a new Workflow to concatenate all these chunks and to perform a cut to generate the requested new Media Item.

![Live Cut](https://github.com/giulianoc/CatraMMS/blob/master/docs/Live-Cut-Example.png)

* Cut a live feed and add the new generated video into the MMS
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.6-Ingestion-a-new-Command) (HTTP POST)
   * Live Cut [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_36_Live_Cut_JSON_Format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * simple ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_36_Example_1.txt))

