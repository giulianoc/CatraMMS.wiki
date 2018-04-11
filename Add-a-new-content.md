* **Pull option**: the Pull option means the binary of the content is downloaded by the MMS. The protocols supported are: http, https, ftp and ftps. The pull option supports the _Resume_ in case of a fault during the download of the content.
   * In the Pull option the metadata contains the URL to be used to download the content (SourceURL)
   * A resume might be used in case the download fails for any reason. Moreover a number of retries is used in case of network issues.

Here follows:
   * [the command details](https://github.com/giulianoc/CatraMMS/wiki/1.2.3-Ingestion:-a-new-Command) to add a new content
   * [a JSON example in case of pull](https://github.com/giulianoc/CatraMMS/wiki/1.2.1.1-Example-JSON-(Pull))
