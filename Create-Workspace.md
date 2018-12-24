
Two steps are needed:
1. Creates a new Workspace and associate it to the current user. Once the Workspace is created, the API will send an email to the User providing a confirmation code that has to be used by the next API
   1. [creates a new workspace command](https://github.com/giulianoc/CatraMMS/wiki/Command.21-Create-Workspace) (HTTP POST).
1. confirm the registered Workspace. This API will send the confirmation code to the MMS system so that the User/Workspace will be enabled. It will return the API Key associated to the User and Workspace. The API Key has to be used to call any MMS API.
   1. [Confirm command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.2-Confirm-the-User-registration) (HTTP GET)

The API Key has to be 'saved' because it has to be used for any MMS API.
