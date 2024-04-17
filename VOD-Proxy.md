VOD Proxy implements the VOD/Playlist to Live functionality, it is used to loop one or more Videos and proxy it to a "live destination" (i.e.: CDN, HLS, ...).

VOD Proxy is the same as the Live-Proxy but it gets as input one or more VideoOnDemands. For this reason, VOD Proxy supports all the output functionalities described into the [Live-Proxy](https://github.com/giulianoc/CatraMMS/wiki/Live-Proxy) task.

* [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.6-Ingestion-a-new-Command) (HTTP POST)
* VOD Proxy [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_40_VOD_Proxy_JSON_Format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * simple ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_40_Example_1.txt))
