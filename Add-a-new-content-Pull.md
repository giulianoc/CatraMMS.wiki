### Pull option
The Pull option means the binary of the content is downloaded by the MMS. The protocols supported are: http, https, ftp and ftps. The pull option supports the _Resume_ in case of a fault during the download of the content.
* In the Pull option the metadata contains the URL to be used to download the content ('SourceURL' item)
* A resume might be used in case the download fails for any reason. Moreover a number of retries is used in case of network issues.

References:
* the [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.6-Ingestion-a-new-Command) to add a new content (HTTP POST)
* Content Ingestion metadata [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_01_Add_Content_JSON_Format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * ([JSON example](https://github.com/giulianoc/CatraMMS/wiki/JSON-Example.1-Add-a-new-content-(pull)))
