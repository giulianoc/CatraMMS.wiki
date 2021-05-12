* This task creates a video that is the composition of the intro, main and outro videos.



* The last part of the intro video is overlayed with the initial part of the main video
* The initial part of the outro video is overlayed with the last part of the main video
* Generally the intro and outro videos have an alpha component (transparency) that is used during the overlay. This is used to implement a 'transition' from the intro video to the main video and from the main video to the outro video

* The resulting video will be:
   * <intro><*><main><*><outro>
* where <*> is the overlayed part generally used to manage a 'transition' between the two videos. For this reason intro and outro may contain an alpha component to be transparent during the overlay with the main video.
* This task will mute (default behavior) the audio of the intro and outro videos during the overlay.

   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.6-Ingestion-a-new-Command) (HTTP POST)
   * Overlay of Intro and Outro videos on the main video [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_39_Intro_Outro_Overlay_JSON_format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * simple ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_39_Example_1.txt))
