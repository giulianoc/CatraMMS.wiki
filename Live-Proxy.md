Live Proxy gets a live feed as input and proxy it to a destination that could be:
* CDN 77
* CDN AWS
* RTMP server

It could also create a live HLS stream whose delivery will be managed by the CatraMMS.

The output stream could be also changed adding a processing or a filter like:
* an encoding
* a change of the audio volume
* a black detect. In this case this task emits an onError event every time black is detected and creates a new Workflow with the Task connected to the onError event.
* a black frame. In this case this task emits an onError event every time a black frame is detected and creates a new Workflow with the Task connected to the onError event.
* a crop
* a draw box
* a freeze detect. In this case this task emits an onError event every time a freeze is detected and creates a new Workflow with the Task connected to the onError event.
* a silent detect. In this case this task emits an onError event every time a silent is detected and creates a new Workflow with the Task connected to the onError event.
* a text overlay

The Live-Proxy could manage also more than one output, for example one output could be a CDN and another output could be a RTMP server.

![Live Proxy example](https://github.com/giulianoc/CatraMMS/blob/master/docs/Live-Proxy-example.png)

   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.6-Ingestion-a-new-Command) (HTTP POST)
   * Live Proxy [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_34_Live_Proxy_JSON_Format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * simple ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_34_Example_1.txt))
