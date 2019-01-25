The FaceIdentification Task receives a video as input and generates another video (an avi video using h264 as codec without audio) that it is a copy of the input video where all the faces are highlighted with a circle or a rectangle having the name identified face.

This Task receives a list of tags to be used as filter to select images inside the MMS to be used to train the deep learned model to identify the face inside a video.

   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.6-Ingestion-a-new-Command) (HTTP POST)
   * Face identification [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_28_Face_Identification_JSON_Format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * simple ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_28_Example_1.txt))
