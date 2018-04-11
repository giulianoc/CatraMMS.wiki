* **Pull option**: the Pull option means that the binary of the content is downloaded by the MMS. The protocols supported are: http, https, ftp and ftps. The pull option supports the _Resume_ in case of a fault during the download of the content.
   * The ingestion of a new Content adds in a queue the information of the content to be added to the MMS
   * In the Pull option the metadata specifies, through the SourceURL field, the URL that will be used by MMS to download the binary of the Content
   * A resume might be used in case the download fails for any reason. Moreover a number of retries is used in case of network issues.
   * [JSON example in case of pull](https://github.com/giulianoc/CatraMMS/wiki/1.2.1.1-Example-JSON-(Pull))
