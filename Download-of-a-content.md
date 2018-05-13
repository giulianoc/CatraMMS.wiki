The download of a content has to be done in two steps:
1. create a delivery authorization - (HTTP GET)
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.9-Create-delivery-authorization)
1. download the content - (HTTP GET). Not needed if the previous command performs a redirection (default behavior).
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.10-Download-content)

The first command creates a delivery authorization valid for a max number of retries (maxRetries parameter) and a time to live (ttlInSeconds parameter). By default this command performs a redirection (redirect parameter) with the download URL. In this scenario it is not needed the next command to download the content. In case the default redirection is not used, the download command has to be called.