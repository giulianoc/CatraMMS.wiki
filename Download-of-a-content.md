The download of a content can be done in two steps:
* create a delivery authorization - (HTTP GET). This command creates a delivery authorization valid for a max number of retries (maxRetries parameter) and a time to live (ttlInSeconds parameter). By default (redirect parameter) this command performs a redirection with the download URL. In this scenario it is not needed the next command to download the content. In case the default redirection is not used, the next command has to be called to download the content.
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.9-Create-delivery-authorization)
* download the content - (HTTP GET).
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.10-Download-content)
