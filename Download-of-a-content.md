The download of a content has to be done in two steps:
1. create a delivery authorization associated to the content to be downloaded - (HTTP GET)
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.9-Create-delivery-authorization)
1. download the content - (HTTP GET). Not needed if the previous command performs a redirection (parameter redirect=true in the previous command).
   * [command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.10-Download-content)

The first command creates a delivery authorization valid for a max number of retries (maxRetries parameter) and a time to live (ttlInSeconds parameter). This command might perform a redirection (redirect parameter) with the download URL. In this case it is not needed to call the download command because it is activated automatically by the redirection.