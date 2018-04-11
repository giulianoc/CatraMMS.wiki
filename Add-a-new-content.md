### Pull option
The Pull option means the binary of the content is downloaded by the MMS. The protocols supported are: http, https, ftp and ftps. The pull option supports the _Resume_ in case of a fault during the download of the content.
* In the Pull option the metadata contains the URL to be used to download the content ('SourceURL' item)
* A resume might be used in case the download fails for any reason. Moreover a number of retries is used in case of network issues.

Here follows:
* the [command details](https://github.com/giulianoc/CatraMMS/wiki/1.2.3-Ingestion:-a-new-Command) to add a new content
* a metadata [JSON example](https://github.com/giulianoc/CatraMMS/wiki/Add-a-new-content-(pull)-JSON-Example) in case of pull
* Content Ingestion metadata [**JSON format**](https://github.com/giulianoc/CatraMMS/wiki/TASK.1-'Content-Ingestion'-JSON-format)


### Push option
The Push option means the binary of the content is uploaded by the Client through HTTP. Push supports two options: single request and multiple chunks.
1. **Push -> single request**: the Client should use this option if the file is small enough to upload again in its entirety if the connection fails. This approach is usually best, since it requires fewer requests and thus has better performance. 
2. **Push -> multiple chunks**: use this option for larger files or less reliable network connections. Use this approach even in case you need to reduce the amount of data transferred in any single request. You might need to do this when there is a fixed time limit for individual requests. The media binary file is split in several chunks and the single chunks, one by one, are sent to the MMS platform. A script is provided to take care of slicing the content in chunks and upload to the CatraMMS platform.

The Push option consists of two steps:
1. First the metadata are ingested into the MMS
1. Second, the binary (video, audio, image) is uploaded into the MMS having as URL parameter the reference returned by the previous step

The metadata contains the filename ('SourceFileName' item) of the content that will be uploaded in the step nr. 2.

Here follows:
* the [command details](https://github.com/giulianoc/CatraMMS/wiki/1.2.3-Ingestion:-a-new-Command) to ingest the metadata (step nr. 1)
* a metadata [JSON Example](https://github.com/giulianoc/CatraMMS/wiki/Add-a-new-content-(push)-JSON-Example) in case of push
* Content Ingestion metadata [**JSON format**](https://github.com/giulianoc/CatraMMS/wiki/TASK.1-'Content-Ingestion'-JSON-format)
* [Command details](https://github.com/giulianoc/CatraMMS/wiki/1.2.2.2-Push:-Binary-upload) to upload the binary (step nr. 2)
